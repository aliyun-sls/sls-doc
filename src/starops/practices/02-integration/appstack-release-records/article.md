---
pageClass: sls-starops-article
status: published
journey: 集成扩展
id: appstack-release-records
title: 用 STAROps 追溯云效 AppStack 发布
---

<div class="sls-starops-article-crumb">
  <a href="/doc/starops/starops.html">STAROps</a> <span class="sep">/</span> <span>集成扩展</span>
</div>

# 用 STAROps 追溯云效 AppStack 发布

<div class="sls-starops-article-meta">
  <span>分类 · 集成扩展</span>
</div>

团队已经用 Codeup 管理代码，用 Flow 执行构建和测试，再通过 AppStack 把应用交付到测试或生产环境。STAROps 也接入了代码仓库和流水线，仓库、提交和运行记录都能查到，值班时却仍可能回答不了：当前线上这个应用，是由哪次交付产生的？

要把这个问题回答完整，还得知道它对应哪次阶段执行、哪个部署单和部署版本。

负责平台接入和方法建设的人，需要把这些关系组织起来：发布负责人据此说清每个版本怎样产生，SRE 据此判断发布后的异常属于哪次交付，后续会话和巡检也能复用同一套关系。只关心 Flow 构建状态，不必再接一层 AppStack 模型；审批、部署或回滚等写操作，也不在这条只读发布溯源链路里。

**Codeup 提供代码事实，Flow 提供执行事实，AppStack 提供应用交付事实。STAROps 接入 AppStack，是为了补齐连接研发事实与运行事实的交付上下文。**

## 从工具分工到事实分工

Codeup、Flow、AppStack 经常出现在同一条研发链路里，但三者记录的事情不同。看清这一点，才能理解为什么接入 Codeup 和 Flow 后，一次发布仍可能缺少应用、环境、阶段执行和部署版本这些交付事实。

| 产品 | 负责的事实 | 典型对象 | 在发布溯源中的作用 |
|---|---|---|---|
| [Codeup](https://help.aliyun.com/zh/yunxiao/use-cases/code-management-3) | 代码在哪里、发生了什么变化、怎样完成评审 | 代码库、分支、commit、合并请求 | 核对本次发布对应的代码变化与 commit |
| [Flow](https://help.aliyun.com/zh/yunxiao/user-guide/appstack-application-delivery-vs-flow-pipeline) | 构建、测试和部署步骤怎样自动执行 | 流水线、任务、运行实例、构建制品 | 核对镜像构建、测试与执行过程 |
| [AppStack](https://help.aliyun.com/zh/yunxiao/user-guide/what-is-application-delivery) | 哪个应用、使用什么编排、交付到哪个环境、形成哪个版本 | 应用、部署编排、环境、研发流程与阶段、部署单、部署版本 | 确定应用、环境、阶段执行、部署单与部署版本 |

这条交付链由云效完成，STAROps 不参与代码构建和部署。STAROps 关注的是交付发生以后，怎样找到并核对这些事实。

AppStack 构建在 Flow 之上，把原本独立的流水线归入应用，再补上环境、版本和发布管控。代码与运行记录仍分别留在 Codeup 和 Flow。因此，发布溯源不能只查其中任何一个系统：commit 要回到 Codeup，构建与运行要回到 Flow，应用、环境、阶段执行和部署版本要回到 AppStack。

放到 STAROps 里，这个分工同样成立。当前可以分别接入 [Codeup](https://help.aliyun.com/zh/starops/user-guide/connect-to-apsara-devops-codeup) 和 [Flow](https://help.aliyun.com/zh/starops/user-guide/connect-to-apsara-devops-flow)，没有 AppStack 原生连接器。代码仓库、流水线和相关执行信息可以因此进入数字员工的工作范围；AppStack 应用、阶段执行、部署单和部署版本不会自动出现，AppStack 阶段流水线也不一定进入 Flow 连接器的可选范围。一次交付是否完整可见，还要单独检查 AppStack 这一层。

![](./assets/images/01-delivery-vs-evidence-chains.png)

## 从数据接入到交付上下文

只给数字员工增加一个 AppStack 查询入口，它仍要在每次问题里临时判断：先查应用还是先查流水线，阶段执行和部署单是什么关系，部署版本怎样对应线上服务。每次都可能换一条查询路径。

要减少这种临时判断，需要先把稳定的交付上下文建起来：

- **归属**：应用关联哪个代码仓库，由哪些流程和阶段交付，运行在哪里。
- **路径**：追溯发布时从哪个对象开始，下一步到哪里核对。
- **边界**：哪些关系有配置证据，哪些只是模型级关联，哪些实例尚未匹配。

有了这些信息，数字员工就不必每次重新猜对象之间的关系。它可以从应用找到发布流程，从阶段执行找到运行和提交，再从部署版本走到线上证据；线上出现异常时，也能反向找到产生当前版本的交付记录。

### 先明确“发布记录”指什么

AppStack 没有单独的“发布记录”对象。研发阶段执行记录、部署单、部署版本和变更请求各自记录交付的一部分事实。不先明确以哪类记录为主，接入后很容易把不同列表混在一起。

发布追溯以**研发阶段执行记录为主，用部署单与部署版本补充核对**。

| 对象 | 在发布追溯中的作用 | 不能据此断定 |
|---|---|---|
| 研发阶段执行记录 | 确定哪次发布在什么时候执行、状态如何，作为追溯起点 | 线上已经运行对应版本 |
| 部署单 | 核对一次具体部署动作的目标、状态和关联版本 | 构建镜像与线上镜像必然一致 |
| 部署版本 | 核对这次交付形成的版本、制品、环境和编排信息 | 它就是镜像 tag 或 commit |
| 变更请求 | 描述变更管理流程中的变更对象 | 在这条追溯链中，不能与阶段执行混为一张发布列表 |

最近一条流水线运行不一定是实际生效的发布，最近一次阶段执行也要结合状态和部署记录判断。确定主记录后，再用部署单与部署版本核对具体部署动作和交付版本。

### 再决定模型与源系统各自保存什么

阶段执行、commit、部署单和部署版本会随每次交付不断增加，完整状态以源系统为准。模型需要保存的是每次查询都会复用的稳定语义，不必再维护一份可能滞后的记录副本。

| 内容 | 推荐位置 | 理由 |
|---|---|---|
| 应用、研发流程、发布阶段及跨源关系 | STAROps UModel | 为每次查询提供稳定归属和路径 |
| 阶段执行、Flow 运行、commit、部署单与部署版本 | AppStack、Codeup、Flow | 保留每次发布的权威状态和完整字段 |
| 线上镜像、Trace、日志与资源指标 | ACK、ARMS、SLS、RDS 等数据源 | 按实际对象和时间窗核对发布后状态 |
| 查询顺序、关联规则和结论分类 | 查询 Runbook 与固定周期任务 | 让验证过的做法可以重复执行 |

**模型负责说明系统怎样组织，源系统负责说明这一次具体发生了什么。**

模型定义和实例数据也要分开。新建 AppStack 应用 EntitySet，只说明模型知道这类对象是什么，不代表应用、阶段执行和部署版本已经自动同步。实例之间能否匹配，还要看真实字段证据；证据不足时，关系应标为待确认。

### 语义怎样从真实配置中形成

自动建模与智能建模都从真实配置证据出发，根据模型覆盖范围分工，结果共同进入 UModel。智能建模方案必须经人工确认；自动建模按规则应用，必要时审阅。

![](./assets/images/02-semantic-modeling-flow.png)

[自动建模](https://help.aliyun.com/zh/starops/user-guide/automatic-modeling-via-connectors) 通过连接器探索已接入的数据，生成或更新模型，并分析与当前数字员工已有模型的关联，适合整理代码、流水线和运行侧基础模型。AppStack 特有的应用、流程和阶段，则通过 [智能建模（手工）](https://help.aliyun.com/zh/starops/user-guide/data-modeling-through-dialogue) 补充。

智能建模由人发起，数字员工读取云效 MCP 的真实对象并生成方案。人审阅主键、字段和关联依据后确认写入，不需要逐字段维护模型文件。

有三组关系必须核对：

- **应用与代码仓库**：使用 AppStack 中配置的代码仓库地址匹配 Codeup 仓库。
- **应用与运行工作负载**：使用部署编排中的集群和 namespace 匹配 Kubernetes Deployment。
- **发布阶段与流水线**：使用阶段绑定的流水线标识关联 Flow；没有匹配到现有实例时，只保留待确认逻辑关联。

应用名、仓库名和 Deployment 名称可能由不同人在不同时间维护，名称一致不能代替这些配置证据。证据不足的关系标为待确认，不作为确定的查询路径。**查询正确性比模型覆盖数量更重要。**

## 从能查到数据，到持续得到可信结论

接口能调通，只说明数据拿得到。模型写入并核对后，数字员工还需要一条稳定的取证路径：

![](./assets/images/03-evidence-to-judgment.png)

这条链发生在交付之后。模型给出查询方向，MCP 和连接器提供当次事实，运行数据用来验证部署后的实际状态。

### 查询沿模型关系展开

云效 MCP 可以读取应用、代码源、环境、编排、研发流程、阶段执行和部署单。STAROps 通过自定义 MCP 使用这些工具时，访问身份只授予所需的读取权限，发布、回滚和配置写入不进入这条路径。配置入口、网络模式与工具选择见 [STAROps MCP 服务配置](https://help.aliyun.com/zh/starops/user-guide/mcp-service-configuration)，云效侧接入方式见 [云效 MCP 工具使用说明](https://help.aliyun.com/zh/yunxiao/developer-reference/cloud-effect-mcp-tool-instructions)。

查询一个应用时，数字员工先根据模型确定相关仓库、流水线和运行对象，再读取当次阶段执行、Flow 运行、Codeup 提交、部署单和部署版本。它不必按名称逐个系统试探，也不需要把这些记录提前复制到 UModel。

模型级关系只说明业务上怎样关联，具体实例仍要核对字段。阶段执行与 Flow 运行可以按执行编号和起止时间对齐；缺少直接关联字段时，结果应标为待核验，不能因为编号相同就写成确定关系。

### 线上核验按版本、服务和时间窗对齐

发布记录说明交付侧发生了什么，线上是否运行对应版本还要另行核对。先比较构建镜像与当前线上镜像，再按服务和发布时间窗查询 ARMS Trace，在明细中核对部署版本，并通过 `trace_id` 关联 SLS 日志。

指标没有部署版本标签时，只能按服务和时间窗解释，不能直接归因到某次发布。Trace 没有返回记录，也要区分是指定范围内确实无数据，还是采样、接入或查询路径没有覆盖。

### 先验证一次，再持续核对

模型写入后，先用一个完整问题验证：数字员工能否从阶段执行开始，依次找到 Flow 运行、Codeup 提交、部署单和部署版本，再核对线上镜像与运行数据。

确认这条发布链可以反复回源核对后，再创建固定周期只读任务。之后每轮重新读取源数据，不固定历史 Pod、历史镜像或既有异常数量，报告仍按发布组织结果。

无论对话还是报告，都要说清结论的依据：

| 结论 | 成立条件 |
|---|---|
| 异常 | 有明确的错误 Trace、应用日志或指标证据，能够说明对象、时间和影响 |
| 正常 | 检查项成立且数据覆盖足够，不能只凭部署单成功判断 |
| 确认无数据 | 查询成功，但指定对象和时间窗内没有返回记录 |
| 未覆盖 | 数据源未接入、采样缺失或查询路径覆盖不足 |
| 待核验 | 关联键、镜像或不同来源证据不一致，需要继续核对 |

查不到 Trace 不能直接写成服务正常，慢 SQL 也不能直接解释成数据库资源不足。报告把这些情况分开，下一轮才知道该复核什么、该补哪项采集。

## 一条真实发布链的验证

先看云效交付链留下了哪些事实，再看语义关系怎样指导发布溯源，最后检查固定周期报告能否沿用同一套判断标准。

### 事实基础：云效交付链怎样留下记录

一个工单查询与分派应用包含 `ticket-web`、`ticket-service`、`dispatch-api` 三个服务，部署在上线前的测试 test 环境。代码保存在 Codeup，Flow 负责镜像构建和执行，AppStack 管理应用、环境、部署编排、测试研发流程与测试阶段。

应用还预置了周期请求，以及慢 SQL、500 和后台 CPU 负载，用于验证不同数据源能否按版本、时间窗和 `trace_id` 对齐。

AppStack 的 Kubernetes 编排分为 5 个顺序组，覆盖配置项、Service、Deployment、批量查询脚本与 CronJob。测试阶段共形成 1 次失败、5 次成功发布，生成 7 个部署版本；最近三次成功发布分别对应三个不同 commit。

![](./assets/screenshots/01-appstack-orchestration.png)

六次执行中有一次失败，追溯时就不能把最近一次运行直接当作线上版本。最近三次成功发布对应的 commit，也需要逐条回到 Codeup 和 Flow 记录复核。

### 上下文验证：语义关系怎样指导发布溯源

通过只读云效 MCP 读取真实对象后，智能建模生成方案并经人工确认写入。最终形成 3 个 AppStack EntitySet、7 条关联关系和 1 套查询 Runbook，模型回读 17 项均通过。三个新增 EntitySet 只有定义，尚无实例，实时发布数据仍经云效 MCP 查询。

![](./assets/screenshots/02-starops-mcp-modeling.png)

截图保留了方案审阅时的状态，界面计数早于最终写入。审阅时重点核对应用与仓库、应用与 Deployment、阶段与流水线的关联依据。

模型写入后，先在会话中核对应用、仓库、流程、阶段和运行对象的关系，确认当前能取得的证据与缺口：

![](./assets/screenshots/03-dialogue-and-mission-creation.png)

关系核对后，再用一个完整问题验收最近三次发布：

> 这个应用最近三次 AppStack 发布分别对应哪些 commit、部署单和部署版本？当前线上镜像是否与构建一致，发布后有哪些异常证据？缺少依据的关联请单独标明。

数字员工按这条路径读取 Flow 运行、Codeup 提交、部署单与部署版本。对缺少直接关联字段的阶段执行与 Flow 运行，回答标为“时间对齐，待核验”；ARMS 中的部署版本则逐项在 Trace 明细中核对，未把资源属性筛选结果当作依据。

当前生效发布的阶段执行、commit、部署单和部署版本均可逐项回查，三个服务的构建镜像与线上镜像一致。历史发布中的镜像不一致和孤立 APM 错误计数仍保留为待核验项。

### 持续验证：首轮报告能否沿用同样的判断标准

对话验证后，将查询约定固化为固定周期只读任务。任务创建成功只说明调度可以运行，首轮报告仍要按相同对象和时间窗重新取数，并沿用已经验证的判断标准。

| 检查项 | 首轮结果 | 怎样解读 |
|---|---|---|
| 发布与版本 | 窗口内无新发布；当前生效发布的部署单、构建镜像与线上镜像一致 | 没有新发布时，仍能说明当前线上由哪次交付产生 |
| ACK 运行状态 | 三个 Deployment 均为 1/1/1，Pod 重启次数为 0；SLS 事件库中的 69 条 Kubernetes 事件均为 Normal | 部署事实与运行事实分别核对 |
| 500 与慢 SQL | 业务窗口内 6 次 500、6 条慢 SQL；查询窗口分别为 7 次和 7 条 | 错误 Trace、应用日志与 APM 计数按相同的时间窗规则互证 |
| RDS 资源 | CPU 均值约 0.44%，未见资源瓶颈迹象 | 慢 SQL 与资源瓶颈分别判断 |
| 后台任务 | worker Trace 在 ARMS 中返回 0 行 | 记为未覆盖，不把查询缺失写成正常 |

这些读数来自预设验证负载，重点看报告能否把异常、资源状态和采集缺口分开。

![](./assets/screenshots/04-inspection-result.png)

慢 SQL 有应用日志、Trace 和独立慢日志互证，但 RDS CPU 均值很低，不能把它直接归因于 CPU 不足；worker Trace 返回 0 行属于采集覆盖缺口。前者要继续看 SQL 与调用，后者要先补采集，不能合并成一句“数据库异常”或“后台正常”。

有了这份基线，下一轮可以沿相同的发布关系和服务范围，按同样的时间窗规则继续核对。未覆盖项也会保留下来，提醒团队补齐采集，避免缺口在后续报告里消失。

## 总结

云效继续保存代码、执行和应用交付记录，UModel 保存稳定的应用归属与跨源关系，数字员工在需要时回源查询。模型不另存一份发布副本，源系统仍保留完整状态，查询则有稳定的起点。

这条路径稳定以后，发布负责人和 SRE 面对的是同一个应用、同一个版本和同一组关联，不必各自拼接 Codeup、Flow、AppStack 与运行数据。后续会话和固定周期任务也能继续沿这套关系工作，减少每次发布对个人经验的依赖。

**接入的完成标准，是团队面对一次变化时，能够从同一套事实出发作出判断，并在之后重新核对。** 模型对象数量、工具调用次数和报告篇幅都不能代替这一点。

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
