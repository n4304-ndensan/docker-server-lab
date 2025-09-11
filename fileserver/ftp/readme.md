# FTP Server (vsftpd)

このディレクトリは **vsftpd** を使った FTP サーバの Dockerfile を提供します。  
学習やテスト用に簡単に FTP サーバを立ち上げることができます。  
※アクティブモードとパッシブモードそれぞれに対応済み

---

## 起動方法

```bash
docker build -t ftp-server .
docker run -d -p 2121:21 -p 2020:20 ftp-server
```

---

## デフォルトユーザー

* ユーザー: `ftpuser`
* パスワード: `ftppass`

ホームディレクトリ: `/home/ftpuser/`
テストファイルは `/home/ftpuser/testfiles/` に配置済みです。

---

## 接続例

```bash
ftp localhost 2121
```

---

## 注意事項

* セキュリティ設定は最小限です。
* 本番用途には利用せず、**実験・学習用**としてご利用ください。

---
