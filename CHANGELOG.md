# Changelog

## 0.2.0 — 2026-12-03

### Access and resource support

- Add personal Feishu OAuth through the FastMCP SDK proxy: client registration,
  consent, PKCE, encrypted state, refresh and per-request user credentials.
  Preserve application identity without falling back between identities.
- Retain four Bitable read tools; add Wiki/resource resolution, paginated Docx blocks,
  online Sheets metadata/ranges/formulas, and bounded Drive XLSX reads.
- Accept Base and Wiki roots, discover visible tables, and preserve validated table/view
  selections. Never guess a write target when the URL does not select a table.
- Add setup/doctor guidance and Chinese, English and Japanese installation instructions.
  Distribute a wheel, source archive and SHA256 checksums through GitHub Releases.

### Optional guarded changes

- Add prepare_change, commit_change and get_change_status for 15 named operations:
  bounded Bitable record create/update and basic Base/table/field creation; Docx
  creation/text insertion/replacement; Sheets creation/worksheets/values/formulas/
  append/basic formatting; XLSX creation and restricted cell edits.
- Keep all writes disabled by default. Require actual granted scopes, operation/resource
  allowlists, actor/content-bound previews and explicit confirmation. No deletion,
  arbitrary API or shell tools are exposed.
- Persist single-dispatch receipts and cross-process resource leases. Unknown outcomes
  stop writes until offline reconciliation; previews expire and snapshots are rechecked.
- Preserve unrelated OOXML parts during supported XLSX edits. Same-token overwrite
  remains experimental, separately configured and disabled by default.

### Compatibility and fixes

- Support granular user base:record:read with Base v3 reads, preserving raw matrix and
  metadata. Bind pagination to user/table/view/revision, with an explicit page-size cap.
- Accept the live-verified granular Sheets write scope while retaining all write gates.
- Allow worksheet-specific URLs under an already-authorized workbook; sheet-only grants
  cannot widen and payload worksheet IDs cannot escape the confirmed target.
- Add bounded read retries, concurrency/deadline handling and macOS/Windows onboarding CI.
- Update FastMCP to 4.1.6 and dependency floors/hash lock for dnspython 2.9.2 and
  opentelemetry-api 1.45.2 security fixes.

### Validation and limits

- 380 mock tests, Ruff, source/wheel builds and independently installed-wheel checks pass.
  CI covers Python 3.11–3.13, resolved/locked dependencies, macOS/Windows onboarding
  and public-advisory dependency auditing.
- Live ChatGPT browser OAuth checks cover four resource reads and all 15 operation
  types / 17 successful business requests with read-back. Two real Feishu identities
  passed private-resource and receipt isolation. Expired previews and snapshot conflicts
  were rejected; an additional approved formatting write established the conflict.
- A separate November 18 CLI-authenticated test transport exercised the business APIs;
  it is not the product's authentication backend. See docs/live-validation.md for dates
  and exact method boundaries. Private identities, links and test data are not distributed.
- Real personal revocation/reconnection is mock-covered only. Real concurrent load,
  two independent ChatGPT accounts, large-dataset/view acceptance and XLSX version-history
  behavior remain unverified. Snapshots are not atomic CAS against external editors.
- Complex document block edits, advanced field writes, full Base reconstruction and
  international Lark support are outside this release. The project remains self-hosted.

## 0.2.0rc1 — 2026-11-13 (historical pre-release)

The initial personal OAuth/read-tools candidate was distributed as `v0.2.0-rc.1`.
That snapshot used synthetic validation and predates the guarded changes, later
compatibility fixes and December browser acceptance included in 0.2.0.
Its original release assets are preserved and are not replaced by this release.

## 0.1.1 — 2026-11-06

- Redact credentials used by each in-flight request, including both attempts of a refreshed read, even when concurrent calls replace the cached tenant token. Credentials are retained only for that request, not in an accumulating token history.
- Identify the offending field and expected value format in record-creation validation errors. Submitted values remain omitted; field names are bounded and control characters escaped.
- Upgrade FastMCP to 4.1.5 and python-dotenv to 1.2.4, regenerating the hash lock with compatible existing dependency pins. FastMCP no longer pulls in the unused Keyring extras; this server's authentication remains unchanged.
- Upgrade GitHub's checkout/setup-python Actions to v7 for hosted runners. Test hash-locked installation on Python 3.11–3.13 and independently resolved installation on Python 3.12, with `pip check` in each lane.
- Run CI and public-advisory dependency auditing weekly as well as on pushes and pull requests.

Validation: 216 mock-based tests, lint and `pip check` passed locally with both hash-locked and independently resolved dependencies. Wheel installation and stdio tool discovery passed. The lock's 70 applicable dependencies have no known vulnerabilities in the public-advisory scan. The added regression tests use fictional data and MockTransport. No real Feishu records are read or written during this maintenance. The limitations documented for v0.1.0 still apply: public-release live view/write semantics and ChatGPT web OAuth integration are not verified.

## 0.1.0 — 2026-10-22

Initial public release, independently implemented from an earlier private prototype's generic requirements.

- URL-driven Base and table metadata, full field configuration, paginated raw records, and schema inspection tools.
- Forward an optional view identifier to record reads; preserve upstream fields and pagination metadata.
- Tenant application credentials, cached token refresh, bounded HTTP timeouts, and safe read retries.
- Strict URL validation and operator-configured table access controls.
- Read-only tool registration by default; optional single-record creation requires an explicit write allowlist, field validation, and caller confirmation.
- Streamable HTTP at `/mcp`, optional stdio transport, and bearer authentication for remote HTTP use.
- Mock-based tests, a buildable Python package, and installation/security documentation.

Validation: 203 Mock-based tests, lint, and package builds passed in GitHub CI on
Python 3.11, 3.12, and 3.13. Local Python 3.12 checks also covered a clean wheel
installation, stdio tool discovery, and a real localhost HTTP process serving only
fictional data. Credential/history scanning and dependency auditing passed before
publication. These checks are not a professional security audit.

Live Feishu view filtering, live record creation in this implementation, and
ChatGPT web OAuth integration remain unverified. Historical private prototype
tests are not evidence of external adoption or production use.
