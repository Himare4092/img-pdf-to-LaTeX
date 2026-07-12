# pLaTeX 問題変換

数学・物理・化学の問題の画像 / PDF をアップロードすると、Claude が自動で pLaTeX コードに書き起こし、その場で platex でコンパイルして PDF プレビューを表示するデスクトップアプリです。

## 必要なもの

- TeX Live 等の pLaTeX 環境(`platex` / `dvipdfmx` が PATH にあること)
- 以下の**どちらか一方**:
  - **Claude API キー**(https://platform.claude.com で取得・従量課金)
  - **Claude Code**(`claude` コマンド)がインストール・ログイン済み — サブスクリプション(Pro / Max)の範囲内で実行、APIキー不要
- 開発時のみ Node.js(インストーラー版の利用には不要)

## 起動方法

```
npm start
```

## 使い方

1. 起動後、右上の「⚙ 設定」で実行方式を選択(初回のみ)
   - **Claude APIキー**: キーを入力して保存
   - **Claude Code**: 選ぶだけ。未ログインの場合は先にターミナルで `claude` を実行してログイン
2. 問題の画像(PNG / JPEG / WebP / GIF)または PDF を左のエリアにドラッグ&ドロップ(または「📂 ファイルを開く」)
3. 「✨ 変換」を押すと、生成される pLaTeX コードが中央にリアルタイム表示される
4. 生成完了後、自動で platex → dvipdfmx コンパイルが走り、右に PDF プレビューが表示される
5. 中央のコードは手で編集でき、「🔨 再コンパイル」でプレビューを更新
6. 「💾 .tex 保存」「💾 PDF 保存」で任意の場所に保存

## 仕様メモ

- **APIモード**: モデル `claude-opus-4-8`。画像/PDF を base64 で API に直接送信(PDF は最大 32MB / 600 ページ)
- **Claude Code モード**: `claude -p`(print モード)を子プロセスとして起動し、Read ツールでファイルを読ませて変換。使用量はサブスクリプションの上限に含まれる。モデルは Claude Code 側の設定に従う
- 生成コードのスタイル: `jsarticle` + `amsmath` + `mhchem`(化学式 `\ce{...}`)+ `physics`
- 図・グラフは再現せず `% 図: ...` コメントとして挿入されます
- API キーは `%APPDATA%` 配下の `settings.json` にローカル保存
- コンパイル作業ファイルは同じくユーザーデータフォルダの `build/` に生成
