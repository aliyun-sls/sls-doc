---
pageClass: sls-starops-article
status: published
journey: 集成扩展
id: workbuddy-user-installation
title: 用 STAROps Skill 把诊断能力带进 WorkBuddy 工作台
---

<div class="sls-starops-article-crumb">
  <a href="/doc/starops/starops.html">STAROps</a> <span class="sep">/</span> <span>集成扩展</span>
</div>

# 用 STAROps Skill 把诊断能力带进 WorkBuddy 工作台

<div class="sls-starops-article-meta">
  <span>分类 · 集成扩展</span>
</div>

运维人员已经在通用 Agent 客户端里处理文档、代码和日常协作。服务报错时，可以直接在这个入口发起排查，让 STAROps 调取日志、指标和链路并返回证据。接入时要让客户端知道何时调用、怎样调用、如何验收，同时保留云账号权限和只读边界。

推荐的做法是：**用阿里云官方 Skill 统一触发条件、调用方式与边界，以 WorkBuddy 为具体落地，由本机 CLI 使用 RAM 身份连接 STAROps，再用真实任务完成验收。团队复用这份 Skill 和验收方法时，还要按客户端的实际条件重新核对。**

Skill 不把诊断模型或业务数据搬到本机。它提供调用数字员工所需的规则与脚本；数据访问和诊断仍由 STAROps 数字员工完成。

![](./assets/images/00-starops-agent-workbench-overview.png)

## 用 Skill 统一调用方式，用真实任务完成验收

这套接入方式涉及四个角色，各自负责一段工作：

| 角色 | 承担什么 | 边界在哪里 |
|---|---|---|
| 阿里云官方 Skill | 描述何时触发、怎样调用脚本、需要哪些配置，以及只读和 thread 使用规则 | 提供调用契约与脚本，不包含诊断模型或业务数据，也不代替本机依赖和云账号授权 |
| WorkBuddy | 理解用户意图，安装并识别 Skill，在用户批准后执行本地脚本，展示结构化结果 | 负责交互和本地编排，不接管 STAROps 的数字员工权限 |
| 用户与本机环境 | 准备 POSIX 运行环境、CLI、RAM 身份、必要的业务上下文，并审阅命令与网络授权 | 凭证和客户端权限由用户管理，不能写进对话或 Skill 包 |
| STAROps 数字员工 | 根据问题访问已接入的数据，开展诊断推理，并沿 thread 延续同一调查 | 实际能力受员工的数据来源、RAM 权限和服务端只读约束限制 |

四个角色连成一条完整路径：**官方 Skill 提供调用规则，Agent 工作台接收问题，本机 CLI 使用 RAM 身份，STAROps 数字员工完成诊断，真实任务检验结果。** 市场上架主要解决发现和分发；用户能否完成诊断，取决于这些环节是否都能工作。

官方 Skill 集中维护触发条件、脚本入口、配置变量、错误处理和 thread 规则，STAROps 团队无须为每个客户端重新解释调用方式。不过，各客户端的安装入口、shell 环境和权限模型仍有差异；复用这份 Skill 和验收方法时，兼容性要单独验证。

WorkBuddy 在本地沙箱执行 AI 任务。按照[《技能市场》](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)和[《常见问题》](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/FAQ)，第三方 Skill 的文件修改和系统命令以用户本人身份执行。文件、命令和网络操作是否询问，取决于当前[权限模式](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Permission-Modes)与规则；客户端里的「允许执行」只代表用户批准本机动作，STAROps 能访问什么仍由云账号身份和数字员工配置决定。使用默认模型时，输入输出会上传云端处理，因此本地执行不等于诊断数据全部留在本机。

## 为什么先用用户侧安装验证这条路径

验证这条路径时，先看用户能否完成真实任务。市场上架解决发现和分发，不能替代本机依赖、云账号身份、业务上下文和诊断结果的验证。

用户侧安装可以先走通这条链路：从阿里云官方仓库取得同一份 Skill，在用户自己的 WorkBuddy 中部署，使用用户自己的 RAM 身份调用 STAROps，再用只读任务检查结果。团队据此检查 Skill 的说明是否清楚、运行前提是否合理、错误能否处理，以及用户能否留在原入口继续调查。

这条路径适合个人接入和小范围试用。需要统一版本、批量分发或集中管控身份时，还要另建管理机制；每台机器上的个人安装不能视为集中交付。

无论最终选择哪种分发方式，验收都应覆盖四层：

| 验收层 | 要回答的问题 | 通过证据 |
|---|---|---|
| 能力契约 | Skill 是否来自可信来源，版本和调用规则能否核对 | 客户端识别 `alibabacloud-starops-chat`，能阅读当前 `SKILL.md` 和脚本 |
| 本地运行 | 当前机器是否具备契约要求的 shell、Python、CLI 和插件 | 版本符合要求，`run_starops.sh check` 通过 |
| 身份与上下文 | 当前 RAM 身份能否调用目标员工，employee/workspace/project 是否匹配 | STS 身份符合预期，真实请求没有身份或上下文错误 |
| 真实任务 | 用户问题能否变成 STAROps 的诊断动作并返回可核对的结果 | 只读 `chat` 返回当前员工的正确结果，同一调查能复用 thread |

![](./assets/images/01-four-layer-acceptance-flow.png)

其中，`check` 只覆盖本地运行和基础身份探测。当前官方 Skill 明确说明，它会探测 CLI、`starops --help` 和 STS `GetCallerIdentity`，不会验证数字员工权限、业务数据权限或服务端只读限制，也不代替版本核对。**接入完成判据必须包含真实任务，不能停在 `All checks passed.`。**

## 在 WorkBuddy 中配置并调用 Skill

以下操作在 macOS 或 Linux 的 POSIX 环境中进行。官方 Skill 的 shell wrapper 依赖 Bash、Python 3.9 及以上以及 POSIX 的锁和进程组能力；原生 Windows 只安装阿里云 CLI 仍不足以运行这套 wrapper。动手前还要确认：STAROps 中已有可用的工作空间和数字员工，员工已经具备目标诊断所需的数据访问与服务端只读约束。

### 安装官方能力契约

在 WorkBuddy 左侧打开「专家·技能·连接器」，切到「技能」，选择右上「添加技能」→「查找技能」。随后会打开会话并自动填入提示词，微调后确认操作对象即可：

::: details 查看查找并安装 Skill 的 prompt

```text
请帮我查找并自动安装能「name = alibabacloud-starops-chat」的 skill
```

:::

![](./assets/screenshots/01-workbuddy-skill-entry.png)

安装后，让 WorkBuddy 说明实际安装目录和识别到的 Skill 名称，并核对来源是否为 [`aliyun/alibabacloud-aiops-skills`](https://github.com/aliyun/alibabacloud-aiops-skills/tree/master/skills/middleware/starops/alibabacloud-starops-chat)。然后阅读目录下的 `SKILL.md`，以安装版本的说明为准。如果内置市场未搜到该 Skill，可以让 WorkBuddy 从上述官方 GitHub 仓库获取文件。

WorkBuddy 当前公开文档只承诺通过对话安装市场技能，从 GitHub 对话安装的表现可能随客户端版本变化。如果当前版本只搜索市场，可以改用「添加技能」→「上传技能」，上传从同一官方仓库取得的 Skill 包；包内顶层目录应包含 `SKILL.md`、`scripts/` 和 `references/`。这条备选路径同样不需要团队先上架市场。

### 准备本地运行环境与用户身份

先在本机终端检查阿里云 CLI 版本：

::: details 查看检查 CLI 版本的命令

```bash
aliyun version
```

:::

版本应为 3.3.3 及以上，并安装 `starops` 插件。需要安装或升级时，按当前 Skill 中的[《CLI 安装指南》](https://github.com/aliyun/alibabacloud-aiops-skills/blob/master/skills/middleware/starops/alibabacloud-starops-chat/references/cli-installation-guide.md)处理。机器上已有 CLI 时，不要直接覆盖；让 WorkBuddy 执行命令前，先审阅安装位置、PATH 修改和对现有环境的影响。

凭证由用户本人在自己的终端准备，不把 AK/SK 粘贴到 WorkBuddy 对话中。使用 RAM 用户，避免使用主账号。下面是一种 AK 配置方式，占位符替换为实际值：

::: details 查看配置 AK 与核对身份的命令

```bash
aliyun configure set \
  --mode AK \
  --access-key-id <RAM_USER_ACCESS_KEY_ID> \
  --access-key-secret <RAM_USER_ACCESS_KEY_SECRET> \
  --region cn-beijing

aliyun sts GetCallerIdentity
```

:::

`GetCallerIdentity` 能返回预期账号的 `AccountId` 和 `ARN`，说明当前 CLI 身份可用。配置完成后，WorkBuddy 只使用这份现有身份；不要让它在排查中更换 profile、尝试其他身份或重新配置真实凭证。

`CreateThread` 和 `CreateChat` 需要的 RAM 资源层级不同；使用 `get-data` 读取历史时，还需要 `GetThreadData`。以下示例按 API 授权表，把三项权限都收敛到 `cn-beijing` 下的目标员工。把 `<uid>` 和 `<employeeId>` 替换为实际值；只做首次对话时，可以不添加第三条：

::: details 查看最小 RAM 权限策略

```json
{
  "Version": "1",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "starops:CreateThread",
      "Resource": "acs:starops:cn-beijing:<uid>:digitalemployee/<employeeId>/thread/*"
    },
    {
      "Effect": "Allow",
      "Action": "starops:CreateChat",
      "Resource": "acs:starops:cn-beijing:<uid>:digitalemployee/<employeeId>"
    },
    {
      "Effect": "Allow",
      "Action": "starops:GetThreadData",
      "Resource": "acs:starops:cn-beijing:<uid>:digitalemployee/<employeeId>/thread/*"
    }
  ]
}
```

:::

资源格式分别见 [CreateThread](https://help.aliyun.com/zh/starops/developer-reference/api-starops-2026-04-28-createthread)、[CreateChat](https://help.aliyun.com/zh/starops/developer-reference/api-starops-2026-04-28-createchat) 和 [GetThreadData](https://help.aliyun.com/zh/starops/developer-reference/api-starops-2026-04-28-getthreaddata) 的 RAM 授权表。这些 Action 只覆盖 STAROps 会话与历史读取；数字员工能否读取日志、指标、链路等业务数据，还取决于它在 STAROps 侧已有的配置与服务端权限。

### 提供调用所需的业务上下文

当前上游 Skill 默认使用 `apsara-ops` 数字员工，workspace 和 project 默认为空。目标不是默认员工时，应显式设置员工；已经知道业务工作空间或项目时，一并提供，减少数字员工反复确认：

::: details 查看业务上下文环境变量

```bash
export STAROPS_AGENT_EMPLOYEE="<数字员工 ID>"
export STAROPS_AGENT_WORKSPACE="<已知工作空间>"
export STAROPS_AGENT_PROJECT="<已知项目>"
```

:::

这三项都按需配置，不是一律必填。当前上游虽然会读取 `STAROPS_AGENT_UID`，但不会把它转发给 API；默认 API endpoint 为 `starops.cn-beijing.aliyuncs.com`。非空环境变量会覆盖 `~/.starops/config.json` 中的同项配置，单次命令的 `--employee` 又会覆盖环境变量。升级 Skill 后先核对安装版本的变量表，避免沿用旧教程里的必填项或变量名。

### 用 check 排除本地问题，用真实任务验收链路

依赖、身份和上下文准备好后，让 WorkBuddy 在它实际执行 Skill 的环境中运行检查，而不是只在另一个终端里确认。默认安装目录如下；实际位置不同时，以安装结果为准：

::: details 查看运行 check 的命令

```bash
SKILL_DIR="$HOME/.workbuddy/skills/alibabacloud-starops-chat"
bash "$SKILL_DIR/scripts/run_starops.sh" check
```

:::

`check` 通过后，再发起一次只读 `chat`。先选一个结果容易核对的问题，例如查看当前数字员工挂载的 Skill：

::: details 查看首次只读调用的命令

```bash
bash "$SKILL_DIR/scripts/run_starops.sh" chat \
  --question "查看当前数字员工下面挂载的所有 skills，列出 skills 名称、内容、作用，最后用表格返回。" \
  --mode pipe
```

:::

如果返回的清单与当前数字员工相符，说明本地 wrapper 已调用 STAROps，指定员工能够响应，结构化结果也回到了 WorkBuddy。返回结果通常是一张表，列出 Skill 名称、目录组成（如 `SKILL.md`、`references/`、`scripts/`）和作用，字段和数量由实际结果决定。这次调用只验证连通性，还不能证明员工已接入目标业务数据，所以下一步要换成真实业务问题：

::: details 查看真实业务问题的调用命令

```bash
bash "$SKILL_DIR/scripts/run_starops.sh" chat \
  --question "请只读排查 <服务名> 在 <时间窗口> 出现的 <症状>，给出对应证据和仍需核对的内容。" \
  --mode pipe
```

:::

业务验收要同时核对回答和结构化状态：结果应为 `completed`，退出码为 0，`has_answer=true`、`complete=true` 且无错误，回答也要与所给服务、时间窗和症状相符。返回 `partial`、`no_answer`、HIL 等待或 `stopped` 时，都不能算完成。

提问时提供服务、时间窗口和异常现象即可，让数字员工承担后续取证。每次不带 `--thread` 的 `chat` 都会创建新 thread；同一问题的后续追问必须复用返回的真实 thread ID：

::: details 查看复用 thread 追问的命令

```bash
bash "$SKILL_DIR/scripts/run_starops.sh" chat \
  --thread "<上一步返回的真实 thread ID>" \
  --question "<针对同一问题的追问>" \
  --mode pipe
```

:::

如果命令以退出码 4 返回 `interactive_pending`，说明当前操作等待用户决定。向用户展示操作内容、选项和 `call_id`，确认后再提交当前选项；不要自动选择肯定项，也不要用新的 `chat` 代替这次确认：

::: details 查看提交交互确认的命令

```bash
bash "$SKILL_DIR/scripts/run_starops.sh" interact \
  --thread "<真实 thread ID>" \
  --call-id "<当前 HIL call_id>" \
  --decision "<用户选择的 option value>" \
  --mode pipe
```

:::

调用中断时保留原 thread，按当前 Skill 的 `reconnect` 说明恢复；`get-data` 只读取历史，不恢复待处理状态，`stop` 只用于用户要求取消的情况。不要编造 thread 或绕过 wrapper 直接调用底层命令，也不要在新会话里重复发起同一调查。

### 常见卡点按所在层处理

| 现象 | 先判断什么 | 处理方式 |
|---|---|---|
| 对话里只搜索市场，找不到该 Skill | 当前客户端是否支持从 GitHub 对话安装 | 核对官方仓库；改用「上传技能」导入同一来源的 Skill 包 |
| `check` 报 CLI 或插件不可用 | 二进制、插件和 PATH 是否属于同一运行环境 | 按具体报错安装或修正；重新打开终端后再查版本与 `check` |
| `GetCallerIdentity` 返回 401/403 | 当前身份、RAM 策略、IP 白名单或网络是否符合预期 | 停止后续调用，由用户修正凭证和权限；不要自动换身份继续尝试 |
| `check` 通过，真实调用仍失败 | 目标员工、workspace/project、STAROps RAM 权限和业务数据权限是否匹配 | 按远端错误核对上下文与权限；不要仅因 404 就盲改 endpoint |
| 返回 `partial`、超时或流中断 | 原 thread 是否还在、结果是否已部分可取 | 复用原 thread，按当前文档 reconnect/get-data；不要反复新建调查 |
| 返回 `interactive_pending` | 当前 HIL 的操作、选项和 `call_id` 是否已经展示并由用户确认 | 使用 interact 提交当前决定；范围不清或涉及变更时停止 |
| 原生 Windows 上 wrapper 无法运行 | 是否缺少 Bash 和 POSIX 能力 | 改用受支持的 macOS/Linux 或其他 POSIX 环境 |

## 迁移到其他 Agent 工作台时，复用方法并重新核对条件

把这套做法迁移到其他客户端时，需要重新核对四项条件，不能直接照搬 WorkBuddy 的安装按钮、默认目录或 shell 环境。

1. **能力契约能否被识别。** 客户端需要理解 `SKILL.md` 的触发与调用说明，并能保留 `scripts/`、`references/` 等完整内容。只支持市场对话安装时，评估本地上传或其他受支持的分发方式。
2. **本地运行条件是否成立。** 按当前 Skill 核对 Bash、Python、POSIX、CLI 和插件。客户端能执行任意命令，不代表这些依赖已经具备；客户端的执行环境还可能与用户终端使用不同 PATH。
3. **身份能否保持用户侧管理。** 凭证应由用户准备并由 CLI 读取，命令和网络动作需要可审阅。无法清楚说明身份来源和授权范围的客户端，不应直接进入真实业务调用。
4. **能否用真实任务和连续上下文验收。** 至少完成一次只读 `chat`，核对结果是否属于目标员工；同一调查继续复用 thread，出现 `partial` 或中断时按 Skill 的说明恢复，不要重复新建任务。

这四项检查用来确认客户端是否真的支持这套接入方式。官方 Skill 由同一仓库维护，客户端适配主要落在安装方式、运行环境和权限体验上。逐项核对后，团队才能知道新接入还缺什么、该验什么。

## 总结

官方 Skill 统一调用方式，用户侧安装先让这条路径跑通。最终验收仍要看用户能否提出一个真实运维问题，获得可核对的诊断回答，并沿同一 thread 继续调查。迁移到其他客户端时，安装入口、运行环境和权限体验都要重新核对，不能直接照搬 WorkBuddy。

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
