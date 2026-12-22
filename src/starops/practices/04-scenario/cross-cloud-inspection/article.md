---
pageClass: sls-starops-article
status: published
journey: 场景能力
id: cross-cloud-inspection
title: 跨云场景下的智能运维实践
---

<div class="sls-starops-article-crumb">
  <a href="/doc/starops/starops.html">STAROps</a> <span class="sep">/</span> <span>场景能力</span>
</div>

# 跨云场景下的智能运维实践

<div class="sls-starops-article-meta">
  <span>分类 · 场景能力</span>
</div>

业务出海或采用多云部署后，一条核心请求往往同时经过阿里云和海外云的多个区域。资源分散只是表面现象，日常运维更难处理的是上下文被拆散：一次请求跨越多个平台，调用链、微服务日志、主机指标、数据库慢日志和云资源状态分别留在不同控制台。团队手头并不缺数据，每次排障依然要靠人来回切换界面、核对时间窗口和关联字段，才能拼出一段完整的业务事实。

这种断点落在不同角色身上，痛点各有侧重：

| 角色 | 最关心的问题 | 跨云环境里的常见断点 |
| --- | --- | --- |
| 业务负责人与值班 SRE | 用户是否受影响，异常卡在哪一段，先止血还是先扩容 | 各云控制台都有资源和告警，但缺少从用户请求到微服务、主机和数据库的完整业务链路 |
| 应用运维、主机运维与 DBA | 怎样用同一组事实界定问题归属 | 调用链在一处、应用日志在另一处、数据库慢日志和云指标在海外云，交接时容易丢掉时间窗和关联键 |
| 云平台与安全合规团队 | 谁能看什么数据、能执行什么操作、海外凭证是否泄露 | 多账号、私网与海外云身份体系不同，统一入口很容易演变成高权限集中或静态密钥满天飞 |
| 运维负责人 | 一次排障经验怎样变成团队能复用的日常能力 | 排查路径留在个人会话和零散脚本里，检查口径因人而异，不同时段的报告无法横向对比 |

除此之外，不少团队还面临两类更深的问题。一类团队已经尝试用通用大模型配合云 CLI 自己搭排障脚本，但每次都要重复解释架构和字段，执行权限也不好管控；另一类团队虽然上了不少监控，却始终说不清哪些链路缺探针、缺日志或缺指标，出了问题才发现盲区。

针对这些问题，STAROps 将数据触达、统一建模、受控执行和常态化巡检收进同一个数字员工边界内，让跨云运维不再停留在零散查数的层面：

- **数据触达灵活分阶段**：把核心可观测数据（跨云调用链、微服务日志、主力云产品指标）统一导入阿里云云监控 2.0 与日志服务 SLS，通过自动或关联建模形成实体与关系。面对全量接入周期较长、前期改造成本高或部分海外数据短期需留在原地的场景，可以通过 STAROps 环境代理（Satellite）直连海外云 CLI 原位查询，并手动指引 STAROps 建立关联，按业务节奏分阶段落地。
- **语义模型持续复用**：通过 UModel 把分散在不同云上的服务、容器、主机和数据库组织成统一的实体与关系，再配合精简的默认规则补充业务基线和工具位置。数字员工可以复用这些关系，减少每次排查前重新解释架构和字段的工作。
- **权限与执行边界清晰**：操作者权限、云端运行角色、海外云采集凭证和 Satellite 宿主机上的 EC2 只读 IAM Role 各自独立生效。安全兜底交给底层身份权限，而不是靠写死脚本去限制模型能力，既防得住越权和凭证泄露，又保留数字员工自主调查未知问题的空间。
- **排障经验平滑转为巡检**：在会话里验证通过的排查逻辑和判断口径，可以由人工确认后固化为定时巡检任务，把异常、正常、无数据和观测缺口区分清楚，形成团队持续可用的核对账本。

本文以一条横跨阿里云容器服务 ACK 与 AWS 两个区域的订单微服务链路为例，说明数据采集导入、Satellite 接入、建模方式、默认规则配置、权限治理以及从故障排查到定时巡检的落地方法。

## 跨云连接与数据流向

本实践中的订单请求从阿里云进入，经过海外云的微服务与托管数据库，整体是一条分支拓扑：

::: details 查看跨云订单请求分支拓扑

```text
用户请求 GET /orders?id=1001
  -> 阿里云 ACK: order-web (订单入口微服务)
     -> AWS us-east-1: order-service (订单核心微服务，访问数据库)
        -> AWS us-east-1: RDS MySQL ordersdb (私网 3306，关闭公网访问)
        -> AWS us-east-2: risk-api (风控微服务，不连数据库)
```

:::

需要明确一点：`order-service` 分别调用 `RDS MySQL` 和 `risk-api`，`risk-api` 本身不连接数据库。

![](./assets/images/01-cross-cloud-architecture-data-flow.png)

围绕这条跨云微服务链路，数据采集导入与原位查询需要同时考虑集中存储、关联分析和按需查询：核心数据汇入阿里云，暂未导入或留在海外云的数据交给 Satellite 按需查询。

### 应用调用链通过 ARMS / OpenTelemetry 汇入同一工作空间

跨云故障定位首先要能把一次请求经过的所有服务串起来。将阿里云和海外云的微服务调用链上报到同一个云监控 2.0 工作空间（底层与 ARMS 可观测链路 OpenTelemetry 版打通），借助服务间透传的 W3C `traceparent`，即可自动还原完整的跨云 Trace。

按服务所在环境分别接入：

1. **阿里云内微服务（`order-web`）**：在 ACK 集群内复用内网接入点上报调用链，免公网流量且延迟低。
2. **海外云微服务（`order-service`、`risk-api`）**：登录 ARMS 控制台进入 **接入中心**，选择 **OpenTelemetry** 接入卡片，指定目标工作空间所在地域，将连接方式切换为 **公网**，获取该地域的公网接入点（Endpoint）和鉴权 Token。海外云集群或服务侧可以通过应用探针直接上报，更推荐在集群边界部署统一的 OpenTelemetry Collector 网关集中加密转发，减少业务侧配置分散；如果海外环境无法直接出公网，也可通过专线、VPN 或 Nginx 正向代理转发至阿里云。

具体接入点格式、多语言探针参数和网络放行要求，可直接参考官方文档：[OpenTelemetry 的接入说明](https://help.aliyun.com/zh/arms/tracing-analysis/use-opentelemetry-sdks)、[接入点与鉴权 Token 获取方法](https://help.aliyun.com/zh/arms/connect-to-managed-service-for-opentelemetry-and-authenticate-clients) 及 [无公网环境通过 Nginx 正向代理接入 ARMS](https://help.aliyun.com/zh/arms/application-monitoring/use-cases/access-arms-through-nginx-forward-proxy)。

### 微服务应用日志通过 SLS 统一采集与建模

生产环境中的业务大多以多副本微服务方式运行。逐台登录主机翻本地日志，既难以覆盖全部副本，也不便于按 `trace_id` 做跨副本检索。将分散在多云上的应用日志统一采集到阿里云日志服务（SLS），可以在同一处检索日志并关联调用链。

落地方式如下：

1. 在目标地域创建对应的 SLS Project 和 Logstore，开启字段索引（重点覆盖 `trace_id`、`request_id`、`service`、`status`、`code` 等业务排查常用字段）。
2. 在 AWS 微服务节点或容器集群中部署 SLS 新一代采集器 **LoongCollector**，按跨云非阿里云主机指引配置阿里云主账号用户标识（User ID）和自定义标识机器组，通过公网或专线将 `order-service`、`risk-api` 等微服务的标准输出或结构化 JSON 日志实时采集至 SLS。
3. 在 STAROps 中接入对应的 SLS / 云监控 2.0 数据源，即可将日志集与 `apm.service` 实体建立关联，排障时直接按 `trace_id` 和时间窗统一检索全副本日志，无需触碰任何应用主机。

跨云主机的采集器安装、用户标识配置与机器组关联详见官方文档：[SLS 日志数据采集](https://help.aliyun.com/zh/sls/sls-log-collection/) 和 [机器组与采集配置关联指南](https://help.aliyun.com/zh/sls/machine-group-and-collection-configuration-association-guide)。

### 海外云核心指标经 YACE 托管采集进入云监控 2.0

针对 AWS 上的主力云资源指标，可以在云监控 2.0 接入中心直接选用 **AWS CloudWatch YACE Exporter** 的托管部署方式（配置参考 [AWS CloudWatch Exporter 接入云监控 2.0](https://help.aliyun.com/zh/cms/cloudmonitor-2-0/integrate-aws-cloudwatch-exporter-with-cloud-monitor-2-0)）。平台托管组件使用专用的 AWS 只读凭证（或跨账号 STS Role ARN）定期拉取 CloudWatch 指标并写入工作空间。

配置时勾选 **启用实体模型**，插件会为所选云产品自动注册 UModel 实体、指标集和监控大盘，覆盖 EC2、RDS、ELB、SQS、Lambda、EKS 等百余种 AWS 服务。随后在 STAROps 中为数字员工绑定该工作空间的云监控 2.0 Connector 并开启 **Agentic 建模**，数字员工即可按需查询 `apm.service`、`k8s.*`、`aws.ec2` 等实体和指标，原始数据继续留在云监控 2.0，不做重复复制。

### 暂未导入的数据经 Satellite 主动出站原位查询

并非所有海外云数据都需要第一时间全量搬迁。比如尚未纳入 YACE 采集清单的跨区域云资源、大体积的 RDS CloudWatch 慢查询日志原文、按需排查才用得上的云资源配置与事件，以及海外私网内的微服务健康探测接口，可以通过 **STAROps 环境代理（Satellite）** 直接原位查询（参考 [环境代理官方文档](https://help.aliyun.com/zh/starops/user-guide/environmental-agent/)）。

在海外云 VPC 内部署一台专门承担代理职责的运维跳板或管理节点（如本例中的 AWS EC2 节点），安装系统级 `satellited`：

- **主动出站、零入站暴露**：`satellited` 仅向阿里云 STAROps 网关发起 443 端口出站长连接（如 `cn-beijing.satellite.starops.aliyuncs.com:443` 或 `ap-southeast-1.satellite.starops.aliyuncs.com:443`），海外云安全组不需要开放任何入站端口。
- **聚焦云 CLI 与内网健康检查**：Satellite 节点只承载两类核心能力：调用 `aws` CLI 按需查询 AWS 侧未导入的数据（如 RDS 细粒度指标、CloudWatch 慢日志、EC2 状态与事件、网络与安全组配置等），以及在私网内检查微服务健康状态（如探测内部 `/health` 接口或依赖连通性）。
- **支持私网 MCP 扩展**：如果海外云内网已有现成的只读 HTTP MCP Server，也可以直接在环境代理的 **扩展** 页签配置直连，无需暴露主机命令行。

## 数据接入与建模方式

把数据通路打通只解决能不能查到的问题，数字员工能否准确理解系统结构、选对查询路径，取决于建模是否清晰。跨云环境下，集中导入自动建模和经 Satellite 原位查询并手动指引建模可以按阶段配合使用。

![](./assets/images/02-modeling-default-rules.png)

### 导入云监控 2.0 与 SLS 并自动建模（综合效果最佳）

把跨云调用链、微服务日志和主力云产品指标统一汇入阿里云云监控 2.0 与 SLS，便于长期复用实体、关系和查询语义，适合长期治理主力业务：

- **实体、日志与拓扑自动串联**：OTel 调用链自动生成 `apm.service`、`apm.instance` 和服务间调用拓扑；SLS 集中承载多副本微服务日志并与服务实体关联；YACE 开启实体模型后自动生成 `aws.ec2`、`aws.rds` 等基础设施实体与指标集。云监控 2.0 Connector 开启 Agentic 建模后，STAROps 会把这些观测对象与代码库、流水线等研发上下文自动关联起来。
- **减少重复试探**：实体目录、指标口径和日志位置全部沉淀在 UModel 里，数字员工可以直接发起标准化查询，不需要每轮反复试探，长周期趋势对比和跨团队复用也更顺畅。

当企业希望长期稳定运营核心跨云业务时，建议优先把调用链、微服务日志和关键云产品逐步导入云监控 2.0 与 SLS，让实体、关系和查询语义能够持续复用。

### 经 Satellite 连接 CLI 原位查询并手动指引建模

在全量接入建设完成之前，或者面对体积大、查询频次低、短期因合规要求留在海外云原位的数据（如特定区域的 RDS 慢日志或尚未纳管的云资源），可以直接经 Satellite 调用 `aws` CLI 原位查询。

由于这类数据没有导入云监控 2.0 自动入库，UModel 默认不会自动生成对应实体。需要在 `@` 实体候选和跨源关联中使用这些资源时，可以主动指引 STAROps 完成手动建模（操作参考 [通过对话进行数据建模](https://help.aliyun.com/zh/starops/user-guide/data-modeling-through-dialogue)）：

1. 在数字员工的 **数据建模** 页面单击 **智能建模**，说明外部资源所在云厂商与区域、资源标识、CloudWatch LogGroup 名称、使用的环境代理，以及与已有 `apm.service` 的上下游关系和关联字段，并要求先给出方案、人工确认后再写入。
2. 数字员工核验实际查询结果并生成变更方案后，在 **数据建模** 页面核对新增实体、复用对象和拓扑连线；发现偏差时直接提交 **批注** 调整。
3. 核对无误后单击 **确认建模** 并发送确认消息。少量业务基线、工具位置和投递延迟等团队约定写入默认规则即可，无需额外维护 Runbook。

### 常见数据的接入与建模选择

| 数据类型 | 推荐接入方式 | 建模方式 | 适用考虑 |
| --- | --- | --- | --- |
| 跨云微服务 Trace、接口指标、ACK 容器指标 | 通过 ARMS / OTel 导入云监控 2.0，经 Connector 查询 | 自动建模 | 汇入同一工作空间才能串联跨云调用链，查询最稳、效果最好 |
| 阿里云与海外云微服务应用日志 | 通过 LoongCollector 采集至 SLS，经 Connector 查询 | 自动建模或关联建模 | 适配多副本微服务架构，按 `trace_id` 聚合检索，避免登录主机 |
| 海外云主力云产品长周期指标（EC2、RDS、ELB 等） | 经 YACE 托管导入云监控 2.0，经 Connector 查询 | 自动建模 | 需要基线对比、告警联动和长期复用时优先导入 |
| 暂未导入的跨区资源状态、大体积 RDS 慢日志原文、私网健康检查 | 经 Satellite 调用 `aws` CLI 与健康探测原位查询 | 对话手动指引建模 | 降低前期接入成本与周期，原始数据留在来源云，同时保留灵活排查能力 |
| 两侧均未采集的指标（如缺少直接 `worker_threads` 指标） | 如实记为观测缺口 | 记入缺口清单 | 不靠推测填补事实，留作后续补齐采集的依据 |

本案例同时覆盖了这两类路径：ACK 指标、跨云三服务 Trace、微服务日志（经 SLS）以及 `us-east-1` 的 EC2 指标导入阿里云侧；`us-east-2` 暂未纳管的 EC2 状态、服务健康检查以及 `us-east-1` 的 RDS 细粒度指标与 CloudWatch 慢日志，则由 Satellite 通过 `aws` CLI 和私网健康检查原位获取。后续如果需要对 RDS 做长期趋势治理，可以在 YACE 策略中勾选 `AWS/RDS`，验收真实实体与指标后再并入中心自动建模。

## 用默认规则补充关键约定（可选）

已经接入并建模的实体、拓扑关系、日志和指标都沉淀在 UModel 中，数字员工可以按模型自主查询。如果只是补充几句团队约定（例如业务路径以哪套数据为主、CLI 工具装在哪里、关键异常该联动看什么），无需为此新建复杂的 Skill 文件，直接写进数字员工的 **默认规则**（路径：**设置 > 通用设置 > 默认规则**，参考 [默认规则配置文档](https://help.aliyun.com/zh/starops/user-guide/configure-default-rules)）即可，配置更轻量。

默认规则应保持精简。细节过多会与 UModel 的实时状态重复，也可能误导模型、限制排查思路。通常三句话就够了：

::: details 查看默认规则示例

```markdown
1. 业务调用路径以 ARMS APM 观测结果为主（排除同工作空间里的其他测试服务），微服务日志集中在 SLS。
2. `aws` CLI 安装在 Satellite 环境代理上，用于按需查询未导入阿里云的 AWS 资源指标、RDS 慢查询日志（CloudWatch 投递有几分钟延迟）和私网服务健康状态。
3. 订单接口正常耗时在 300 ms 以内，遇到 `RISK_APP_FAILURE` 或数据库连接异常时，重点联动排查风控服务日志、RDS 慢查询和可用内存水位。
```

:::

保存后对后续新建会话立即生效，业务变化时直接修改这几句话即可。需要明确的是，默认规则只用来帮模型少走弯路，不替代权限控制，越权和误变更仍由下面的分层权限体系约束。

## 权限配置与安全边界

跨云接入之后，安全团队最关心三件事：谁有权调用这个数字员工、海外云密钥会不会泄露或进入模型上下文、数字员工通过 Satellite 在海外云上能做什么、不能做什么。

![](./assets/images/03-permission-security-boundary.png)

- **操作者访问入口**：在阿里云 RAM 中按资源级 ARN 将使用和查看权限收敛到指定数字员工（`digitalemployee/<id>`），并将 `ram:PassRole` 精确限定到该员工绑定的单个角色 ARN，不使用通配符。操作者本人在控制台能看到监控，不代表数字员工自动有权读取；更换员工绑定的角色时，必须同步更新使用者的 `ram:PassRole`。
- **云端运行身份与 CLI 策略**：为跨云数字员工绑定专属自定义只读 RAM 角色，仅授予目标云监控 2.0 工作空间与相关 SLS Project 的只读权限（切换自定义角色后不会自动继承默认服务关联角色权限）。配合阿里云 CLI 的 `tool_policy_json`，按拒绝规则优先、自动放行其次、未命中项进入人工确认的顺序生效。需要注意，`tool_policy_json` 只作用于阿里云 CLI，不影响 Satellite 或 MCP 工具；人工确认只控制执行前是否审批，不会绕过底层 IAM 权限。
- **连接器与托管采集凭证**：云监控 2.0 / SLS Connector 绑定独立只读身份；YACE 托管采集使用专用 AWS 只读 IAM 或跨账号 STS Role，仅授予 `cloudwatch:GetMetricData`、`cloudwatch:GetMetricStatistics`、`cloudwatch:ListMetrics`、`tag:GetResources` 和 `iam:ListAccountAliases` 等最小只读权限。凭证由服务端托管，不会暴露在会话上下文或报告中。
- **Satellite 宿主机权限与 EC2 实例角色**：
  - **禁止配置静态凭证**：切勿在 Satellite 宿主机上存放长期有效的 AWS AccessKey/SecretKey（不要写 `~/.aws/credentials` 或把密钥塞进环境变量），消除密钥泄露和手工轮转风险。
  - **绑定最小只读 EC2 IAM Instance Role**：直接为运行 Satellite 的 EC2 节点绑定专属 IAM Role，由 AWS 实例元数据服务（建议强制开启 IMDSv2）自动签发短期临时凭证供 `aws` CLI 使用。Role 策略按最小只读原则收敛，例如只授予目标区域或资源下的 `ec2:Describe*`、`rds:Describe*`、`cloudwatch:GetMetricData`、`cloudwatch:GetMetricStatistics`、`cloudwatch:ListMetrics`、`logs:FilterLogEvents`、`logs:GetLogEvents` 等只读动作，严禁包含修改、重启、删除等写权限，也不要开放 RDS 数据库 3306 访问权限。
  - **用底层身份兜底，保留模型自主性**：`satellited` 以系统级低权用户运行，仅做 443 主动出站；EC2 只读 IAM Role 在云 API 层限制权限。数字员工无需依赖写死子命令的壳脚本，可以根据实际异常自主组合只读 `aws` CLI。
    只读身份验证通过后，创建环境代理并开启 `bash` 能力时可以关闭人工确认，避免日常排查和每 6 小时巡检被反复打断。关闭确认不会扩大权限，越权变更仍由 AWS IAM 拒绝。

出海业务还需要明确数据留源与分析结果的存储位置。通过 Satellite 原位查询时，未导入的全量原始日志留在海外云，但提取后的诊断证据、会话上下文和巡检报告会存储在所选的 STAROps 服务地域（如华北 2 北京或新加坡）。对海外数据驻留要求严格的业务，建议将云监控 2.0 工作空间、SLS Project 和 STAROps 数字员工优先部署在新加坡（`ap-southeast-1`）等就近海外地域，减少不必要的跨境流动。

## 跨云拓扑梳理、问题排查与长期巡检

完成数据接入、建模和权限收敛后，就可以在数字员工会话中自然开展日常工作：先让它梳理出跨云拓扑核对模型准确度，再结合真实异常现象做联合排障，最后把这套检查口径固化为每 6 小时一次的业务稳定性巡检任务。

### 先核对跨云应用与基础设施拓扑

刚接入多云数据源时，最直观的验证方式是让数字员工直接把当前掌握的跨云应用与底层设施关系画出来：

::: details 查看梳理跨云拓扑的提问

```text
请根据我们连接的数据、环境代理以及相关的信息，帮我绘制应用拓扑以及应用和基础设施依赖的拓扑，可以使用 html 的方式，apple design 风格。
```

:::

数字员工会综合云监控 2.0 里的 UModel 实体与拓扑、SLS 日志关系以及 Satellite 只读查询到的 AWS 节点和 RDS 信息，产出可交互的 HTML 拓扑视图。运维团队可以直观核对 `order-web`、`order-service`、`RDS MySQL` 和 `risk-api` 之间的分支依赖是否准确；如果发现少连了某个数据库或节点，直接在当前会话里补充说明并重新生成即可。

![](./assets/screenshots/03-full-stack-topology.png)

### 跨云故障联合排查

完成数据接入并核对订单链范围后，值班人员可以直接从业务现象开始排查，不必先手工整理 Trace ID 或逐平台拼接结果：

::: details 查看跨云故障排查的提问

```text
最近 1 小时订单接口响应变慢且偶发 500 报错，帮我排查具体原因并给出定位结论。
```

:::

本例在核对订单链范围后，数字员工沿 UModel 实体与 Satellite 通道分路取证并交叉印证：

- **云监控 2.0 与 SLS Connector 侧**：在最近 1 小时的 600 次请求中识别出 6 次慢请求和 6 次 500。慢请求的端到端耗时约 2.24–2.26 秒，主要是 `order-service` 对 RDS 执行 `SELECT SLEEP(2)` 的 2001 ms 数据库 Span，HTTP 状态仍为 200；500 请求约 223–246 ms，由 `risk-api` 的 `RISK_APP_FAILURE` 向上游传播，并不是超时。SLS 按日志内 `ts` 过滤得到 606 条成功记录和 6 条失败记录，6 条失败的 `trace_id` 与错误 Trace 一一对应。首次采集存在历史回填时，应按业务时间字段过滤，不能直接用入库时间统计当轮异常。
- **Satellite 环境代理侧**：通过宿主机绑定的只读 IAM Role 调用通用 `aws` CLI，核对节点状态与私网 `/health`，并将 CloudWatch 中 6 条 `SELECT SLEEP(2)` 慢日志与 6 个数据库 Span 按时间和来源对齐。RDS CPU 最大 7.36%、连接数为 1、`FreeableMemory` 为 142–154 MB，读写延迟、IOPS、磁盘队列与 CPU 积分均未显示资源饱和。

这一轮跨云互证给出了两个相互独立的结论：慢请求来自应用主动执行的休眠 SQL，500 来自风控业务错误；两者都约为 1%。慢 SQL 确实存在，但 RDS 没有资源瓶颈，因此不能把慢查询直接归因为数据库升配需求，也不能把 500 当作接口超时。

![](./assets/screenshots/01-one-hour-triage.png)

排查过程中自然形成了从应用层、主机与运行资源层到依赖数据库层的核对逻辑：

| 检查层 | 覆盖对象 | 数据来源与关联方式 | 判定与缺口口径 |
| --- | --- | --- | --- |
| 应用层 | `order-web`、`order-service`、`risk-api` | 云监控 2.0 Connector 查 APM 指标与 Trace；SLS 查微服务结构化日志，按 `trace_id` 和 `request_id` 对齐 | 结合总请求基线判断错误率与慢请求占比；日志缺失削弱根因解释力，但不覆盖已出现的 5xx Trace |
| 主机与运行资源层 | ACK Pod 与节点、AWS 节点 | 云监控 2.0 Connector 查 ACK 与已导入的 EC2 指标；Satellite 经 `aws` CLI 查未导入区域节点状态并探测私网 `/health` | 非 Running、频繁重启、实例状态检查失败或 CPU 持续超阈判异常；缺直接 `worker_threads` 指标时将日志退出记录标为代理证据 |
| 依赖数据库层 | AWS RDS MySQL `ordersdb` | Satellite 经 `aws` CLI 查 CloudWatch 核心指标与慢日志组，与 APM 数据库 Span 按 UTC 时间窗、来源 IP 和 SQL 文本对齐 | 将慢 SQL 与数据库资源瓶颈分开判断；短窗无慢日志但存在慢 Span 时扩大复核窗再判读 |

报告还要区分有证据支持的异常、窗口和阈值内的正常、查询成功但确认无数据，以及采集、权限或通道不足造成的未覆盖。查询成功但列表为空，只能说明本次范围没有返回记录，不能与正常合并。后台任务退出码为 0 也只代表已结束任务正常完成，不能据此证明线程池没有排队或饱和。

![](./assets/images/04-evidence-continuous-judgment.png)

### 配置每 6 小时业务稳定性巡检任务

单次排查口径验证准确后，在同一会话里直接让数字员工将其固化为周期性业务稳定性巡检任务：

::: details 查看配置长期巡检任务的提问

```text
帮我配置一个 6 小时执行一次的业务稳定性巡检任务，从应用到基础设施全部覆盖。
```

:::

数字员工会先生成配置摘要供审阅。核对调度周期（每 6 小时）、时区（`+0800`）、覆盖对象和只读约束无误后，再确认创建、启用并触发首次试运行。`order-web` 应按 Deployment 动态关联当轮 Pod，SLS 按日志内业务时间过滤，不固定历史 Pod、历史指标或异常数量。

### 核对首次试运行报告

任务跑通只代表调度正常，首次试运行还需要对照原始口径验收报告质量。本例首次试运行使用完整的 6 小时业务窗口，慢日志查询额外保留投递缓冲，实际输出摘要如下：

| 检查层 | 试运行结论 | 关键证据与判读 |
| --- | --- | --- |
| 应用层 | 异常 | 三个服务各 3600 次请求，36 次 HTTP 500，错误率 1.00%；SLS 中 36 条 `RISK_APP_FAILURE` 与错误 Trace 完全对齐。另有 36 个 `SELECT SLEEP(2)` 数据库 Span 约 2 秒，对应端到端慢请求约 2.25 秒 |
| 主机与运行资源层 | 窗口内正常 | 动态解析到的 `order-web` Pod 全程 Running、0 重启，节点 Ready；两台 AWS 节点状态检查正常，私网 `/health` 返回 200；36 条后台任务结束日志均为成功 |
| 依赖数据库层 | 慢 SQL 异常，无资源瓶颈 | 36 条约 2 秒慢日志与 36 个数据库 Span 逐条对齐；RDS CPU 峰值 7.95%，连接数恒为 1，`FreeableMemory` 为 116–146 MiB，未显示资源饱和 |

报告还识别出另外 37 个耗时 356.6–496 ms 的 HTTP 200 请求，超过 300 ms 基线，但现有证据不足以完全归因。这类结果应保持待定位，不能并入慢 SQL 或风控错误。首次试运行同时验证了 SLS 业务时间过滤、慢日志投递延迟提示，以及异常、正常、确认无数据和未覆盖四类结果的区分。

![](./assets/screenshots/02-six-hour-first-report.png)

之后每 6 小时产出的巡检报告都沿用同一套对象清单、查询路径和判定标准，不同时间段的异常趋势可以直接横向比较，观测缺口清单也成为团队后续补齐监控和日志采集的直接依据。

当只读巡检稳定运行后，可以按需向后延伸闭环：需要持续跟踪反复出现的慢 SQL 或连接池抖动时，为数字员工开启问题发现（Finding）并补充对应写权限，把异常转为可跟进、可复验的问题单；需要深挖代码或发布变更引入的原因时，接入代码库和流水线连接器发起深度诊断；涉及生产参数调整或实例操作的修复动作则单独走审批与人工确认流程，定时巡检本身始终保持只读。

## 应用在其他云与自建机房场景

这套跨云智能运维方法并不绑定 AWS。应用到 Azure、GCP 或企业自建私网机房时，只需替换对应的指标导出组件、云 CLI 工具和宿主机最小只读身份，整体架构依然不变：高价值调用链、微服务日志和核心指标优先汇入阿里云云监控 2.0 与 SLS 走自动建模，暂未导入或合规留源的数据经 Satellite 原位查询并手动指引建模，再按需用几句默认规则补充业务约定。

| 目标环境 | 调用链与微服务日志汇入 | 核心指标导入与自动建模（效果最佳） | 原位查询与手动指引建模 | 云侧或本地最小只读身份 |
| --- | --- | --- | --- | --- |
| AWS | ARMS / OTel 公网上报；SLS LoongCollector 采集微服务日志 | 云监控 2.0 托管 AWS CloudWatch YACE Exporter（开启实体模型） | Satellite 调 `aws` CLI 查未导入指标、慢日志与资源状态，探测私网健康 | YACE 专用只读 IAM 或 STS Role；Satellite 宿主机绑定最小只读 EC2 IAM Role（无静态密钥） |
| Azure | ARMS / OTel 公网上报；SLS LoongCollector 采集微服务日志 | 将 Azure Monitor 核心指标接入云监控 2.0 或 Prometheus 并建模 | Satellite 调 `az` CLI 查 Log Analytics 与资源状态，探测私网健康 | 宿主机绑定 Azure Managed Identity，仅授 `Reader` 与 `Monitoring Reader` |
| GCP | ARMS / OTel 公网上报；SLS LoongCollector 采集微服务日志 | 通过 Cloud Monitoring Exporter 汇入 Prometheus 与云监控 2.0 建模 | Satellite 调 `gcloud` CLI 查 Cloud Logging 与资源状态，探测私网健康 | 宿主机绑定 GCP Service Account，仅授 `monitoring.viewer` 与 `logging.viewer` |
| 自建 IDC / 私网 K8s | 集群 OTel Collector 上报；SLS LoongCollector 采集日志 | 通过 ACK One 注册或 Prometheus Remote Write 接入云监控 2.0 | Satellite 443 主动出站（支持 HTTP/SOCKS5 代理）调 `kubectl` / 只读工具或直连私网 HTTP MCP | 低权 OS 用户 `satellited`；只读 Kubeconfig 或私网只读令牌留存本地 |

每次在新的云环境或机房落地时，按连通核验、数据接入与建模确认、默认规则补充、首次排查与定时巡检试运行的顺序逐项验收，确认跨源对齐准确且权限边界收敛后，即可交付团队日常值守使用。

## 总结

跨云运维真正需要统一的，是业务事实的组织方式。一次请求经过哪些服务，证据来自哪里，结论受哪些条件限制，只有放在同一条业务链上，数据接入、实体关系和权限边界才有明确的意义。集中接入与 Satellite 的选择，最终都应服务于这件事。

一次排障中验证过的对象、查询路径和判断口径，进入周期任务后就成为团队可以持续复用的工作方法。报告不仅记录异常，也保留正常范围、观测缺口和待定位项，让后续检查能够比较变化、修正判断。换到其他云时，接入组件和身份可以替换，这套组织事实和检验结论的方法仍然可以沿用。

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
