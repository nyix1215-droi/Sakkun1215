# EnterpriseCore Sakkun ERP

React 18 + TypeScript のフロントエンドと、Node.js / Express のバックエンドで動くフルスタックERPです。

## 重要：GitHubにアップロードするもの

ZIPのままではなく、このフォルダの中身をGitHubリポジトリ直下に置いてください。

正しい形：

```txt
your-repo/
├─ README.md
├─ package.json
├─ backend/
└─ frontend/
```

間違い：

```txt
your-repo/
└─ erp-fullstack.zip
```

## ローカル起動

```bash
npm install
npm start
```

初回の `npm install` で、backend / frontend の依存関係インストールとフロントエンドビルドまで自動実行します。

起動後：

```txt
http://localhost:3001
```

ヘルスチェック：

```txt
http://localhost:3001/api/health
```

## AWS EC2で最短デプロイ

Amazon Linux 2023 のEC2で実行する例です。

### 1. Node.jsとGitを入れる

```bash
sudo dnf update -y
sudo dnf install -y git nodejs npm
node -v
npm -v
```

### 2. GitHubから取得

```bash
git clone https://github.com/あなたのユーザー名/あなたのリポジトリ名.git
cd あなたのリポジトリ名
```

### 3. インストール・ビルド・起動

```bash
npm install
npm start
```

### 4. ブラウザで確認

```txt
http://EC2のパブリックIP:3001
```

API確認：

```txt
http://EC2のパブリックIP:3001/api/health
```

## EC2のセキュリティグループ

動作確認だけなら、インバウンドで下記を許可してください。

| 種類 | ポート | ソース |
|---|---:|---|
| SSH | 22 | 自分のIP |
| カスタムTCP | 3001 | 自分のIP または 0.0.0.0/0 |

本番では ALB / Nginx / HTTPS 化を推奨します。

## 構成

```txt
backend/   Node.js / Express API
frontend/  React 18 + TypeScript + Vite
```

バックエンドが `frontend/dist` を配信するため、AWSでは1つのNode.jsサーバーだけで画面とAPIを確認できます。

## 主なAPI

```txt
GET  /api/health
GET  /api/dashboard
GET  /api/products
POST /api/products
PUT  /api/products/:id
DELETE /api/products/:id
```

inventory, orders, invoices, purchase, employees, attendance, payroll, journal, customers, deals, tickets, bsAssets, bsLiab もCRUD対応しています。

## 注意

現在のDBはインメモリです。サーバー再起動で登録データは初期状態に戻ります。本番販売する場合は、RDS PostgreSQL などに接続する構成へ変更してください。
