---
pageClass: sls-starops-article
status: published
journey: 集成扩展
id: starops-mcp-integration
title: 用 STAROps MCP 将工具面接入 Harness 工作流
---

<div class="sls-starops-article-crumb">
  <a href="/doc/starops/starops.html">STAROps</a> <span class="sep">/</span> <span>集成扩展</span>
</div>

# 用 STAROps MCP 将工具面接入 Harness 工作流

<div class="sls-starops-article-meta">
  <span>分类 · 集成扩展</span>
</div>

已有 Harness 需要读取 STAROps 中的 Thread 和产物，或在授权后发起对话并处理结果时，可以通过 STAROps MCP 将这些对象和操作纳入现有工作流。接入时需要理解数字员工、Thread、Mission、Artifact 之间的关系，用返回的标识组织后续调用，并用权限限定读写边界。

MCP（Model Context Protocol）是一套连接 Agent Harness 与外部系统的开放协议。它统一工具的发现、参数描述、调用和结果返回，让 Harness 能用同一方式接入不同系统；Agent 的推理和任务流程仍由 Harness 组织。

STAROps MCP 的本质是 STAROps OpenAPI 的托管适配层，而不是新的诊断引擎。OpenAPI Explorer 将数字员工、会话、产物、Mission 等现有操作映射为 `STAROps-20260428-<操作名>` 工具，STAROps 服务端继续执行操作，数字员工继续在已有连接器和权限范围内取证。MCP 只提供标准化调用入口，不新增数据、权限或诊断能力。

STAROps Skill 封装诊断对话的触发规则、调用脚本、配置和 thread 约定，复用的是一套诊断流程。两者都能在不同的 Harness 中使用：要复用诊断方法用 Skill；要在自有工作流中组合 STAROps 操作、处理结构化结果并控制写权限时使用 MCP。

## 从工具清单理解对象关系

连接 STAROps MCP 后，客户端会看到一组可以按任务组合的 OpenAPI 工具。在 Qoder CLI 1.2.7 中，连接后返回 50 个 `STAROps-20260428-*` 工具；实际数量和清单以服务端返回为准，完整清单见 [STAROps MCP 官方页](https://help.aliyun.com/zh/starops/user-guide/starops-mcp)。

![](./assets/screenshots/01-qoder-mcp-ready.png)

工具数量描述了接入面的宽度，对象关系决定一次任务应当怎样组合工具。读取 Thread、定位 Mission 产物和修改数字员工配置作用于不同对象，不能因为对应工具同时出现在列表里，就把它们放进同一条默认流程。

| 对象 | 关键标识 | 主要读取操作 | 可能的状态变化 |
|---|---|---|---|
| 数字员工 | `name` | `ListDigitalEmployees`、`GetDigitalEmployee` | 创建、更新、删除员工，以及修改 UModel、技能等配置 |
| Thread | `threadId` | `ListThreads`、`GetThread`、`GetThreadData` | 创建、更新、删除 Thread；`CreateChat` 向其中写入消息并触发数字员工处理 |
| Mission / Task | Mission `name`、Task 标识 | `GetMission`、`ListMissions`、`ListTasks` | 创建、更新、删除 Mission，运行 Mission Task |
| Artifact | `artifactPath` | `ListArtifacts`、`GetArtifact` | 创建产物上传凭证等写操作 |

外部 MCP 服务、Satellite 和 Ticket 也有各自的操作。它们分别管理接入配置、环境代理和票据，不应混入一次 Thread 与产物读取链。客户端里出现某个工具，只说明工具已经公开；能否调用由权限决定，是否进入默认流程还要看任务目的和副作用。

![](./assets/images/01-starops-mcp-object-model.png)

以读取一次巡检结果为例，先确定数字员工的 `name`，再通过 Thread 列表取得 `threadId`，读取会话元数据、消息和任务信息，最后沿任务目录找到 `artifactPath`。Harness 需要保存这些标识及其关系，后面的调用才有明确输入。换成其他客户端，连接方式可以改变，这套对象关系仍然适用。

## 让权限约束对象读写

对象关系说明下一步要访问什么，权限决定这次访问是否被允许。开始前确认 STAROps 已开通，目标地域为 `cn-beijing` 或 `ap-southeast-1`，目标工作空间和数字员工已存在。围绕数字员工的读写涉及三层权限，它们不能相互替代：

| 层次 | 需要什么 | 约束什么 |
|---|---|---|
| MCP 连接 | `openapiexplorer:InitializeApiMcpServerConnection` | 当前 RAM 身份能否连接 MCP Server |
| 具体操作 | `starops:<Operation>`，如 `starops:ListThreads`、`starops:GetArtifact`、`starops:CreateChat` | 当前身份能否读取或改变对应对象 |
| 数字员工的数据权限 | 员工已有的数据来源、连接器、UModel、工具与运行角色 | 数字员工能访问哪些日志、指标、链路和实体数据 |

只读取已有 Thread 和产物时，按实际对象链逐项列出需要的 `List*`/`Get*` Action。创建 Thread、发起对话、运行 Mission 或修改配置时，再添加对应的写 Action，不要直接挂 `starops:*` 或使用主账号。`CreateThread`、`CreateChat` 和 `GetThreadData` 的资源层级不同，生产策略应按各 API 的 RAM 授权表分别收敛到目标员工。

![](./assets/images/02-starops-mcp-permission-boundary.png)

### 用 OAuth 接入交互客户端

OAuth 主路径需要 RAM 管理员在 OAuth 应用页面安装官方应用 **OpenAPI MCP Server**，将分配类型设为「按需分配」，并把需要接入的 RAM 用户或角色加入「允许访问的身份」。浏览器提示 `账号未允许当前身份访问该应用` 时，先检查这层允许名单。

STAROps MCP 支持 Streamable HTTP 和 SSE。只支持 STDIO 的客户端需要按认证方式选择桥接：OAuth 使用 `npx -y mcp-remote-alibaba-cloud`，并准备 Node.js；AccessKey 静态凭证使用 `mcp-proxy`。先备份客户端现有配置，再按客户端文档添加 MCP 服务。以 Qoder CLI 为例：

::: details 查看接入 Qoder CLI 的命令

```text
qoder mcp add --transport http -s user starops-openapi "<官方 Streamable HTTP 地址>"
qoder mcp list
qoder mcp get starops-openapi
```

:::

用户级配置写入 `~/.qoder/settings.json` 的 `mcpServers.starops-openapi`，内容只有地址和 `type: "http"`，不包含密钥。修改配置后重新加载会话或客户端。Qoder CLI 首次 OAuth 需要在交互式 TUI 中通过 `/mcp` 发起，选择 User → `starops-openapi` → Authenticate；非交互的 `qoder -p` 不能发起首次 OAuth，令牌缓存后的新会话可以直接调用工具。

新会话里既要看到 `STAROps-20260428-*` 工具，也要完成一次只读调用。Connected 和工具数量只说明连接与发现状态，`ListDigitalEmployees` 成功也只代表这一类查询可用，不能代替后续对象链检查。

## 用返回标识串起读取链

对象关系给出访问路径，每次返回则提供下一步需要的输入。常规工具结果通常是 `content[0].text` 里的 JSON 字符串，里面再包装 OpenAPI 的 `headers`、`body` 和 `statusCode`。调用方先取字符串，再做 JSON 解析：

::: details 查看工具返回结果的结构

```json
{
  "headers": { "x-acs-request-id": "<request-id>" },
  "body": { "...": "..." },
  "statusCode": 200
}
```

:::

成功时读取业务字段并保留请求 ID；失败时通常以 `isError=true` 返回 `code`、`message`、`data`，其中可能有 `requestId`、`popRequestId` 和 `detail`。排障时保留工具名、脱敏参数、时间和客户端日志，不记录 OAuth 令牌、AccessKey、完整签名 URL 或未脱敏业务数据。

遍历对象链时，还要处理三项通用控制：

- **地域**：`x_mcp_region_id` 支持 `cn-beijing` 和 `ap-southeast-1`，省略时默认 `cn-beijing`；它和 MCP 服务地址域名中的地域不是同一层概念。
- **分页**：`maxResults` 控制单页大小，`nextToken` 取下一页，空 `nextToken` 通常表示末页；不要把上一页的 token 用于不同查询参数。
- **过滤**：`x_output_jmespath_filter` 只过滤 `body`，`headers` 和 `statusCode` 保持不变。例如 `{total: total, first: digitalEmployees[0].name}` 可以只保留需要的字段，避免把大响应整段带回上下文。

### 沿 Thread 与 Mission 定位产物

先用 `ListDigitalEmployees` 的 `name` 过滤目标员工。需要核对员工状态或数据边界时，再用 `GetDigitalEmployee` 读取 `status`、`roleArn`、`toolPolicy` 和默认规则。随后按下面的关系读取一个已有 Thread 及其产物：

| 步骤 | 调用 | 返回怎样成为下一步输入 |
|---|---|---|
| 1 | `ListThreads`：`name`、`maxResults`，按需加 `filter`、`status`、`nextToken` | 从 `threads[]` 选择目标 `threadId`；列表很大时先过滤，不遍历全部历史 |
| 2 | `GetThread`：`name` + `threadId` | 核对 `digitalEmployeeName`、标题、状态和时间；如有任务信息，用它限定后续产物范围 |
| 3 | `GetThreadData`：`name` + `threadId`、`maxResults`，需要时传 `nextToken` | 读取 `messages[]`、`contents`、`events`、`artifacts` 等结构，确认消息与目标问题对应，并保留任务线索 |
| 4 | `ListArtifacts`：`name` + 目录 `artifactPath` | 按返回的 `path`、`isDirectory`、`size` 逐层定位文件；目录不存在时可能返回 200 空列表 |
| 5 | `GetArtifact`：`name` + 文件 `artifactPath` | 读取文件或附件，并与上一步的 `size` 对照，不只检查 JSON `body` |

这条读取链依靠标识传递继续推进：`name` 限定数字员工，`threadId` 限定会话，任务信息限定产物范围，`artifactPath` 最终定位目录或文件。Harness 应把这些字段作为结构化数据保存并传给后续调用；模型摘要便于人阅读，不能替代这些字段。

`GetThreadData` 不一定直接给出 `artifactPath`。没有明确路径时，先根据 Thread 的任务信息确认任务目录，再从产物根目录逐层调用 `ListArtifacts`，不要凭报告命名规则拼路径。目录层级以实际返回为准，例如 `missions/<mission>/artifacts/YYYY-MM/MM-DD/`。`artifactPath` 在 `ListArtifacts` 中是目录，在 `GetArtifact` 中是文件，不能混用。不存在的目录也可能返回 200 空列表，因此要检查父目录和条目内容，不能仅凭状态码判断已经找到产物。

`GetArtifact` 可能把 Markdown 文件作为附件返回，包装体 `body` 为空对象。此时检查 `content-disposition`、`content-type`、`content-length`，在客户端保存或打开附件，并与 `ListArtifacts` 返回的 `size` 对照。不同客户端的附件呈现可能不同，空 `body` 在这里不代表读取失败。

读取完成后，核对 `threadId` 与 `digitalEmployeeName` 是否一致，产物路径和文件大小是否能够对应，并确认全程只调用了 `List*`/`Get*` 工具。某一步没有返回数据时，就停在该步检查对象和路径，不要用占位值补齐后续结果。

## 按对象变化确认写操作

只读操作沿已有对象取数，`CreateThread` 和 `CreateChat` 会新增对象、写入消息或触发数字员工执行。确认一次写操作，需要分别回答三个问题：操作作用于哪个对象，立即返回了什么，哪些状态已经保存。接口返回成功只是其中一项。

这些调用必须单独授权。开始前再次调用 `GetDigitalEmployee`，读取目标员工的 `status`、`roleArn`、`toolPolicy` 和默认规则。需要独立会话时，创建一个带测试标记的 Thread，与既有会话区分；优先使用受控的测试员工，只发送一条只读问题，不发送配置变更、执行任务、删除或发布指令。出现非预期工具调用、`agents` 事件或外部副作用时停止。

| 步骤 | 调用 | 对象变化与需要保存的结果 |
|---|---|---|
| 1 | `CreateThread`：`name`、可选 `title`、`variables` | 创建新的 Thread；保存 `requestId` 和新的 `threadId` |
| 2 | `GetThread`：`name` + 新 `threadId` | 核对新对象的 `digitalEmployeeName`、标题和创建时间 |
| 3 | `CreateChat`：`digitalEmployeeName`、`threadId`、`action="create"`、一条只读 `messages` | 向指定 Thread 写入消息并触发处理；保存即时返回的 `messages`、`traceId`、`requestId`，检查 `tools`、`agents`、`events`、`artifacts` |
| 4 | `GetThread` + `GetThreadData` | 读回 Thread 当前元数据和已经保存的消息；即时回答与历史状态分开核对 |

消息项包含 `role` 和 `contents`，例如 `{"type":"text","value":"<只读问题>"}`。`CreateChat` 可能返回多段 `messages` 数组，而不是常规的 `headers`/`statusCode` 包装。解析时检查 `thread_title_updated`、`thinking`、`task_finished`、`stream_done` 等事件，以及是否出现 `tools` 或 `agents`；`thread_title_updated` 表示系统可能自动更新 Thread 标题，也属于需要记录的对象变化。

即时返回说明这次执行产生了哪些消息和事件，历史接口说明哪些状态已经保存。回答和 `traceId` 可能只出现在 `CreateChat` 的即时返回中，而 `GetThreadData` 的返回中可能只有用户消息；不能因为历史接口调用成功，就认定回答也已从历史接口读回。依赖历史回答时，要确认对应消息确实存在。

数字员工、UModel、技能、Mission、外部 MCP 服务、Satellite 和 Ticket 的管理操作也会改变对象状态，应沿用同样的确认方式：记录目标和原状态，逐项授权，调用后读取新状态，并明确保留、回滚或删除方式。测试 Thread 删除前备份测试记录并单独确认，需要 `starops:DeleteThread`，不要删除既有或共享诊断数据。

## 将对象模型复用到运行环境

读写链跑通后，换运行环境主要改变凭证和客户端适配，数字员工、Thread、Mission、Artifact 的对象关系不变。交互环境与无人值守流程可以分别选择：

| 方式 | 适用场景 | 凭证与接入方式 |
|---|---|---|
| OAuth | 有浏览器的交互环境 | 浏览器完成授权，令牌由客户端缓存；权限属于完成授权的 RAM 身份 |
| AccessKey/STS + `mcp-proxy` | CI/CD、无头 Agent、无人值守流程 | 专用 RAM 用户或角色提供凭据，本地代理换取短期令牌；不使用主账号 AccessKey |

静态凭证路径先授予系统策略 `AliyunOpenAPIMCPServerStaticCredentialAccess` 和实际需要的 `starops:<Operation>`，在一台有浏览器的机器上完成预检查，再启动代理：

::: details 查看启动 mcp-proxy 的命令

```bash
uvx alibabacloud.mcp-proxy@latest pre-check --site-type CN
uvx alibabacloud.mcp-proxy@latest --server-url "<官方 MCP 地址>" --site-type CN
```

:::

AK 通过环境变量或 `aliyun configure` 等本地凭证链提供，不写进仓库、聊天记录或 MCP 配置。代理启动后分别核对 `initialize`、`tools/list` 和实际只读调用；初始化与工具列表成功只说明连接和发现正常。生产自动化优先使用可轮换的 STS/角色凭据，并明确代理进程、凭证轮换和吊销方式。

换用其他客户端时，重新检查四项条件：是否支持 Streamable HTTP 或 SSE；OAuth 或静态凭证怎样配置；配置修改后怎样重载；附件和流式消息怎样呈现。Qoder CLI 的配置文件、OAuth 入口和日志位置不能原样套用到其他客户端。

## 总结

团队启用前，还要按自身环境检查：

- **最小权限**：用独立身份核对连接 Action 和每个操作 Action，不以较宽权限下的成功调用代替隔离检查。
- **审计与审批**：检查 ActionTrail 是否记录相关调用，以及 HIL 对需要人工确认的操作如何处理。
- **长任务与恢复**：检查长任务超时、流式中断和 `CreateChat` 的 `reconnect`/`stop` 行为。
- **客户端结果**：分别确认附件、流式消息、分页和错误信息能否被程序继续使用。
- **数据与凭证**：明确测试 Thread 的保留或删除、代理进程退出、凭证轮换和吊销方式。

**STAROps MCP 的价值，在于把工具调用转化为由标识串联、权限约束、状态可确认的工作流。** 数字员工、Thread、Mission、Artifact 的关系决定怎样继续调用，三层权限决定可以读写什么，即时返回与持久状态共同说明操作结果。迁移到另一个 Harness 时，连接配置和结果呈现需要重新适配，这套对象与状态判断仍然适用。

## 相关入口

- [返回 STAROps 最佳实践首页](/starops/starops.html)
- [打开 STAROps Playground](/playground/staropsdemo.html)
- [进入 STAROps 控制台](https://starops.console.aliyun.com)

<style>
.sls-starops-article .vp-doc details {
  margin: 12px 0;
}

.sls-starops-article .vp-doc details > summary {
  font-size: 14px;
  line-height: 1.6;
}

.sls-starops-article .vp-doc img {
  display: block;
  width: 100%;
  max-width: 640px;
  aspect-ratio: 16 / 9;
  object-fit: contain;
  margin: 10px auto 2px;
  background: #f7f9fc;
  border: 1px solid var(--sls-starops-border, #e6ebf3);
  border-radius: 10px;
  box-shadow: none;
}

.sls-starops-article .vp-doc p {
  line-height: 1.85;
  margin: 14px 0;
}

.sls-starops-article .vp-doc h2 {
  margin-top: 36px;
}
</style>
