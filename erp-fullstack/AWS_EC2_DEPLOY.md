# AWS EC2 デプロイ手順

## ゴール

ブラウザで次を開ける状態にします。

```txt
http://EC2のパブリックIP:3001
```

## EC2条件

- OS: Amazon Linux 2023
- インスタンス: t2.micro / t3.micro でOK
- セキュリティグループ: TCP 3001 を許可

## コマンド

```bash
sudo dnf update -y
sudo dnf install -y git nodejs npm

git clone https://github.com/あなたのユーザー名/あなたのリポジトリ名.git
cd あなたのリポジトリ名

npm install
npm start
```

## ずっと起動したい場合

```bash
sudo npm install -g pm2
pm2 start "npm start" --name erp
pm2 save
pm2 startup
```

`pm2 startup` 実行後に表示される `sudo env ...` のコマンドもコピーして実行してください。

## 確認URL

```txt
http://EC2のパブリックIP:3001
http://EC2のパブリックIP:3001/api/health
```
