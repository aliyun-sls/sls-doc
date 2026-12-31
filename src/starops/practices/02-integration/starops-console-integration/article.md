---
pageClass: sls-starops-article
status: published
journey: 集成扩展
id: starops-console-integration
title: STAROps 控制台接入与功能抉择
---

<div class="sls-starops-article-crumb">
  <a href="/doc/starops/starops.html">STAROps</a> <span class="sep">/</span> <span>集成扩展</span>
</div>

# STAROps 控制台接入与功能抉择

<div class="sls-starops-article-meta">
  <span>分类 · 集成扩展</span>
</div>

自有产品引入 STAROps 控制台之前，先要回答一个产品问题：希望用户在自己的产品里完成什么？有人只需核对一次调查结论，有人要继续推进当前问题，有人会长期使用数字员工处理运维工作。这些需求分别对应调查结果、协作任务和持续工作台三种承接深度。

如果只需要指标、日志或一次结构化结果，OpenAPI 或 MCP 更直接；Agent 在既有工作流中调用 STAROps，可以使用 MCP 或 Skill；IDE 中的诊断入口可以交给 Qoder Desktop。当产品希望复用 STAROps 已经形成的调查、追问和证据核对方式时，才需要考虑控制台接入。

如果只是想少写一个页面，就没有必要引入整套控制台。确定承接深度后，还要想清楚：为什么引入，引入什么，不引入什么，以及需要承担什么成本。Ticket 和 iframe 都是后续实现手段。

## 承接深度

判断承接深度可以看三个条件：调查是否已经完成，用户是否参与推进，上下文是否需要跨任务延续。

| 产品要交付的能力 | 用户要完成的任务 | 适合复用的 STAROps 能力 | 自有产品的主要责任 |
|---|---|---|---|
| **调查结果** | 查看、核对一次已有调查 | 已有 Thread、证据和报告 | 提供结果入口，管理接收者 |
| **协作任务** | 从告警、工单或服务对象发起、补充或继续一次调查 | 数字员工、Chat、Thread、证据，以及对象与问题上下文 | 映射业务对象，设计提问与任务返回路径 |
| **持续工作台** | 长期使用 STAROps 处理多类运维任务 | 数字员工、Workspace、Chat、Thread 及完整工作台交互 | 提供持续入口，管理用户、权限边界和失效恢复 |

结果层关注已经查到的内容，协作任务层关注怎样继续调查，持续工作台层关注后续同类工作在哪里完成。官方的页面分享或动态嵌入只是实现方式，不与这三层一一对应。

![](./assets/images/01-console-integration-depth.png)

## 调查结果

调查已经完成时，用户更关心当时查了什么、证据在哪里，而不是再发起一次调查。直接复用 STAROps 的结果页，也能省掉重做报告和调查详情页的工作。

这一层只需引入已有 Thread、证据和报告。新 Chat、员工选择、长期任务、数据建模和技能中心与结果核对无关，不必进入这次交付。

需要在自有产品中打开已有调查时，可以参考官方文档的[已有会话配置方式](https://help.aliyun.com/zh/starops/user-guide/console-integration-scenario)。

这一层要额外注意链接和接收者。Ticket 只能打开一次，适合临时交付，不适合作为产品里的固定工作入口；具体有效期、浏览器限制和传输建议见[控制台集成方案](https://help.aliyun.com/zh/starops/user-guide/console-integration-scenario)。

## 协作任务

用户拿到告警或工单后还没有答案时，产品需要支持一次可以继续推进的协作任务。引入数字员工、Chat、Thread 和证据，是为了让用户能够补充信息、持续追问，并依据调查过程决定下一步。

引入哪些对象，要看这次调查怎样推进：先告诉数字员工从哪个业务对象、哪个问题开始，Chat 用来追问，Thread 用来保留过程，证据用来帮助用户判断。无关的导航和长期工作对象可以不带进来。

宿主产品也要因此多做一些工作：维护业务对象映射、问题预填、Thread 状态和调查后的返回路径，不能只把用户交给一个空白页面。

一条典型路径是：宿主产品把当前对象映射到 Workspace/Project，并指定数字员工；用户带着初始问题进入 Chat；数字员工调查并呈现证据；用户继续追问，Thread 保存过程；最后用户回到原产品处理结果。

几个选择可以按任务判断：

- **固定还是可选员工**：专用诊断入口可以固定员工，减少无关分支；需要用户自行选择工作方式时，再保留选择。
- **新 Thread 还是已有 Thread**：处理新问题开始新调查，核对或延续已有工作则打开已有 Thread。
- **预填还是自动发送**：需要用户确认时预填问题，需要自动提交时选择发送；具体行为与配置见官方参数说明。
- **保留多少界面**：围绕当前任务保留调查、证据和必要导航，避免无关入口打断工作。

希望调整内嵌页面的显示效果，可以参考官方文档[可配置的参数列表](https://help.aliyun.com/zh/starops/user-guide/console-integration-scenario#a6266d7938jak)。参数配置之前，宿主产品需要先明确业务对象、用户动作和调查后的返回路径。

## 持续工作台

如果用户会反复处理不同问题，单张结果页或任务页就不够用了。这时需要一套持续工作台，让用户以后还能继续查询、追问和处理工作。

这一层需要保留数字员工、Workspace、Chat、Thread 和证据之间的完整交互，让用户能够进入、调查、追问，并在以后继续工作。这里的持续工作台指产品形态；Workspace 则是控制台里用于确定工作范围的上下文对象。Mission 等长期对象是否引入，仍要按用户任务判断，不能因为同处控制台就全部纳入。

接入以后，工作还没有结束：持续入口、动态 Ticket、用户与权限管理、审计、浏览器兼容和失效恢复，都需要长期维护。

持续工作台的设计重点因此从单个任务转向整个使用环境：默认员工和数据范围怎样设置，用户是否可以切换，哪些导航需要保留，谁能获得入口，以及页面失效后怎样恢复。公开体验或通用诊断入口可以固定员工和 Workspace、隐藏切换并保留完整工作台；面向多团队的业务入口则要重新评估数据范围与员工选择，不能直接照搬。

持续入口需要动态获取新 Ticket，并设计刷新和失败提示；页面 URL、访问令牌和 STS 的过期规则见 [`CreateTicket` API](https://help.aliyun.com/zh/starops/developer-reference/api-starops-2026-04-28-createticket)。

## 产品取舍

**复用控制台还是自建体验。** 自建可以控制全部交互，但需要自己实现调查过程、证据呈现和 Thread 连续性；复用控制台保留这些能力，同时接受 STAROps 的页面形态、权限继承和 Ticket 生命周期。只有确实需要这些能力时，才值得复用整套控制台。

**完整工作台还是任务化裁剪。** 公开体验和通用诊断需要让用户看到完整工作方式，可以保留更多界面；告警、工单等业务入口应围绕当前对象裁剪，避免无关导航把用户带离任务。该保留多少，取决于用户要做什么，而不是参数能隐藏多少。

**固定上下文还是开放选择。** 固定员工和 Workspace 可以减少进入前配置、控制数据范围；开放选择更灵活，但要求用户理解更多 STAROps 概念，也需要更完整的权限设计。专用任务通常更适合收敛，通用工作台可以保留更多选择。

## 宿主责任

无论承接哪一层，宿主产品都最了解自己的业务对象和用户。URL 参数可以带入 Workspace、Project、员工或 Thread，但不能替代宿主产品的对象映射、接收者管理和任务闭环。

![](./assets/images/02-host-starops-responsibilities.png)

官方文档说明，生成的链接会继承 `CreateTicket` 接口调用者已有的权限，没有给出按接收者设置权限或撤销的参数。复刻页用 Ticket 打开后，控制台只显示默认头像，没有出现签发用的 RAM 角色名。宿主产品因此仍要自己记录把入口交给了谁，不能依赖控制台识别接收者。

签发侧应使用 RAM 用户，避免使用主账号，也不要把 AccessKey 或 STS 密钥放进浏览器。隐藏导航和侧栏只改变显示，不能代替资源授权；免登录链接继承调用者权限，也不能当作可以公开发布的匿名地址。

任务闭环同样留在宿主产品。STAROps 负责被复用的调查与证据呈现，宿主产品负责用户为什么进入、调查后回到哪里，以及 Ticket、访问令牌或 iframe 失效时怎样继续。页面能打开只是入口可用，并不等于整个产品任务已经完成。

## Playground 案例

### 原 Playground 的选择

公开对客体验页是 [STAROps Playground](https://sls.aliyun.com/doc/playground/staropsdemo.html)。它把 STAROps Chat 的完整工作台内嵌到 SLS 文档站，而不是只展示一份诊断报告。页面通过 URL 参数指定数字员工、Workspace 和地域，并隐藏 Workspace 切换。

Playground 面向的是想直接体验 STAROps 的用户，所以保留新建会话、调查和历史工作等入口，让用户看到完整的工作台。固定数字员工和 Workspace 减少进入前配置；宿主页负责文档站入口，STAROps 负责调查、会话和相关工作台功能。它面向通用体验，不是围绕某个告警或工单展开的协作任务。

### 复刻的判断

我们 1:1 复刻了 STAROps Playground 的生产页面，保留宿主页布局、内嵌区域和页面参数，只把控制台地址的获取方式改为文档中的 `CreateTicket`。

用户每次打开复刻页，后端都会获取一张新的 Ticket，再加载 STAROps 工作台。宿主页入口保持不变，Ticket 按需生成，也不会出现在宿主页地址中。

![](./assets/images/03-playground-replica-flow.png)

复刻页实际渲染出了新建会话、智能查数、快速调查、深度调查、最近会话和长期任务等入口，也能看到工作空间引用、时间范围，以及可观测、资源、流水线和代码访问等数据入口。由此可以判断，复刻页已经进入真实的 STAROps 工作台，而不是只复制了宿主页面外观。

技术链路也已核对：无需登录阿里云账户即可访问；两次独立加载拿到两张不同 Ticket，均正常渲染；同一张 Ticket 第二次打开时被拒绝。这些结果证明页面入口和 Ticket 机制可行，但还不能证明数字员工的排障效果。

### 用一次会话验证排障能力

最后，需要用一次真实会话验证复刻页是否保留了 STAROps 的调查能力。验证应从复刻页新建会话，提出一个只读、限定时间和对象的排障问题，并记录四项结果：

![](./assets/screenshots/01-playground-diagnosis-request.png)

1. 是否进入预期的 Workspace 和数字员工；
2. 数字员工是否实际查询了相关数据，而不只是给出一般性建议；
3. 回答是否包含可核对的对象、时间、指标或日志证据，以及结论和未确定项；
4. Thread 是否保存这次会话，使用户能够继续追问。

这些结果共同决定复刻是否只复制了页面，还是同时保留了 STAROps 的调查能力。若数据或权限不足，应记录实际缺口；页面能够打开不能代替排障验证。

![](./assets/screenshots/02-playground-diagnosis-evidence.png)

## 采用顺序

实际做方案时，可以按这个顺序检查：

1. **先定用户目标与承接深度**：根据调查是否完成、用户是否参与、上下文是否延续，选择调查结果、协作任务或持续工作台。
2. **再定引入范围与产品取舍**：说明为什么复用 STAROps，哪些对象需要引入，哪些不引入，以及复用或自建、完整或裁剪、固定或开放分别要付出什么。
3. **明确责任边界**：确定业务对象、用户动作、调查后的返回路径、接收者与失效恢复分别由谁负责。
4. **最后定页面与 Ticket**：选择已有 Thread、携带上下文的 Chat 或完整工作台，再配置相应参数、动态取票和 iframe。
5. **在采用环境中复核**：核对权限、URL 与访问令牌过期、失败恢复、接收者审计和目标浏览器兼容性；若采用 RAM 角色与 STS 动态签发，还需单独验证该链路。审计事件定义与查询入口见[安全与审计文档](https://help.aliyun.com/zh/starops/user-guide/security-and-audit-of-starops)。

先确认为什么引入以及引入到哪一层，再决定怎样打开页面，才能避免把接入成功误当成功能设计完成。

## 总结

控制台接入要回答的，是用户怎样进入调查、继续调查，以及调查后回到哪里。承接深度由调查是否完成、用户是否参与、工作是否持续发生来决定，页面和 Ticket 只负责实现这些选择。

STAROps 提供被复用的调查与证据呈现，宿主产品保留业务对象、接收者和任务闭环。评价融入是否成功，要看用户能否在自己的业务上下文里完成工作；页面能否打开只是其中一步。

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
