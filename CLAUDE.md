# CLAUDE.md

## プロジェクト概要
Discordサーバー内の「特定ユーザー」のオンライン状態(online / idle / dnd / offline)の変化を検知し、指定チャンネルに通知するBot。
詳細仕様は `docs/SPEC.md` を必ず読むこと。

## 技術スタック
- Node.js 20+ / TypeScript(strict、ESM)
- discord.js v14(Gateway経由で `presenceUpdate` を受信)
- 設定検証: zod / 設定ファイル: `config.yaml`(`yaml`パッケージ) / 秘密情報: `.env`(dotenv)
- ログ: pino(または console を薄くラップ。依存を増やしすぎない)
- テスト: vitest / 型チェック: `tsc --noEmit` / Lint: eslint(typescript-eslint)
- 開発実行: tsx

## ディレクトリ構成
```
src/
  index.ts       # エントリポイント(Client起動、ログイン)
  bot.ts         # Client生成、intents、イベントハンドラ
  config.ts      # config.yaml / .env の読み込みと zod バリデーション
  notifier.ts    # 通知メッセージ生成と送信
  tracker.ts     # 状態追跡・デバウンス・クールダウン(Discord非依存)
tests/
docs/SPEC.md
```

## 開発コマンド(package.json の scripts として実装する)
```
npm install
cp .env.example .env && cp config.example.yaml config.yaml
npm run dev          # tsx watch src/index.ts
npm run build        # tsc
npm start            # node dist/index.js
npm test             # vitest run
npm run typecheck    # tsc --noEmit
npm run lint         # eslint .
```

## 重要な技術的制約(必ず守る)
1. presence取得には Developer Portal で **Presence Intent** と **Server Members Intent** の有効化が必須。コード側も `GatewayIntentBits.Guilds | GuildMembers | GuildPresences` を指定する。
2. 100サーバー以上の認証済みBotでは特権Intentの申請が必要。個人/小規模サーバー用途を前提とする。
3. invisible のユーザーは offline と区別できない。READMEに制限として明記する。
4. `presenceUpdate(oldPresence, newPresence)` はアクティビティ変更のみでも発火し、`oldPresence` は `null` になり得る。**status が変わった時のみ**処理する。
5. フラッピング対策として、デバウンス(既定30秒)とクールダウン(既定300秒)を実装する。
6. 通知送信時は `allowedMentions: { parse: [] }` を指定し、意図しないpingを防ぐ。
7. 起動時(`ready`)に監視対象の現在statusを取得して初期値とし、起動直後の誤通知を防ぐ。

## セキュリティ・運用ルール
- `.env` やトークンを読み出し・表示・コミットしない。ログにも出さない。
- 監視対象は config に明示されたユーザーIDのみ。それ以外のユーザー情報は保存・ログ出力しない。
- 監視対象ユーザーへの事前周知をREADMEで推奨する。
- 依存追加は最小限。追加時は理由を説明する。

## コーディング規約
- `strict: true`。`any` 禁止(やむを得ない場合は理由コメント)。
- 状態遷移・デバウンス判定は `tracker.ts` にDiscord非依存で実装し、vitest の fake timers でテストする。
- ESM(`"type": "module"`)。import は拡張子 `.js` 付きで書く(NodeNext)。

## 実行環境・デプロイ方針
- 開発: Proxmox VE 上の開発VM。最終デプロイ先: 同Proxmox上の K3s。詳細は `docs/INFRA.md`。
- コンテナ化必須: `Dockerfile`(multi-stage、非rootの `node` ユーザー)と `docker-compose.yml` は用意済み。`package-lock.json` をコミットすること(`npm ci` で使用)。
- K8sマニフェストは `k8s/base/`(kustomize)。**replicas=1 / strategy=Recreate を変更しない**(Gateway二重接続による重複通知防止)。
- アプリ側で次の環境変数に対応すること:
  - `CONFIG_PATH`(既定 `./config.yaml`)
  - `HEALTH_PORT`(設定時のみ `/healthz` を提供。Discord clientが ready かつ ws 接続中なら 200、それ以外は 503)
  - `DISCORD_TOKEN`, `LOG_LEVEL`
- コンテナは `readOnlyRootFilesystem` で動くため、ファイル書き込みを前提にしない(ログは標準出力へ)。
- SIGTERM を受けたら `client.destroy()` して終了する(K8sのPod停止対応)。
- Secret(トークン)はマニフェストにも `k8s/secret.yaml` にもコミットしない。
- 開発用と本番用でDiscordアプリ(トークン)は別にする。

## 作業の進め方
1. まず `docs/SPEC.md` を読み、不明点は質問する。実装前に計画を提示する。
2. 実装順: config → tracker(+テスト) → notifier → bot → index。
3. 各段階で `npm run typecheck && npm test` を通してから次へ進む。
4. MVP実装後に `/healthz` とコンテナ対応を実装し、`docker compose up --build` で動作確認する。
5. 完了後、READMEにDeveloper Portal設定とデプロイ手順(`docs/INFRA.md` へのリンク)を反映する。
