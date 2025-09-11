# SMB Server (Samba)

このディレクトリは **Samba** を使った SMB サーバの Dockerfile を提供します。  
ユーザー `smbuser` が設定されており、共有フォルダ `/srv/samba/share` にアクセスできます。  

---

## 起動方法

```bash
docker build -t smb-server .
docker run -d -p 1445:445 -p 1139:139 smb-server
```

---

## デフォルトユーザー

* ユーザー: `smbuser`
* パスワード: `smbpass`

共有フォルダ: `/srv/samba/share`
テストファイルはこの中に配置済みです。

---

## 接続例

Linux/macOS クライアントから:

```bash
smbclient -U smbuser //localhost/share -p 1445
```

Windows クライアントから:

```
\\localhost\share
```

---

##  注意事項

* この SMB サーバは学習・検証用です。
* セキュリティ設定は最小限なので、本番運用には利用しないでください。

```

---
