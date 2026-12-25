# 占い全部入り ― コンの占い処（無料版）GitHub Pages 公開用

このフォルダの中身をそのまま GitHub リポジトリのルートに置くと、
GitHub Pages で無料版を公開できます。PWA対応済みで、スマートフォンの
ホーム画面に追加でき、一度開いたあとはオフラインでも使えます。

## 構成

- `index.html` … 無料版本体（今日の運勢＋数秘術・タロット・おみくじ＋3占術のまとめて占う）
- `manifest.webmanifest` … PWAマニフェスト（名前・アイコン・表示方法）
- `sw.js` … service worker（オフライン用キャッシュ）
- `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` … ホーム画面アイコン
- `apple-touch-icon.png` / `favicon-32.png` … iOS用アイコン／ファビコン

## 公開手順（Shoheiさんのgoが出てから実施）

1. GitHubに公開用リポジトリを作成する（例: `uranai-zenbuiri-free`、Public）
2. このフォルダの中身をリポジトリのルートへ push する
3. リポジトリの Settings → Pages で、Source を「Deploy from a branch」、
   Branch を `main` / `(root)` にして保存する
4. 数分後、`https://<アカウント名>.github.io/uranai-zenbuiri-free/` で公開される
5. スマホで開き、ホーム画面追加とオフライン表示を確認する

## 更新手順

- 本体を更新したら `index.html` を差し替え、`sw.js` のキャッシュ名の版を上げる
  （上げないと古いキャッシュが残ることがある）
- 無料版の範囲を変える場合は、元のビルド（hidden_files/build.py）から再生成する

## 注意

- 保存データ（プロフィール等）は利用者のブラウザ内にのみ保存され、外部送信はない
- 占い結果は娯楽として楽しむ旨の注記は本体に表示済み
