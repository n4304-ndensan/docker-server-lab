# SFTP / SCP Server (OpenSSH)

このディレクトリは **OpenSSH** を使った SFTP / SCP サーバの Dockerfile を提供します。  
公開鍵認証を利用し、ユーザー `myuser` にアクセスできます。  

---

## 起動方法

```bash
docker build -t sftp-scp-server .
docker run -d -p 2222:22 sftp-scp-server
```

---

## デフォルトユーザー

* ユーザー: `myuser`
* 認証方法: 公開鍵認証
* 公開鍵ファイル: `id_rsa.pub`

テストファイルは `/home/myuser/testfiles/` に配置済みです。

---

## 接続例

SCP:

```bash
scp -P 2222 -i ./id_rsa ./localfile myuser@localhost:~/upload.txt
```

SFTP:

```bash
sftp -P 2222 -i ./id_rsa myuser@localhost
```

---

##  注意事項

* パスワード認証は無効化されています。
* 必ず `id_rsa`（秘密鍵）を用意してください。
* 学習・テスト専用のため、本番運用には利用しないでください。

````

---