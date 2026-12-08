# Nagato Lab v1.0

ログイン不要の個人開発Webサイト。HTML/CSS/JavaScriptのみ。外部ライブラリ・API・ビルド作業なし。

## ローカルで確認（Mac）
1. ZIPを解凍し、VSCodeで nagato-lab フォルダを開く。
2. VSCodeのターミナルで `python3 -m http.server 8000` を実行。
3. ブラウザで http://localhost:8000 を開く。終了は Control+C。
   index.html を直接開くことも可能ですが、クリップボード等はブラウザの制限を受けることがあります。

## GitHub Pagesで公開
1. https://github.com/new で `nagato-lab` というPublicリポジトリを作成する。
2. Add file → Upload files からこのフォルダ内の index.html, style.css, app.js, icon.svg, README.md をリポジトリ直下へアップロードし、Commit changes。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save。
4. Pagesに表示される公開URL（通常 https://ユーザー名.github.io/nagato-lab/ ）を開く。
閲覧者のログインは不要。公開リポジトリなので、機密情報や秘密鍵等を含めないこと。

## 実装済み
- レスポンシブUI、ダーク/ライトテーマ（テーマ設定のみ localStorage に保存）
- 文字数カウント（対応ブラウザでは書記素単位）、空白を除いた文字数、行数、UTF-8バイト数
- JPEG/PNG/WebP画像変換（最大20MB、形式はブラウザの対応に依存、PNG品質指定は無効）
- JSON整形・圧縮（JavaScriptの数値精度や重複キーの扱いに注意）
- パスワード生成（Web Crypto API、選択した各文字種を必ず含む）
- 入力したツールデータはサーバーへ送信・永続保存しない。

## 今後
Money Lab / Research Studio / Quantum Lab / Playground は開発予定。PWAは未実装。
