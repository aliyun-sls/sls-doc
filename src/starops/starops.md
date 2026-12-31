---
pageClass: sls-starops-home
---

<script setup>
import StaropsPracticeFilter from '@theme/src/components/StaropsPracticeFilter.vue'
</script>

<section class="sls-starops-hero">
  <div class="sls-starops-hero__content">
    <div class="sls-starops-hero__breadcrumb">
      <a href="/doc/index.html">阿里云可观测</a>
      <span>/</span>
      <span>STAROps</span>
    </div>
    <p class="sls-starops-hero__eyebrow">STAROps Best Practices</p>
    <h1>Agentic Ops<br /><em>最佳实践</em></h1>
    <p class="sls-starops-hero__lede">STAROps 在常见 Agentic Ops 场景下的使用案例。涵盖开始上手、基准评测、集成扩展、进阶必备、场景能力、DevOps 闭环和持续优化。</p>
    <div class="sls-starops-hero__actions">
      <a class="sls-starops-btn sls-starops-btn--primary" href="https://starops.console.aliyun.com" target="_blank">进入 STAROps 控制台</a>
      <a class="sls-starops-btn sls-starops-btn--ghost" href="/doc/playground/staropsdemo.html" target="_blank">体验 Playground</a>
    </div>
  </div>
</section>

<section class="sls-starops-scene-nav" aria-label="按分组筛选实践">
  <button class="sls-starops-scene-card" type="button" data-group="start" aria-pressed="false">
    <span class="sls-starops-scene-card__title">开始上手</span>
    <span class="sls-starops-scene-card__desc">先对接数据、跑完一次诊断拿到结论，再回头确认怎么提问和控制上下文。</span>
    <span class="sls-starops-scene-card__cta">查看实践</span>
  </button>
  <button class="sls-starops-scene-card" type="button" data-group="benchmark" aria-pressed="false">
    <span class="sls-starops-scene-card__title">基准评测</span>
    <span class="sls-starops-scene-card__desc">用同一 RCA Benchmark 对比 ReAct、OpenClaw 与 STAROps，覆盖评测基准、评测结果和 40 个诊断案例。</span>
    <span class="sls-starops-scene-card__cta">查看评测</span>
  </button>
  <button class="sls-starops-scene-card" type="button" data-group="integration" aria-pressed="false">
    <span class="sls-starops-scene-card__title">集成扩展</span>
    <span class="sls-starops-scene-card__desc">先建组织与权限边界，再把自建系统、内网服务、本地代码和 AppStack 发布记录接进来，逐步接出去到 IM、报告交付、跨账号、Agent 工作台、MCP 接入与 Qoder Desktop 诊断。</span>
    <span class="sls-starops-scene-card__cta">查看实践</span>
  </button>
  <button class="sls-starops-scene-card" type="button" data-group="keypoint" aria-pressed="false">
    <span class="sls-starops-scene-card__title">进阶必备</span>
    <span class="sls-starops-scene-card__desc">同一套巡检和追因的做法，从托管数据库搬到受限访问的内网 MySQL，再用 ES 补上集群健康不等于业务健康，数据库和搜索这两类先查准。</span>
    <span class="sls-starops-scene-card__cta">查看实践</span>
  </button>
  <button class="sls-starops-scene-card" type="button" data-group="scenario" aria-pressed="false">
    <span class="sls-starops-scene-card__title">场景能力</span>
    <span class="sls-starops-scene-card__desc">从告警和容量风险立起基线，再换到日志、拨测、成本和证书，每条轴先定位到具体对象，再变成持续守护的机制，最后把多份报告合成一份清单，每类场景留下可复用的走法。</span>
    <span class="sls-starops-scene-card__cta">查看实践</span>
  </button>
  <button class="sls-starops-scene-card" type="button" data-group="devops" aria-pressed="false">
    <span class="sls-starops-scene-card__title">DevOps 闭环</span>
    <span class="sls-starops-scene-card__desc">将代码仓库与流水线接入 UModel，补全告警到代码变更的跨域追因链路，诊断、修复和回归留在同一个任务里。</span>
    <span class="sls-starops-scene-card__cta">查看实践</span>
  </button>
  <button class="sls-starops-scene-card" type="button" data-group="loop" aria-pressed="false">
    <span class="sls-starops-scene-card__title">持续优化</span>
    <span class="sls-starops-scene-card__desc">技能中心有官网推荐和技能广场两类现成技能，优先选用；覆盖不到的场景按 7 要素自己写 Skill，数值计算再收进确定性脚本。</span>
    <span class="sls-starops-scene-card__cta">查看实践</span>
  </button>
</section>

<ClientOnly>
  <StaropsPracticeFilter />
</ClientOnly>

<section class="sls-starops-section" id="start">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">开始上手</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/practices/01-start/from-connection-to-diagnosis/article.html">
      <h3 class="sls-starops-card__title">从连接数据到完成一次诊断</h3>
      <p class="sls-starops-card__desc">先接上云监控 2.0 的数据，等自动建模完成，选一个对象发起诊断，再顺着发现继续追问。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/01-start/effective-prompts/article.html">
      <h3 class="sls-starops-card__title">与 STAROps 有效对话</h3>
      <p class="sls-starops-card__desc">把实体、时间窗、业务意图和期望输出说清楚，数字员工才能收敛到你要的结论；六条原则靠 UModel、会话、技能三层支撑。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
  </div>
</section>

<section class="sls-starops-section" id="benchmark">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">基准评测</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/benchmark/rca/rca_benchmark_dataset.html" target="_self">
      <h3 class="sls-starops-card__title">评测基准</h3>
      <p class="sls-starops-card__desc">RCA Benchmark 的数据集设计、UModel 观测语义、评分协议和复现实验说明。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/benchmark/rca/rca_benchmark_results.html" target="_self">
      <h3 class="sls-starops-card__title">评测结果</h3>
      <p class="sls-starops-card__desc">多框架、多模型横向对照，展示 STAROps RCA 在同一评测集上的诊断表现。</p>
      <span class="sls-starops-card__cta">查看结果</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/benchmark/rca/cases_compare.html" target="_self">
      <h3 class="sls-starops-card__title">评测案例</h3>
      <p class="sls-starops-card__desc">40 个故障案例按 6 类展开，逐例对照 ReAct、OpenClaw 与 STAROps 的排查路径。</p>
      <span class="sls-starops-card__cta">查看案例</span>
    </a>
  </div>
</section>

<section class="sls-starops-section" id="integration">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">集成扩展</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/permission-four-layer-defense/article.html">
      <h3 class="sls-starops-card__title">数字员工组织与权限配置</h3>
      <p class="sls-starops-card__desc">不预设员工数量，从安全隔离、排障链路、专业能力及维护成本决定拓扑，并用四层权限把边界落实到每次调用。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/devops-system-integration/article.html">
      <h3 class="sls-starops-card__title">把自建 DevOps 系统接进 STAROps</h3>
      <p class="sls-starops-card__desc">自建 GitLab、Jenkins、Argo CD 里谁改的代码、发到哪个版本，不用切系统就能问。环境代理执行客户机上已登录的 CLI，输出进证据链，仓库与流水线自动建模进 UModel。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/intranet-deep-investigation/article.html">
      <h3 class="sls-starops-card__title">使用环境代理排查内网应用及其依赖</h3>
      <p class="sls-starops-card__desc">一台机器上跑着好几个服务，先分清哪个入口属于它。通过环境代理从应用机检查入口响应、端口与进程，再沿实际连接方式追查 PostgreSQL、Redis 等内部依赖。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/local-code-root-cause/article.html">
      <h3 class="sls-starops-card__title">把应用异常追到本地代码与配置</h3>
      <p class="sls-starops-card__desc">把运行日志与本地代码工作副本接进同一次调查，从连接报错追到代码里配置的来源，再回到运行实例核对。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/appstack-release-records/article.html">
      <h3 class="sls-starops-card__title">用 STAROps 追溯云效 AppStack 发布</h3>
      <p class="sls-starops-card__desc">使用云效 AppStack 交付应用时，用只读云效 MCP 与建模补齐应用交付上下文，把代码提交、部署版本与线上镜像对上，并固化为固定周期巡检。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/im-integration/article.html">
      <h3 class="sls-starops-card__title">把数字员工接进 IM 协作工具</h3>
      <p class="sls-starops-card__desc">扫码创建或绑定已有应用、手动配置填自建凭据两条接入路径，接入后的配对准入、群上下文作用域与操作确认，把协作通道真正管住。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/wecom-report-delivery/article.html">
      <h3 class="sls-starops-card__title">将巡检报告交付至企微文档</h3>
      <p class="sls-starops-card__desc">让长期巡检从生成报告走到交付结果：文档、群卡片与归档接上同一轮结论，搬运交给任务，判断留给人。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/cross-account-access/article.html">
      <h3 class="sls-starops-card__title">跨账号统一建模与问题排查</h3>
      <p class="sls-starops-card__desc">通过跨账号角色把多个业务账号接进同一名数字员工，自动建模成统一 UModel，围绕业务问题直接提问与联合排查。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/workbuddy-user-installation/article.html">
      <h3 class="sls-starops-card__title">用 STAROps Skill 把诊断能力带进 WorkBuddy 工作台</h3>
      <p class="sls-starops-card__desc">把 STAROps 诊断带进用户已有的 Agent 工作台：官方 Skill 负责调用契约，WorkBuddy 负责自然语言安装与本地执行，真实任务负责验收。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/starops-mcp-integration/article.html">
      <h3 class="sls-starops-card__title">用 STAROps MCP 将工具面接入 Harness 工作流</h3>
      <p class="sls-starops-card__desc">STAROps MCP 将数字员工、Thread、Mission、Artifact 等对象及其操作开放给 Harness，把工具调用转化为由标识串联、权限约束、状态可确认的工作流。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/qoder-desktop-integration/article.html">
      <h3 class="sls-starops-card__title">STAROps 在 Qoder Desktop 中的插件化交付</h3>
      <p class="sls-starops-card__desc">Qoder Desktop 插件承担运行、调用与 Thread 绑定，用户在 IDE 内发起诊断、同会话追问并打开控制台报告，身份与范围仍由自己决定。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/02-integration/starops-console-integration/article.html">
      <h3 class="sls-starops-card__title">STAROps 控制台接入与功能抉择</h3>
      <p class="sls-starops-card__desc">自有产品引入 STAROPS 控制台时，应按用户任务选择调查结果、协作任务或持续工作台，并明确引入范围、产品取舍与宿主责任。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
  </div>
</section>

<section class="sls-starops-section" id="keypoint">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">进阶必备</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/practices/03-keypoint/rds-inspection-via-script/article.html">
      <h3 class="sls-starops-card__title">RDS 巡检与异常追因</h3>
      <p class="sls-starops-card__desc">把确认过的检查口径写进 Skill 脚本，数字员工据结果组织报告；出现异常时沿日志、指标和变更继续取证，再由长期任务周期执行。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/03-keypoint/mysql-readonly-diagnosis/article.html">
      <h3 class="sls-starops-card__title">MySQL 只读性能诊断</h3>
      <p class="sls-starops-card__desc">用环境代理把已有的 MySQL 只读脚本接进数字员工，在会话里确认目标、执行检查，再沿 SQL 和活跃会话往下追。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/03-keypoint/es-inspection-diagnosis/article.html">
      <h3 class="sls-starops-card__title">ES 节点级巡检与异常追因</h3>
      <p class="sls-starops-card__desc">集群状态健康、平均值正常，压力也可能只集中在单个节点；先锁定异常时段，逐节点看 CPU、查询负载和分片，处置后等负载相近的高峰再复查。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
  </div>
</section>

<section class="sls-starops-section" id="scenario">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">场景能力</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/alert-rca-flow/article.html">
      <h3 class="sls-starops-card__title">从一条失败率告警到多分支诊断</h3>
      <p class="sls-starops-card__desc">把一条失败率告警拆成可调查的业务问题，用 Skill 分支并行取证；已知分支覆盖不到的失败，交给深度调查继续。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/capacity-risk-prediction/article.html">
      <h3 class="sls-starops-card__title">自定义容量风险巡检设计最佳实践</h3>
      <p class="sls-starops-card__desc">容量不能只看当前水位：先检查历史序列，预测触阈时间，再结合业务影响决定哪些资源提前准备。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/business-reliability-flow/article.html">
      <h3 class="sls-starops-card__title">从一次深度评估到持续守住业务基线</h3>
      <p class="sls-starops-card__desc">一次性深度分析建立业务口径与基线，长期任务按周期对照守住基线，偏离变成有人跟进的问题发现。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/log-insight-pattern/article.html">
      <h3 class="sls-starops-card__title">STAROps 日志智能巡检实践</h3>
      <p class="sls-starops-card__desc">对核心日志做周期巡检，主动捕捉尚未告警的日志模式变化，并把确认的问题沉淀为持续跟踪的发现项。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/synthetics-agent-analysis/article.html">
      <h3 class="sls-starops-card__title">云拨测 STAROps 创建与智能分析</h3>
      <p class="sls-starops-card__desc">把一句监控需求整理成拨测配置，确认后创建任务；运行后沿样本、协议阶段和网络路径做智能分析，给出带边界的诊断结论。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/synthetics-closed-loop/article.html">
      <h3 class="sls-starops-card__title">用 STAROps 串起云拨测闭环</h3>
      <p class="sls-starops-card__desc">从业务目标创建云拨测任务，确认样本生效，沿协议阶段与 APM 调用链做跨域联合分析，再用原任务复核处理效果。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/billing-cost-analysis/article.html">
      <h3 class="sls-starops-card__title">账单与成本分析最佳实践</h3>
      <p class="sls-starops-card__desc">用自然语言查询云费用、定位费用变化与实例级根因，结合资源水位形成可复核的成本优化建议。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/finops-cost-governance/article.html">
      <h3 class="sls-starops-card__title">STAROps 助力云成本治理落地</h3>
      <p class="sls-starops-card__desc">从费用异常下钻到计费项和资源，结合 CPU、内存等水位判断优化空间，再用长期任务周期巡检把成本治理变成持续机制。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/certificate-issue-closed-loop/article.html">
      <h3 class="sls-starops-card__title">使用 STAROps 推进业务证书问题闭环</h3>
      <p class="sls-starops-card__desc">证书按照既有流程换，复杂交给 STAROps：先查清业务实际在用哪张证书，把结果变成有责任人和关闭条件的问题，换好后回到原入口取证确认。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/cross-product-inspection-summary/article.html">
      <h3 class="sls-starops-card__title">多云产品融合巡检最佳实践</h3>
      <p class="sls-starops-card__desc">把多个产品的巡检结果汇总成一份报告：先校验来源与覆盖，再按资源关系把同一异常合并成一件待处理事项。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/04-scenario/cross-cloud-inspection/article.html">
      <h3 class="sls-starops-card__title">跨云场景下的智能运维实践</h3>
      <p class="sls-starops-card__desc">多云场景的可观测数据分散在不同云和账号：集中接入并自动建模，Satellite 原位查询与手动建模分阶段落地，再用自然语言完成排障和周期巡检。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
  </div>
</section>

<section class="sls-starops-section" id="devops">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">DevOps 闭环</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/practices/05-devops/devops-code-to-runtime/article.html">
      <h3 class="sls-starops-card__title">从运行异常追到代码变更</h3>
      <p class="sls-starops-card__desc">把代码库与流水线接进 UModel，让数字员工从告警沿关系追到具体部署与提交。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/05-devops/coding-agent-devops-loop/article.html">
      <h3 class="sls-starops-card__title">一个 Agent 入口完成 DevOps 闭环</h3>
      <p class="sls-starops-card__desc">把发布版本、运行证据、诊断结论和回归条件留在同一个 Coding Agent 任务里；提交、PR、发布和回滚仍由原系统人工确认。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
  </div>
</section>

<section class="sls-starops-section" id="loop">
  <div class="sls-starops-section__head">
    <div class="sls-starops-section__title-wrap">
      <h2 class="sls-starops-section__title">持续优化</h2>
    </div>
  </div>
  <div class="sls-starops-grid sls-starops-grid--three">
    <a class="sls-starops-card" href="/doc/starops/practices/06-loop/skill-center-selection/article.html">
      <h3 class="sls-starops-card__title">技能中心选型与场景包启用</h3>
      <p class="sls-starops-card__desc">三个来源、三种启用方式：官网推荐直接添加、技能广场安装后挂载、自定义技能用使用范围；验收看员工侧已安装与一次真实任务。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/06-loop/skill-authoring/article.html">
      <h3 class="sls-starops-card__title">编写 STAROps 运维 Skill</h3>
      <p class="sls-starops-card__desc">Skill 设计的 7 要素：触发、流程、脚本、输出、风控、失败、推理边界，附模板和自检清单。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
    <a class="sls-starops-card" href="/doc/starops/practices/06-loop/skill-script-deterministic/article.html">
      <h3 class="sls-starops-card__title">编写 Skill 确定性脚本</h3>
      <p class="sls-starops-card__desc">数值计算交给脚本不交给 LLM——单位换算、聚合、阈值判断必须纯函数化，附 4 个示例脚本。</p>
      <span class="sls-starops-card__cta">查看文档</span>
    </a>
  </div>
</section>