# Docker Server Lab

**Docker Server Lab** は、様々なサーバを Docker コンテナで簡単に構築・実験できる学習用リポジトリです。  
セキュリティ検証、ネットワーク構築の学習、サーバ比較実験などに利用できます。  

---

## フォルダ構成

```

docker-server-lab/
├─ fileserver/     # SFTP, SCP, FTP, SMB
├─ webserver/      # nginx, apache
├─ dbserver/       # mysql, postgres
├─ dnsserver/      # bind など
└─ mailserver/     # postfix など

````

---

## 利用方法

### 1. リポジトリを clone

```bash
git clone https://github.com/あなたのアカウント/docker-server-lab.git
cd docker-server-lab
````

### 2. 各サーバを個別に起動

例：SFTP/SCP サーバ

```bash
cd fileserver/sftp_scp
docker build -t sftp_scp .
docker run -d -p 2222:22 sftp_scp
```

---

## デフォルト設定

各フォルダの README を参照してください。

---

## docker-compose を使う場合

複数のサービスを同時に試したいときはルートの `docker-compose.yml` を編集して利用します。

```bash
docker-compose up -d
```

---

## 注意事項

* これは **学習・テスト用** の環境です
* 本番運用には **非推奨**（セキュリティ設定は最小限）
* 必要に応じてユーザーや設定ファイルを編集してください

---

## 拡張方法

1. 新しいサーバタイプを追加する場合は、`webserver/` や `dbserver/` のようにディレクトリを作成
2. その中に `Dockerfile` と必要な設定ファイルを配置
3. README を追記して利用方法を記録

---

## 利用シナリオ

* ネットワーク構築演習（複数プロトコルを一斉に試す）
* セキュリティ検証（各サービスの弱点を調査）
* CI/CD での動作確認（軽量サーバを即座に立てる）
* 学習用教材（サーバ技術の動作確認）

---
