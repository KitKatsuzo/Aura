# Aura — 顔を想像して、価格と経過を比べて、クリニックへ

自分の写真で顔の変化を想像し、出典付きの料金・ダウンタイム・リスクと並べて比べる、
医院からお金をもらわない中立的な整形シミュレーションです。
写真の顔判定（MediaPipe Face Landmarker、478点）はブラウザ内だけで処理され、
写真が外部に送信されることはありません。

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作る（例: `aura`。PublicでもPrivateでも可。
   ただし無料プランでPagesを公開できるのはPublicリポジトリです）
2. このフォルダの中身を**そのまま**リポジトリのルートに入れる
   - `index.html`
   - `assets/`（サンプル写真と `assets/mediapipe/` の判定モデル一式）
   - `.nojekyll`（Jekyll処理を止めるための空ファイル。消さないでください）
   - `README.md`（このファイル）
   - アップロードは、リポジトリ画面の「Add file → Upload files」に
     展開した中身をドラッグ＆ドロップするだけでOKです
3. リポジトリの **Settings → Pages** を開く
4. 「Build and deployment」の Source を **Deploy from a branch**、
   Branch を **main / (root)** にして Save
5. 数分待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

アセットはすべて相対パスなので、`/<リポジトリ名>/` のサブパス配信でもそのまま動きます。
カメラ撮影はHTTPSが必須ですが、GitHub PagesはHTTPSなので問題ありません。

## ローカルで確認する

`index.html` をファイルとして直接開くと、判定モデル（wasm）の読み込みと
カメラがブラウザの制限で動きません。簡易サーバ経由で開いてください。

```sh
python3 -m http.server 8000
# ブラウザで http://localhost:8000/ を開く
```

## 中身

| パス | 内容 |
| --- | --- |
| `index.html` | ページ本体（HTML/CSS/JSすべて入り） |
| `assets/*.jpg` | 女性・男性サンプル（正面・横顔、生成した架空モデル） |
| `assets/mediapipe/vision_bundle.cjs` | MediaPipe Tasks Vision のJSバンドル |
| `assets/mediapipe/wasm/` | MediaPipe の wasm ランタイム |
| `assets/mediapipe/face_landmarker.task` | 顔478点判定モデル |
| `.nojekyll` | GitHub PagesのJekyll処理を無効化 |

外部から読み込むのはGoogle Fontsの書体だけです。判定モデルは同梱しているので、
CDNが落ちていても顔判定は動きます。

## ライセンス・出典

- MediaPipe（`assets/mediapipe/`）は Google の MediaPipe Tasks Vision で、
  Apache License 2.0 のもとで配布されています。
- 料金・ダウンタイム・リスクの出典はページ内の参考文献に各行リンク付きで
  記載しています（2026-12-18確認の公式例。日本全体の相場ではありません）。
- スライダーの%は写真を変形させる強さの編集上の目安で、手術結果の変化率では
  ありません。
