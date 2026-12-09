# 仕様書: Discord オンライン状態通知Bot

## 1. 目的
特定ユーザーのオンライン状態が変化したとき、Discord上で通知する。

## 2. 機能要件
### 必須 (MVP)
- F1: configに列挙したユーザーIDのstatus変化(online/idle/dnd/offline)を検知する
- F2: 変化時に指定テキストチャンネルへ通知する(例: `🟢 Alice がオンラインになりました`)
- F3: 通知対象の遷移先statusをユーザーごとに設定可能(例: online と offline のみ)
- F4: デバウンス(既定30秒): 指定秒数内に状態が戻った場合は通知しない
- F5: 同一ユーザーへの通知クールダウン(既定300秒)
- F6: 起動時に現在の状態を初期値として記録(誤通知防止)

### 任意 (余裕があれば)
- O1: 通知先をDM(特定ユーザー)にする選択肢
- O2: スラッシュコマンド `/watch add|remove|list`(管理者のみ)で監視対象を動的変更
- O3: 通知しない時間帯の設定(例: 22:00-07:00)
- O4: クライアント種別(desktop/mobile/web)の表示(`presence.clientStatus`)
- O5: 状態履歴のSQLite保存と `/history` コマンド
- O6: Dockerfile + docker-compose による常駐運用

## 3. 非機能要件
- 常駐運用(Docker or systemd/pm2)。再接続は discord.js の自動再接続に任せる
- 秘密情報は環境変数のみ。設定ファイルにトークンを書かない
- 異常終了時に原因が分かるログを出す(`unhandledRejection` を捕捉)
- SIGINT/SIGTERM で `client.destroy()` して正常終了する
- K3s上で単一レプリカとして稼働する(`docs/INFRA.md` 参照)。`HEALTH_PORT` 指定時、`GET /healthz` を提供(ws接続中かつready=200、それ以外=503)
- 読み取り専用ファイルシステム・非rootで動作し、ログは標準出力のみ

## 4. 設定
`.env`
```
DISCORD_TOKEN=...
LOG_LEVEL=info
```
`config.yaml`
```yaml
guildId: "123456789012345678"
notifyChannelId: "123456789012345678"
watch:
  - userId: "111111111111111111"
    label: Alice                     # 省略時はサーバー表示名
    notifyOn: [online, offline]      # 通知する遷移先status
debounceSeconds: 30
cooldownSeconds: 300
```
※ IDは精度落ち防止のため必ず文字列で扱う。zodでスキーマ検証し、不正なら起動時にエラー終了。

## 5. 状態遷移・通知ロジック
- 内部状態: `lastNotifiedStatus[userId]`, `lastNotifiedAt[userId]`, `pendingTimer[userId]`
- `presenceUpdate` で監視対象かつ `old?.status !== new.status` のとき:
  1. 既存の pendingTimer があれば clear
  2. `debounceSeconds` 後に現在statusを再確認
  3. `lastNotifiedStatus` と異なる、`notifyOn` に含まれる、クールダウン経過済み、の全てを満たせば通知し、状態を更新
- invisible は offline として扱う(Discord側の仕様)

## 6. 受け入れ基準
- [ ] 対象ユーザーがonlineになるとチャンネルに通知が出る
- [ ] 対象外ユーザーの変化では何も起きない
- [ ] 30秒以内にオンライン→オフライン→オンラインと往復しても通知は1回以下
- [ ] アクティビティ変更のみでは通知されない
- [ ] メンションがpingとして発火しない
- [ ] `tracker.ts` のユニットテスト(fake timers)があり、`npm test` が通る
- [ ] `npm run typecheck` と `npm run lint` がエラーなし
- [ ] READMEの手順だけで第三者がセットアップできる
- [ ] `docker build` が成功し、`docker compose up` で動作する
- [ ] `/healthz` が接続状態に応じて 200/503 を返す
- [ ] `kubectl apply -k k8s/base` でK3sにデプロイでき、Podが Ready になる

## 7. Discord側の事前準備(人間が実施)
1. Developer Portal でアプリ作成 → Bot追加、トークン取得
2. Bot > Privileged Gateway Intents で **Presence Intent** と **Server Members Intent** をON
3. OAuth2 URL Generator: scope `bot`、権限 `View Channels` `Send Messages`
4. 生成URLでサーバーに招待
5. 開発者モードをONにして、サーバーID・チャンネルID・ユーザーIDをコピー
