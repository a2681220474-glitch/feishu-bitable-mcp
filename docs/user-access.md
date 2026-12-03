# 使用方式与授权边界

每位部署者使用自己的飞书应用、运行环境和账号，无需项目维护者批准，也无需把 Secret 交给维护者。

## 推荐：飞书本人授权

一次配置应用与 HTTPS 服务 → ChatGPT 添加 `/mcp` 并选择 OAuth → 飞书登录并同意读取 → 以该使用者身份读取资源。

`FEISHU_AUTH_MODE=user` 使用 FastMCP OAuth 代理，处理客户端注册、同意、PKCE、加密状态和刷新。MCP 客户端获得的凭证与飞书原始访问令牌分开，原始访问/刷新令牌不返回给客户端。

每次请求从认证上下文取得其用户凭证，不用一个全局个人 token 代替所有访问者。未登录、过期或撤销时不回退到应用身份。刷新可用时续期，否则在 ChatGPT 重新连接并登录；用户可在飞书撤销授权。

有效范围受用户自身权限、用户同意、应用 API 权限和企业策略约束，不能承诺覆盖所有网页内容。用户模式默认只注册读取工具。v0.2.0 可按[预览/确认配置](changes.md)开启明确资源上的写入和创建；实际授予 Scope 不足时拒绝，不把申请权限当成授予权限。

## 细粒度读取权限

保留旧配置兼容。应用使用细粒度权限时，可在私有 `.env` 明确配置需要的读取 Scope，例如：

```dotenv
FEISHU_USER_SCOPES=base:app:read base:table:read base:field:read base:record:read base:view:read docx:document:readonly sheets:spreadsheet.meta:read sheets:spreadsheet:read drive:drive.metadata:readonly drive:file:download wiki:node:retrieve offline_access
```

实际 scope 仍须在飞书应用及用户同意中获得。只有实际持有 `base:record:read`、没有旧记录读取 Scope 的用户请求才自动选 Base v3 读取；应用身份和旧授权继续使用原接口。
v3 保留原矩阵、字段 ID/类型和元数据，同时提供 record_id/fields；分页游标绑定用户、表、视图与 revision。请求超过 200 行时返回明确的 effective_page_size，继续跟随 page_token。
`total` 仅在上游提供时返回；`observed_record_count` 是末页累计位置，不是伪造的 API 总数。外部编辑导致版本变化时需重新分页。
写入的细粒度权限、白名单和开关另见 [changes.md](changes.md)，读取 Scope 不能授权写入。

## 兼容：应用身份

`FEISHU_AUTH_MODE=app` 保留企业自建应用模式。应用需获得目标资源权限；人的访问权不会自动传给应用。远程实例需配置适合客户端的 MCP 鉴权。旧记录创建仅在该模式按既有保护开启；新模式通过互斥开关统一预览/确认，兼容应用和个人身份。

## 运行位置

ChatGPT 网页端必须能从其网络访问服务。自己的电脑加 HTTPS 隧道，或服务器上的反向代理均可；应转发整个服务。飞书开发者后台不托管本项目的 Python 进程。

不需要为本项目到 OpenAI Platform 创建 API Key 或购买 API 额度。本项目不调用 OpenAI API；需要自己 ChatGPT 账号中可用的自定义 MCP 功能。

代码开源不等于提供公共托管服务。共享实例的运营者需负责隔离、凭证和企业应用可用范围；不要分享自己的 `.env` 或 OAuth 状态目录。

## 验证状态

v0.2.0 已通过模拟的完整链路：注册、同意、PKCE、授权码交换、MCP 读取、刷新、撤销后拒绝，以及并发用户隔离。本项目另通过现有本人授权和专用传输桥完成[真实业务接口验证](live-validation.md)；2026-12-02–03 已通过公网 OAuth/ChatGPT 浏览器四类读取和 15 种受限变更/回读。同一 ChatGPT 账号下两个独立连接已绑定不同飞书身份，回执隔离及非共享资源拒绝通过；真人撤销与重连未作真实验收，仅有 Mock 覆盖；不能由一次成功推断全部场景。
