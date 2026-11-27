# うんこよけゲーム 💩

空から降ってくるうんこを左右によけ続けるブラウザゲームです（PC向け）。

- **A**：左へ移動　**D**：右へ移動　**スペース**：スタート / リトライ
- よけたうんこの数がスコアになります。スコアが上がるほど、うんこが速く・多くなります。
- ハイスコアはブラウザに保存されます。

## ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | ゲーム本体（これ1つで動きます） |
| `render.yaml` | Render 用の設定（Static Site） |

## 自分のPCで動かす

`index.html` をブラウザで開くだけで遊べます。

## Render で公開する

1. GitHub に新しいリポジトリ `unko-yoke` を作り、このフォルダの中身を push します。
2. https://dashboard.render.com で **New → Blueprint** を選び、そのリポジトリをつなぎます。`render.yaml` の設定がそのまま使われます。

   **New → Static Site** を選んだ場合は、次のように設定してください。
   - Build Command：空欄
   - Publish Directory：`.`

3. デプロイが終わると `https://unko-yoke-xxxx.onrender.com` のような URL ができます。

Static Site はサーバーが眠らないので、いつ開いてもすぐ遊べます。
