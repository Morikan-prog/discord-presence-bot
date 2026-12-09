# Discord Presence Notifier Bot (Node.js / TypeScript)

特定ユーザーのオンライン状態の変化を検知して通知するDiscord Botです。

## セットアップ
1. `docs/SPEC.md` の「7. Discord側の事前準備」を実施
2. 環境構築(Node.js 20以上)
   ```
   npm install
   cp .env.example .env                 # DISCORD_TOKEN を記入
   cp config.example.yaml config.yaml   # ID類を記入
   ```
3. 起動
   ```
   npm run dev          # 開発
   npm run build && npm start   # 本番
   ```

## デプロイ(Proxmox VE → K3s)
開発VMの構築からK3sへのデプロイ手順は [docs/INFRA.md](docs/INFRA.md) を参照。

## 注意事項
- invisible(オンライン表示なし)のユーザーはofflineと区別できません。
- 監視対象のユーザーには事前に周知してください。
- Presence Intent は特権Intentです(小規模サーバー用途を想定)。

## Claude Code で開発する場合
```
cd discord-presence-bot
claude
```
最初のプロンプト例:
> CLAUDE.md と docs/SPEC.md を読んで、MVP(F1〜F6)を実装して。実装前に計画を提示して。
