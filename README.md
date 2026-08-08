# やさい はかせカメラ

PC / Mac / スマートフォンのカメラを使って、

- 人間
- キャベツ
- レタス
- まだ分からない

をブラウザ内で判定する、子ども向けの実験アプリです。

## GitHub Pagesで公開する方法

### 1. 新しいGitHubリポジトリを作る

例：

`yasai-hakase-camera`

GitHub Freeの場合は **Public** リポジトリにしてください。

### 2. このフォルダの中身をリポジトリへpushする

重要なのは、`.github/workflows/pages.yml` も含めてpushすることです。

### 3. GitHub PagesをGitHub Actionsで公開する

GitHubのリポジトリで、

**Settings → Pages → Build and deployment → Source → GitHub Actions**

を選びます。

`main` へpushすると `Deploy GitHub Pages` ワークフローが実行されます。

ワークフロー内でMobileCLIPの必要ファイルをHugging Faceから取得し、
GitHub Pagesへ一緒にデプロイします。

そのため、約90MBのONNXファイルをGitリポジトリへcommitする必要はありません。

### 4. Actionsを確認する

**Actions → Deploy GitHub Pages**

が緑のチェックになれば公開完了です。

公開URLの例：

`https://YOUR-USERNAME.github.io/yasai-hakase-camera/`

最初のアクセス時はAIモデルを読み込むため、少し待ちます。
2回目以降はブラウザキャッシュにより速くなることがあります。

## 判定方法

- 人間：TensorFlow.js + COCO-SSD の `person` 検出を優先
- キャベツ / レタス：MobileCLIP-S0
- キャベツとレタスの説明文の埋め込みは起動時に1回だけ計算
- 各フレームでは画像側だけを再計算
- 背景や普通の物体に近い場合は「まだ わからないよ」に戻す

カメラ表示は鏡のように左右反転していますが、
AIには元の向きの画像を渡します。

## プライバシー

カメラ映像をアプリのサーバーへアップロードする処理はありません。
推論はブラウザ内で行います。

ただし、次のJavaScriptライブラリはCDNから読み込みます。

- TensorFlow.js
- COCO-SSD
- Transformers.js

MobileCLIPモデルは、公開後は同じGitHub Pagesサイトから読み込みます。

## MobileCLIP

`Xenova/mobileclip_s0` はApple ML-MobileCLIP由来のONNXモデルです。

GitHub Actionsは公開時に以下を取得します。

- config.json
- preprocessor_config.json
- tokenizer.json
- tokenizer_config.json
- onnx/text_model_quantized.onnx
- onnx/vision_model.onnx
- LICENSE

モデルのLICENSEも公開サイト内へコピーします。
