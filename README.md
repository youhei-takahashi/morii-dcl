# モリイ通信教育部・参考ページ

現行の通信教育コース案内を参考にした、スマートフォン・タブレット・PC対応の1ページ見本です。HTML・CSS・JavaScriptは `index.html` にまとめています。ビルドやパッケージのインストールは不要です。

## ローカルで見る

`index.html` をブラウザーで直接開けます。写真も `assets/` に保存しているため、オフラインで閲覧できます。

Node.jsでHTTPプレビューする場合は、リポジトリ内で次のコマンドを実行してください。

```powershell
node preview.mjs
```

表示された `http://127.0.0.1:4173` を開きます。終了は `Ctrl+C` です。ポートを変える場合は `$env:PORT = '4174'` を設定してください。

## 見本の範囲

- ページ内メニュー、モバイルメニュー、FAQの開閉は動作します。
- 外部リンク、資料、フォーム、出願資格シミュレーションのリンク先はダミーです。クリックすると案内を表示します。
- 募集年度や記事等は参考サイトの掲載内容をもとにしています。本番公開前の学校による確認が必要です。
- 検討用のため、検索向けに `noindex, nofollow` を指定しています。

## 参考・写真の出典

参考ページ: https://morii.ac.jp/course_dcl/

写真は既存サイトの以下の画像を取得し、表示用に縮小・圧縮して使用しています。

| ローカルファイル | 元画像 |
|---|---|
| `assets/hero.jpg` | https://morii.ac.jp/images/_course/mv08_01.jpg?v=3 |
| `assets/learning.jpg` | https://morii.ac.jp/images/_course/feature_three_ph_08_01.jpg?v=2 |
| `assets/career.jpg` | https://morii.ac.jp/images/_course/feature_three_ph_08_03.jpg?v=2 |

既存サイトのGoogle Tag Manager等の計測コードやWordPressのコードは含めていません。
