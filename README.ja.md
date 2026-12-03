# Feishu Bitable MCP

[English](README.en.md) | [简体中文](README.md) | **日本語**

飛書の多次元テーブル、クラウド文書、オンライン表計算、クラウドドライブ上の Excel を読むセルフホスト型 MCP です。ChatGPT にリンクを渡し、毎回 Excel を出力せずにデータを分析する目的で作られました。

**v0.2.0：** 飛書ユーザー OAuth、四種類の読取と任意の確認付き書込・作成を含みます。[ダウンロード](https://github.com/a2681220474-glitch/feishu-bitable-mcp/releases/tag/v0.2.0)。380 件の模擬テスト、ChatGPT OAuth による 15 種の操作と再読取、二人の飛書ユーザーによる非共有資源・レシート分離を確認しました。本人による認可取消・再接続は模擬検証のみ、実負荷と大規模データの検証は未完了です。[検証記録](docs/live-validation.md)を参照してください。独立したコミュニティプロジェクトであり公式製品ではありません。Lark 国際版は非対応です。

## 自分の環境で使う

各利用者が自分の飛書アプリ、アカウント、HTTPS サービスを用意します。管理者による本プロジェクトの利用承認や OpenAI API Key は不要です。ソース公開だけでホスティングが提供されるわけではありません。

ユーザーモードでは ChatGPT から飛書にログインして同意し、そのユーザーの認可で読み取ります。自動更新が利用できない場合は再接続・再ログインします。実効権限は本人の権限、アプリ権限、同意、企業ポリシーに制限されます。既定は読み取り専用です。v0.2.0 では実際に付与された Scope を確認する任意のプレビュー・確定操作を追加しています。[操作ガイド](docs/changes.md)と[公式 API 調査](docs/write-api-review.md)（中国語）を参照してください。旧 v0.1.x と v0.2.0-rc.1 配布物には、今回の更新のすべては含まれません。CLI の本人認可を利用した専用テスト資源で 15 種の操作を検証しましたが、公開 HTTP / ChatGPT OAuth でも 15 種の操作、17 回の成功と再読取を検証し、残りの項目は検証記録に記載しています。

## ツール

| ツール | 読み取り内容 |
| --- | --- |
| get_bitable_info | Base と指定テーブルの情報 |
| list_fields | 全フィールドページと元の設定 |
| list_records | レコード 1 ページと次ページのカーソル |
| inspect_table | 構造、メタデータ、先頭サンプル |
| resolve_resource | 型・token・直接 URL、Wiki Base の読取許可範囲内テーブル URL |
| read_document | 書式・親子参照を保つ docx ブロックのページ |
| get_spreadsheet_info | 表計算と全ワークシートの属性 |
| read_spreadsheet | 最大 5000 セルの範囲、値または数式 |
| read_excel_file | ドライブ上 .xlsx の値・型・表示形式と行カーソル |

多維表格の読取ツールは `/base/` のトップ URL と Base を指す Wiki URL に対応します。
`table=` がなければアクセス可能なテーブルを一覧し、見えるテーブルが一つの場合だけ読取を続行できます。
Wiki の `table=` / `view=` は検証して保持します。Wiki は入口であり、文書・表計算・ファイルにもなります。
書込は解析後の直接 URL の許可リスト、明示的なテーブル選択、実際の Scope とプレビュー確認が必要です。

既存のアプリ身份モードも利用できます。旧 create_record はアプリ専用で新モードと同時には利用できません。v0.2.0 は多維表格のレコード作成・更新と基本構造の作成、文書作成・テキスト挿入/置換、オンライン表計算の作成・シート追加・値/数式・追記・基本書式、XLSX 作成と限定的なセル編集に対応します。XLSX 上書きは追加設定が必要な実験機能です。削除、任意 API、複雑な文書ブロック、完全再構築、厳密な原子的競合制御は提供しません。

## インストール

Python 3.11–3.13 を使い、自分の作業ディレクトリで次を実行します。

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "https://github.com/a2681220474-glitch/feishu-bitable-mcp/releases/download/v0.2.0/feishu_bitable_mcp-0.2.0-py3-none-any.whl"
feishu-bitable-mcp --setup
feishu-bitable-mcp --doctor
feishu-bitable-mcp
```

[v0.2.0 Release](https://github.com/a2681220474-glitch/feishu-bitable-mcp/releases/tag/v0.2.0) のソースを展開し、その中で `python -m pip install .` する方法もあります。PyPI には公開していないため、上記 GitHub URL を使用してください。

ウィザードで自分のアプリ情報と HTTPS /mcp URL を保存します。既存設定は上書きしません。飛書アプリに /auth/callback を登録し、読み取り権限とアプリの公開・承認を設定してください。HTTP サービス全体を HTTPS で転送し、ChatGPT に /mcp を追加して OAuth を選び、飛書にログインします。[詳細設定](docs/setup.md)と[認可の範囲](docs/user-access.md)（中国語）を参照してください。既定は 127.0.0.1:8000/mcp です。

## 制約と検証

ページと範囲を続けて取得してください。文書内の画像等は参照のまま保持し、自動描画・取得しません。オンライン表の全書式取得は保証しません。Excel は通常の .xlsx のみで、ダウンロード 20 MiB、ZIP 展開後 100 MiB、範囲 5000 セルです。数式やマクロは実行せず、保存済み計算結果は古い/存在しない場合があります。.xls、マクロ・暗号化ブック、ローカルパスは非対応です。

模擬テストには認可、同意、PKCE、更新、失効後の拒否、ユーザー分離を含みます。実環境の権限や ChatGPT 接続の成功を意味しません。過去の ChatGPT 実接続は旧非公開プロトタイプの実績です。2026-11-18 の開発版 API 検証と 2026-12-02–03 のブラウザー OAuth 検証は、方法と範囲を分けて記録しています。

.env、認証状態、token、業務データを公開しないでください。[安全方針](SECURITY.md)、[貢献](CONTRIBUTING.md)、[変更履歴](CHANGELOG.md)、[MIT ライセンス](LICENSE)も参照してください。公式 [CLI](https://github.com/larksuite/cli) と [OpenAPI MCP](https://github.com/larksuite/lark-openapi-mcp) はより広い API を提供します。本プロジェクトは URL 指向の少数ツールと明示的な読み取り上限を重視します。
