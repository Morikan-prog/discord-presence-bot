# インフラ構成: Proxmox VE 開発環境 → K3s デプロイ

## 1. 全体像
```
[Proxmox VE ホスト]
 ├─ VM: dev-presence-bot   開発用(Node.js, Docker, git, Claude Code)
 └─ VM: k3s-node           K3s(単一ノードから開始。必要なら後で増設)

開発VM → docker build/push → レジストリ → K3s が pull → Deployment(replicas=1)
```
- Botは外向き通信のみ(`discord.com` / `gateway.discord.gg` への HTTPS/WSS)。**Service/Ingress/ポート開放は不要**。
- 開発用と本番用で **Discordアプリ(Botトークン)を分ける**。同じトークンで2か所から接続すると通知が重複する。

## 2. 開発VM(Proxmox)
推奨: Debian 12 の **VM**(Docker利用のためLXCよりVMが無難)。2 vCPU / 4GB RAM / 30GB disk。
cloud-init テンプレートを作っておくと再作成が楽。

セットアップ手順(概要):
1. 基本: `sudo apt update && sudo apt install -y git curl build-essential`
2. Node.js 20 以上(NodeSource か nvm)
3. Docker Engine(公式リポジトリ)+ `sudo usermod -aG docker $USER`
4. Claude Code(公式のインストール手順に従う)
5. リポジトリを clone、`.env` と `config.yaml` を作成(開発用トークン)
6. `npm install && npm test && npm run dev`
7. コンテナ動作確認: `docker compose up --build`

運用Tips:
- 構築完了後に Proxmox の **スナップショット** かテンプレート化を行う
- VMのNTP同期を有効にしておく(Gateway接続・ログ時刻のため)

## 3. K3s ノード
別VM(Debian 12、2 vCPU / 2〜4GB RAM / 20GB〜)。
```
curl -sfL https://get.k3s.io | sh -
sudo k3s kubectl get nodes
```
- kubeconfig は `/etc/rancher/k3s/k3s.yaml`。開発VMにコピーし、`server:` をK3sノードのIPに書き換える(権限に注意、コミット禁止)。
- アップグレード/大きな変更前は Proxmox スナップショットを取る。

## 4. イメージレジストリ(いずれか選択)
| 方式 | 概要 |
|---|---|
| GHCR / Docker Hub(推奨・簡単) | プライベートなら `imagePullSecrets` を設定 |
| 自前レジストリ(Proxmox上の別VM/コンテナ) | 外部非依存。`/etc/rancher/k3s/registries.yaml` で設定 |
| `docker save` → `k3s ctr images import` | レジストリなしの手動運用(最小構成) |

`k8s/base/deployment.yaml` と `kustomization.yaml` の `ghcr.io/OWNER/...` を実際の値に置き換える。

## 5. デプロイ手順
```
# 1) イメージ作成・push
docker build -t ghcr.io/OWNER/discord-presence-bot:0.1.0 .
docker push ghcr.io/OWNER/discord-presence-bot:0.1.0

# 2) Namespace と Secret(トークンはコマンドで直接作成)
kubectl apply -f k8s/base/namespace.yaml
kubectl -n presence-bot create secret generic presence-bot-secret \
  --from-literal=DISCORD_TOKEN='...'

# 3) ConfigMap(configmap.yaml のID値を編集)と Deployment
kubectl apply -k k8s/base

# 4) 確認
kubectl -n presence-bot rollout status deploy/presence-bot
kubectl -n presence-bot logs deploy/presence-bot -f
```
更新時はタグを上げて `kustomization.yaml` の `newTag` を変更 → `kubectl apply -k k8s/base`。
設定変更(ConfigMap)後は `kubectl -n presence-bot rollout restart deploy/presence-bot`。

## 6. 設計上の注意
- **replicas: 1 / strategy: Recreate は変更しない**(重複通知防止)。
- 状態(最終通知時刻など)はメモリ保持のため、Pod再起動で初期化される。起動時に現在statusを初期値にする仕様(F6)で誤通知を防ぐ。永続化が必要になったらSQLite+PVC(local-path)を検討(SPEC O5)。
- Secretの管理を強化したい場合は SOPS(age)または Sealed Secrets を検討。
- 将来の自動化: GitHub Actions で build/push → K3sへ反映(Flux/Argo CD など)は任意。
