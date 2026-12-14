# Bib Formatter

BibTeX ファイル（`.bib`）や PDF の埋め込みメタデータを biblatex 形式へ統一し、`Year_Authors_Title` 形式のファイル名を生成するブラウザ用ツールです。変換処理はすべてブラウザ内で完結するため、入力データや PDF を外部サーバーへ送信しません。ビルド成果物は単一の HTML ファイル（`dist/index.html`）なので、手元へ保存すればオフラインでも利用できます。

公開ページ: https://sasakiy84.github.io/bib-formatter/

## できること

- BibTeX の正規化: `.bib` の貼り付けやファイル読み込みから、フィールド順・種別・書式をそろえた biblatex を生成します。
- ファイル名と引用キーの自動生成: 出版年・著者姓・タイトルから `2024_Smith-Jones-Lee-et-al_An-English-Title` のようなファイル名を作成します。引用キーも第一著者の姓と出版年へ統一します。
- PDF からの書誌生成: PDF に埋め込まれた XMP メタデータと文書情報を読み取り、biblatex とファイル名を作成します。
- 出力の直接編集とフィールド補助: 変換後の biblatex を右側でそのまま編集でき、タイトル・著者・出版年の変更に合わせてファイル名も即時更新されます。文献が 1 件のときは、不足している必須・任意フィールドの追加ボタンや削除候補を表示します。
- LLM 用プロンプトの提供: ヘッダーの「LLM用プロンプト」タブから、参考文献リストや引用文を biblatex へ整えるためのプロンプトをコピーできます。
- URL 連携とタブ内下書き保存: URL クエリで初期 BibTeX、ファイル名の先頭文字列（`prefix`）、タグ候補（`tags`）を渡せます。編集中の内容は `sessionStorage` に保存され、同じタブ内の再読み込みでも復元されます。

## 使い方

### 基本の変換

1. 左側の入力欄へ `.bib` を貼り付けるか、ファイル選択から `.bib` または PDF を開きます。
2. 貼り付けやファイル読み込みを行うと、言語（日本語・英語・その他）を簡易判定して自動変換します。手動で変換する場合は「biblatex に変換」を押すか、`Ctrl+Enter`（macOS では `⌘+Enter`）を押します。
3. 右側の出力を確認・編集し、必要に応じてコピーまたは `.bib` として保存します。

言語の簡易判定は、先頭文献の `language` / `langid` を優先し、指定がなければタイトルの文字種から決めます。誤判定された場合は言語ボタンから切り替えられ、切り替え時に右側の編集内容を引き継ぎながら再変換します。

保存時のファイル名は画面の「ファイル名」に `.bib` を付けたものです（複数文献の場合は先頭文献のファイル名）。変換時には端末の現地日付を `_download_at = {YYYY-MM-DD}` として付与します。

### PDF からの変換

ファイル選択欄で PDF を選ぶと、`pdf-lib` と `fast-xml-parser` を使って XMP ストリームと PDF 文書情報を読み取り、biblatex を生成します。XMP の値を優先し、不足分を PDF Info で補います。掲載誌があれば「雑誌論文」、なければ「その他・未分類」として作成するため、右側の「文献種別」メニューから必要に応じて種別を変更してください。

読み取るのは埋め込みメタデータのみであり、1 ページ目の本文からの推定や OCR、外部サービスへの照会は行いません。出版日が不明な場合は PDF の作成日や更新日を代用せず、ファイル名に `nd` を使います。

### ファイル名・引用キー・変換ルール

- ファイル名: 著者の姓を最大 3 人まで含め、4 人以上なら `et-al` を付けます（著者がなければ編者を使用）。日本語の姓名は `姓, 名` で入力してください。英語の空白はハイフンに置換し、拡張子を除いて UTF-8 で 240 バイト以内に収めます。
- 引用キー: 既存キーの空白を解析前に除き、第一著者の姓と出版年へ統一します（例: `Linell2019`）。`incollection` は開始ページがあれば末尾へ追加します（例: `Smith2024p123`）。著者または年が欠けている場合やキーが重複する場合は上書きせず元の状態を保ちます。
- フィールドの正規化: 種別と標準フィールド名を小文字・波括弧形式・固定順へ整えます。`journal` → `journaltitle`、`school` → `institution`、`conference` → `inproceedings`、`techreport` → `report`、`phdthesis` / `mastersthesis` → `thesis`（学位種別を `type` へ保持）、`electronic` / `www` → `online` へ変換し、数値の年月日を `date` に統合します。
- 保持と除去: 引用に使う標準フィールド（`src/formatter.ts` の `fieldOrder` と `src/field-actions.ts` の `supportedFields`）および `_` 始まりの独自フィールド（`_tags`、`_notes`、`_download_at` など）を保持します。`abstract`、`keywords`、`file`、`note`、`location`、`address`、`crossref` などの参照系フィールドは除去します。
- 人名と構文: 人名フィールドは 10 人以内なら 1 行、11 人以上は 1 人ごとに改行します。`@string` は展開し、`@preamble` は保持し、コメントは除きます。構文エラーや引用キー重複がある場合は変換を止めてエラーを表示します。

フィールド操作の必須・任意・削除の分類は、[biblatex 公式マニュアルの標準スタイル向け一覧](https://github.com/plk/biblatex/blob/c89dfc81e592de66eac0b9fe84b51eb973d42102/doc/latex/biblatex/biblatex.tex#L482) と同リビジョンの `blx-dm.def` を基に `src/biblatex-fields.json` へ収録しています。必須分類は入力補助のための案内であり、不足していても変換は続行します。

## URL 連携と下書き復元

外部ツールやランチャーから URL クエリ付きで開くと、初期値・接頭辞・タグ候補を渡せます。

```js
const url = new URL('https://sasakiy84.github.io/bib-formatter/');
url.searchParams.set('prefix', 'MA0001_');
url.searchParams.append('tags', '日本語');
url.searchParams.append('tags', '読解');
url.searchParams.append('tags', 'text difficulty');
url.searchParams.set('bibtex', '@misc{, author={山田, 太郎}, title={研究}, year=2026}');
console.log(url.href);
```

- `bibtex`: URL エンコードした BibTeX を読み込み、自動変換します。なお URL クエリ経由で渡した文字列はページの配信元にも送信されます。
- `prefix`: ファイル名と `.bib` 保存名の先頭に付ける文字列です（例: `MA0001_2026_山田_研究`）。区切り文字は自動補完しないため、必要なら末尾の `_` も含めて指定してください。引用キーには影響しません。
- `tags`: 同じパラメータを繰り返してタグ候補を渡します。画面右側の候補ボタンを押したときだけ編集中の 1 文献の `_tags` へ追加され、URL に指定しただけでは Bib を変更しません。ASCII カンマ `,` を含むタグは区切り文字と衝突するため追加を無効にします。

入力と編集内容は `sessionStorage` のキー `bib-formatter:draft` に保存されます。起動時は、保存時と異なる非空の `bibtex` クエリが渡された場合だけ新しい URL 入力を優先し、それ以外は同じタブの下書きを復元します。復元時も新しい URL の `prefix` と `tags` が反映されるため、親画面が `prefix` を変えて iframe を再読み込みする運用でも編集内容を維持できます。「下書きを消去」を押すと画面・言語・保存データを初期化し、現在の URL から `bibtex` を取り除きます（`prefix` と `tags` は保持します）。

## 開発と公開

Bun 1.4.4 を使用します。フレームワークや CSS ライブラリは使わず、HTML 標準フォームと最小限の CSS、Better BibTeX for Zotero のパーサー `@retorquere/bibtex-parser` で構成しています。

```sh
bun install --frozen-lockfile
bun run typecheck
bun run test
bun run build
bun run serve
```

ブラウザを使った E2E テストは Playwright で実行します。

```sh
bunx playwright install chromium
bun run test:e2e
# システムの Chromium を使う場合
CHROMIUM_PATH=/usr/bin/chromium bun run test:e2e
```

`main` ブランチへ push すると、GitHub Actions が型検査・テスト・ビルドを実行し、生成した単一 HTML を GitHub Pages へ公開します。

ブラウザ内で文献情報を抽出する機械学習モデルの調査メモは [調査資料](docs/browser-model-research.md) にまとめています（モデルはまだ組み込んでいません）。
