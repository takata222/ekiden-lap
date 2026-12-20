# 駅伝ラップ計測（ホーム画面アプリ版）

Claude を使わずに動く版です。GitHub Pages に置き、iPhone・iPad の Safari から「ホーム画面に追加」して使います。

## 入っているファイル

| ファイル | 役割 |
|---|---|
| index.html | アプリ本体 |
| manifest.webmanifest | アプリ名・アイコンの設定 |
| sw.js | 電波がなくても動くようにするしくみ |
| xlsx.full.min.js | Excel 出力に使う部品 |
| apple-touch-icon.png / icon-192.png / icon-512.png | アイコン |

## GitHub Pages に置く手順

1. GitHub で新しいリポジトリを作ります（例：`ekiden-lap`、Public）。
2. 「Add file」→「Upload files」で、上のファイルを**フォルダに入れずに**全部アップロードし、「Commit changes」を押します。
3. 「Settings」→「Pages」で、Branch を `main`・`/(root)` にして「Save」を押します。
4. 1〜2分たつと `https://（ユーザー名）.github.io/ekiden-lap/` で開けるようになります。

## ホーム画面に追加する手順（iPhone・iPad）

1. Safari で上のアドレスを開きます。
2. 共有ボタン →「ホーム画面に追加」→「追加」。
3. ホーム画面のアイコンから開くと、全画面のアプリとして動きます。

## 使うときの注意

- 記録はその端末の中に残ります。iPhone と iPad でそろえたいときは「記録」タブの「バックアップを作る／読み込む」を使ってください。
- アプリを直したときは、新しい index.html を同じ場所にアップロードし直します。次に2回ほど開くと新しい版に入れかわります。
- 新しい版にしたとき、確実に入れかえたい場合は sw.js の `ekiden-lap-v1` を `v2` のように1つ増やしてからアップロードします。
