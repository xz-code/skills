---
name: apifox-import
description: Apifox 接口文档写入/导入。当用户要求把接口导入 Apifox、写接口文档、Apifox Open API 导入时使用。硬约束：import-openapi 的 input 必须传 JSON 字符串且不带 options，否则返回 201 空响应且静默不导入。
---

用 Apifox Open API 直接导入接口文档，不装 MCP/插件。

1. **通道** — `POST https://api.apifox.com/v1/projects/{项目ID}/import-openapi?locale=zh-CN`
   头：`Authorization: Bearer {令牌}`、`X-Apifox-Api-Version: 2024-03-28`、`User-Agent: ApifoxClient/1.0`。
   令牌/项目ID 向用户索取（Apifox 账号设置 → API 访问令牌；项目设置 → 项目 ID），不落任何文件。
2. **请求体（唯一可靠写法）** — `{"input": "<OpenAPI JSON 字符串>"}`。
   三个硬约束：① `input` 必须是 JSON 字符串，传对象会返回 201 空响应且静默不导入；
   ② 不要带 `options`，带了同样 201 空响应；③ 成功标志是 HTTP 200 + body `counters`，201 空 body = 没导入。
3. **鉴权** — 业务接口（除登录外）一律带 Bearer Token：根级 `security: [{"bearer": []}]` + `components.securitySchemes: {"bearer": {"type": "http", "scheme": "bearer"}}`；登录接口单独用 `"security": []` 覆盖。漏写会导致 Apifox 调试页无鉴权方式，需手动补。
4. **导入范围** — 接口规范里 `tags: ["目录名"]` 决定归属目录。同路径+方法默认**覆盖**既有接口记录；不要用覆盖策略碰旧项目里已有的接口，需要同路径强制新建时才传 `"options": {"endpointOverwriteBehavior": "CREATE_NEW"}`（唯一例外）。
5. **核查** — 导入后用导出接口核对：`POST /v1/projects/{项目ID}/export-openapi?locale=zh-CN`，body `{"scope":{"type":"ALL"},"options":{"oasVersion":"3.0","exportFormat":"JSON"}}`；不带 `?locale=zh-CN` 会一直 201 空响应。201 空响应 = 排队未返回，属正常，换 GET/其他参数无效。
6. **OpenAPI 源文件** — 存入当前项目的接口文档目录,命名 `*-OpenAPI-YYMMDD.json`,作为可复用的再导入凭据。
7. **安全** — 令牌只在对话中传输使用；对话内容外发前提醒用户到 Apifox 账号设置作废重建。
