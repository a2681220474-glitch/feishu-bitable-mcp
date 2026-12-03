# Feishu Bitable MCP

**English** | [简体中文](README.md) | [日本語](README.ja.md)

A self-hosted Feishu MCP server for Bitable, cloud documents, online spreadsheets and uploaded Excel files. The original goal was to give ChatGPT a Feishu table URL and analyze its data without repeatedly exporting Excel.

**v0.2.0:** Feishu user OAuth, four resource read families and opt-in confirmed writes/creation are included in this release. [Download v0.2.0](https://github.com/a2681220474-glitch/feishu-bitable-mcp/releases/tag/v0.2.0). Validation includes 380 mock tests, live ChatGPT OAuth reads and 15 bounded operation types with read-back, plus two real Feishu identities for private-resource and receipt isolation. Real revocation/reconnection is mock-covered only; concurrent load and large-dataset acceptance remain untested. See [dated validation](docs/live-validation.md). This community project is not an official Feishu or OpenAI product; international Lark is unsupported.

## Independent deployment

Each deployer uses their own Feishu app, credentials, account and HTTPS service. Approval from the maintainer is not required. No OpenAI API key is needed. Feishu app setup and a reachable MCP service are still necessary; publishing source code does not provide hosting.

In user mode, ChatGPT starts a Feishu OAuth login through the SDK proxy. Each request uses its authenticated user's credential. Refresh is supported; when revoked or no longer refreshable, reconnect and sign in. Effective access remains subject to user permissions, granted app scopes and enterprise policy. Read-only by default. Version 0.2.0 includes opt-in preview/commit operations with actual granted-scope checks; see [mutation guide](docs/changes.md) and [official API review](docs/write-api-review.md) (Chinese). Older v0.1.x and v0.2.0-rc.1 packages do not contain all these changes. Fifteen operations were exercised against authorized test resources via a private CLI-authenticated transport; separate browser OAuth validation covered all 15 operations in 17 successful requests, including read-back. Remaining acceptance is listed in the validation report.

## Tools

| Tool | Reads |
| --- | --- |
| get_bitable_info | Base and exact table metadata |
| list_fields | All field pages and raw properties |
| list_records | One record page plus continuation cursor |
| inspect_table | Schema, metadata and first-page samples |
| resolve_resource | Type/token and usable direct URLs; Wiki Base table discovery respects read policy |
| read_document | One page of raw docx blocks with styles/tree references |
| get_spreadsheet_info | Spreadsheet and all worksheet properties |
| read_spreadsheet | Explicit rectangle, up to 5000 cells; value/formula rendering |
| read_excel_file | Uploaded Drive .xlsx worksheet values/types/formats and row cursor |

Bitable read tools accept bare `/base/` roots and Wiki links pointing to Bases.
Without `table=`, they return accessible table URLs; reads may continue automatically only
when one table is visible. Wiki `table=`/`view=` selections are preserved and validated.
Wiki links can also point to documents, spreadsheets or files: location is not resource type.
Mutation previews resolve aliases but still require an explicit table and an exact canonical
target allowlist, actual write scopes and user confirmation.

App identity remains available. Legacy create_record stays app-only and cannot be combined with the new preview/commit mode. Version 0.2.0 includes bounded Bitable batch create/update and basic schema creation, Docx creation/text insertion/replacement, online Sheets creation/worksheet/value/formula/append/basic formatting, and XLSX creation or restricted cell edits. Experimental same-token XLSX overwrite needs extra operator setup. No deletion tools or arbitrary API forwarding. Complex blocks, advanced field writes, complete reconstruction and atomic concurrency guarantees are outside the implemented scope.

## Install and connect

Using Python 3.11–3.13 in your own working directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "https://github.com/a2681220474-glitch/feishu-bitable-mcp/releases/download/v0.2.0/feishu_bitable_mcp-0.2.0-py3-none-any.whl"
feishu-bitable-mcp --setup
feishu-bitable-mcp --doctor
feishu-bitable-mcp
```

Alternatively, download the source archive from [the v0.2.0 release](https://github.com/a2681220474-glitch/feishu-bitable-mcp/releases/tag/v0.2.0), extract it, and run `python -m pip install .` inside it. This project is not published on PyPI; use the GitHub asset URL above.

The wizard privately saves your app ID/secret and public HTTPS /mcp URL without overwriting an existing config. Add your service's /auth/callback URL in Feishu, enable approved read scopes, publish/approve the app as required, and forward the entire HTTP service. Add the HTTPS /mcp URL in ChatGPT, choose OAuth, and sign in to Feishu. See [complete setup](docs/setup.md) and [authorization boundaries](docs/user-access.md) (Chinese). Use --env-file to start from another directory; environment variables take priority. Default HTTP endpoint: 127.0.0.1:8000/mcp.

## Limits and validation

Follow pagination/windows explicitly. Document blocks preserve embedded object references but do not render/download them automatically. Online Sheets reads do not promise complete styling. Excel accepts ordinary uploaded .xlsx files (20 MiB download, 100 MiB expanded ZIP, 5000 cells/window), without formula/macro execution. Cached formula values can be missing or stale. Legacy .xls, macro/encrypted workbooks and local computer paths are unsupported.

Tests use synthetic records, signed-token/JWKS fixtures and a complete mocked Feishu OAuth flow covering consent, PKCE, refresh, revocation and user isolation. They do not prove tenant permissions or live ChatGPT compatibility. Historical ChatGPT live tests belong to the private prototype. The 2026-11-18 business-API tests and 2026-12-02–03 browser OAuth checks are separately documented with their actual scopes; neither establishes universal compatibility.

Never publish .env, OAuth state, tokens or business data. See [security](SECURITY.md), [contributing](CONTRIBUTING.md), [changes](CHANGELOG.md), and [MIT license](LICENSE). The official [Feishu CLI](https://github.com/larksuite/cli) and [OpenAPI MCP](https://github.com/larksuite/lark-openapi-mcp) have broader coverage; this project keeps a small URL-oriented tool surface and explicit read budgets.
