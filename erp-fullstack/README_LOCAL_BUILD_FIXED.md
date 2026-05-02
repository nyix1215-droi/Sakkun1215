# ローカルで確実に起動・ビルドする手順

## 1. 必要なもの
- Node.js LTS（20以上推奨）
- PowerShell / ターミナル

## 2. 初回インストール
プロジェクト直下で実行します。

```bash
npm run install:all
```

## 3. 開発表示（フロント＋バックエンド）
ターミナルを2つ開きます。

### ターミナル1：バックエンド
```bash
npm run dev:backend
```

### ターミナル2：フロントエンド
```bash
npm run dev:frontend
```

ブラウザで開く：

```text
http://localhost:5173
```

## 4. 本番ビルド確認
```bash
npm run build
```

成功すると以下が作成されます。

```text
frontend/dist
```

## 5. 本番ビルド版をローカルで確認
```bash
npm run preview:prod
```

ブラウザで開く：

```text
http://localhost:3001
```

## 修正済み内容
- `parts.at(-1)` を古い環境でも動く `parts[parts.length - 1]` に変更
- `DashboardPage` の `onNav` 型を `PageKey` に統一
- フロントの `build` を `vite build` に変更し、ビルド失敗しにくくした
- `typecheck` を別コマンド化
- バックエンドで `frontend/dist` を配信できるように修正
- `PORT` 環境変数と `0.0.0.0` 起動に対応
- 直下の `package.json` に便利コマンドを追加
