# Photo数字合計（試作版）

## スマホだけで公開する手順
1. GitHubで新しいPublicリポジトリを作成（例: photo-suuji）。
2. このZIPを展開し、index.html / manifest.webmanifest / sw.js をリポジトリ直下にアップロード。
3. GitHubリポジトリの Settings → Pages → Build and deployment で「Deploy from a branch」を選択。
4. Branch を main、folder を /(root) にして Save。
5. 数分後に表示される `https://ユーザー名.github.io/photo-suuji/` をAndroid Chromeで開く。
6. Chromeのメニューから「ホーム画面に追加」または「アプリをインストール」を選ぶ。

## 読み取り範囲
画像の中央部分：横10%〜90%、縦35%〜65%。
固定枠は画面に緑色で表示されます。

## 注意
- OCRはTesseract.jsをCDNから読み込みます。初回読み取り時はネット接続が必要です。
- OCR結果は必ず確認・修正してください。小数点や桁区切りは誤認識する場合があります。
- 履歴はブラウザのlocalStorageに保存されます。ブラウザデータ消去で失われる可能性があるため、定期的にバックアップしてください。
- 画像データを含む履歴はブラウザ保存容量の制限を受けます。
- これは試作版です。機密情報や重要な会計処理には、十分なテスト後に使用してください。
