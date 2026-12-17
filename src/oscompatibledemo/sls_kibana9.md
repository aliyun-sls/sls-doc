# Docker compose的方式对接Kibana 9

本文介绍通过 Docker compose 部署 Kibana 9，经 kproxy 访问日志服务（SLS）的 Elasticsearch 兼容接口。配套文档：[对接Kibana（7.x）](./sls_kibana.md)、[对接Kibana8](./sls_kibana8.md)。

::: warning 使用前必读
Kibana 9 的**查询、分析、Dashboard 主链路已验证可用**（9.5.6 + kproxy 2.1.11，真实 SLS 数据），但存在若干已知限制（见下文「已知限制」），集中在堆栈管理页、ES|QL 与 Fleet 等非主链路功能。生产部署前请评估这些限制是否影响你的使用场景；如只需要日志查询/分析/Dashboard，主链路不受影响。
:::

## 环境依赖
* Docker >= 1.18，且支持 `docker compose`（v2）命令
* 建议预留 4GB 以上可用内存（本地 Elasticsearch 堆内存 2GB + Kibana 约 1.5GB）

## 版本说明

本文提供的 compose 文件默认使用 **Kibana / Elasticsearch 9.5.6 + kproxy 2.1.12**：

* **版本耦合**：Kibana 9.x 要求本地 Elasticsearch 的版本不低于 Kibana 的 minor 版本（如 Kibana 9.5 需要 ES >= 9.5）。升级时请**同时修改 compose 中 `es`、`setup`、`kibana` 三个服务的镜像版本**，只升 Kibana 会导致启动失败。
* 镜像中已预置 Kibana 9 所需的两项适配（与 Kibana 8 相同），无需手工配置：
  * Kibana 9 禁止使用 `elastic` 超级用户连接 ES。compose 中的 `setup` 服务会自动把内置 `kibana_system` 用户的密码设置为 `ES_PASSWORD`，Kibana 使用该用户连接。
  * Kibana 9 的 ES 客户端会校验响应头 `X-Elastic-Product: Elasticsearch`。kproxy 通过 `REF_HEADER_KEY` / `REF_HEADER_VALUE` 环境变量自动注入该头。
* 查询语法兼容性：KQL / Lucene 由 Kibana 服务端转成 ES DSL 后发出，SLS ES 兼容接口支持的查询子集在 Kibana 9 下照常工作；Discover 的分页走 PIT + `search_after`，kproxy 已支持。
* 海外地域可将镜像仓库前缀替换为 `sls-registry.ap-southeast-1.cr.aliyuncs.com/kproxy/`（同名 tag 已同步）。

## 已知限制（9.5.6 实测）

| # | 限制 | 说明 |
| --- | --- | --- |
| 1 | 堆栈管理 / 高级设置页可能崩溃 | Kibana 9 的 AI 助手插件会调用 `/internal/elastic_assistant/capabilities` 做能力检查，该检查经 kproxy 访问 SLS 失败（500）时会导致管理页整体报错「无法加载页面」。Discover / Dashboard 主链路不受影响。 |
| 2 | ES\|QL 不支持 SLS 数据源 | ES\|QL 查询原样发送到 ES 的 `_query` 接口，SLS ES 兼容接口不支持该接口。在 Discover 中切换 ES\|QL 会报错（如 `verification_exception - Unknown index`）。请使用 KQL / Lucene 查询。 |
| 3 | ES\|QL 入口无法通过配置关闭 | Kibana 9 提供 advanced setting `enableESQL`，但实测 9.5.6 中关闭后 Discover 的 ES\|QL 入口仍显示；叠加限制 1（管理页崩溃），暂无可靠的关闭路径。忽略该入口即可，不影响 KQL 使用。 |
| 4 | Fleet / Workflows 等内部功能不可用 | Kibana 9 新增的内部数据流管理 API（如 rollover）未被 SLS 兼容层覆盖，日志中会出现 `index_not_found` 报错。这些功能非 SLS 场景目标功能，可忽略。 |
| 5 | 脚本直调 Kibana API 需带版本头 | Kibana 9 的内部 API 为版本化路由，脚本调用需带 `elastic-api-version` 请求头，否则报 "not available with the current configuration"。浏览器 UI 不受影响。 |

## 部署过程

* 在服务器执行以下命令，创建一个名为sls-kibana的新目录，准备好权限
```
mkdir sls-kibana

cd sls-kibana

mkdir data
chmod 777 data 
```

* 在sls-kibana目录创建.env文件，内容如下，请根据实际参数修改。

::: warning 密码注意
`ES_PASSWORD` 的值如果包含 `#`，必须用双引号包起来（如 `ES_PASSWORD="ab#cd1234"`），否则 docker compose 会把 `#` 之后的内容当注释截断，导致 ES/Kibana 鉴权失败（401）。建议直接使用不含 `#` 的密码。
:::

```
ES_PASSWORD=aStrongPassword  # 请根据实际情况修改

SLS_ENDPOINT=cn-huhehaote.log.aliyuncs.com
SLS_PROJECT=etl-dev-7494ab****
SLS_ACCESS_KEY_ID=xxx
SLS_ACCESS_KEY_SECRET=xxx
# ECS_ROLE_NAME="" # 如果使用ecs ram角色的方式访问，这里填具体ecs ram角色名
#SLS_PROJECT_ALIAS=etl-dev # 可选，如果觉得SLS_PROJECT名字太长，可以设置一下别名
#SLS_LOGSTORE_FILTERS="access*" # 可选，过滤哪些logstore自动创建index pattern，多个index pattern用逗号分隔，比如 "access*,error*"，注意加上双引号
#KIBANA_SPACE=default # 可选，指定索引模式（index pattern）创建在哪个space下， 不存在则自动创建。

# 如果有更多project，可以继续加；compose 已内置 255 个 project 引用（默认 + 编号 2~255），直接在 .env 增加对应变量即可
#SLS_ENDPOINT2=cn-huhehaote.log.aliyuncs.com
#SLS_PROJECT2=etl-dev2
#SLS_ACCESS_KEY_ID2=xxx
#SLS_ACCESS_KEY_SECRET2=xxx
#SLS_PROJECT_ALIAS2=etl-dev2 # 可选，如果觉得SLS_PROJECT名字太长，可以设置一下别名
#SLS_LOGSTORE_FILTERS2="test*log" # 可选，过滤哪些logstore自动创建index pattern创建,多个pattern用逗号分隔，比如 "access*,error*"，注意加上双引号
#KIBANA_SPACE2=default # 可选，指定index parttern创建在哪个space下; 不存在则自动创建
```

* 下载准备好的docker compose文件
```
wget https://sls.aliyun.com/doc/docker-compose-9.yaml -O docker-compose.yaml
```

* 执行以下命令，启动服务。

```
docker compose up -d
```

* 执行以下命令，查看服务状态。

```
docker compose ps
```

正常情况下 `es`、`kproxy`、`kibana`、`index-patterner` 均为运行状态；`setup` 为一次性任务，显示 `Exited (0)` 属正常（它负责初始化 `kibana_system` 密码）。启动初期日志中可能出现少量 `security_exception`（`setup` 完成前的时序噪声）与限制 4 所述的 rollover 报错，均不影响主链路。

* 部署完成后，在浏览器中输入http://${部署Kibana的IP地址}:5601，进入Kibana的登录页面，用户名输入 `elastic`，密码输入步骤二中设置的 `ES_PASSWORD`。

* 登录后进入 Discover，选择自动创建的 index pattern（名称形如 `<project或别名>.<logstore>`）即可查询 SLS 数据。注意把时间范围调整到数据实际写入的时间段，默认「最近 15 分钟」可能查不到历史数据。

## 从 7.x / 8.x 迁移

::: warning 数据目录不兼容
旧栈（ES 7 或 ES 8）的 `data` 目录**不能**直接挂给 ES 9 容器复用，会导致启动失败。请新建目录按本文重新部署（`.env` 可沿用）。
:::

* index pattern 无需手工迁移，`index-patterner` 会在新栈中自动重建。
* 自定义 Dashboard / 可视化：在旧栈 `Stack Management → Saved Objects` 导出（勾选 Include related objects），再导入新栈。已实测 **7.17 → 9.5 导出导入兼容**（0 错误），面板正常出数。由于 kproxy 自动创建的 index pattern ID 由名称决定（新旧栈 project/logstore 名称一致时 ID 相同），SLS 旧栈迁移到 SLS 新栈**无需替换 ID**；[Kibana Dashboard迁移](./kibana_dashboard_transfer.md)中的 ID 替换步骤仅适用于从自建 ES（随机 UUID 的 index pattern）迁移的场景。
* SLS 中的日志数据不受影响（数据始终在 SLS 侧，本地 ES 只存 Kibana 元数据）。

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| Kibana 启动即退出，日志报 `value of "elastic" is forbidden` | 使用了旧版 compose 或手工把 `ELASTICSEARCH_USERNAME` 改成了 `elastic`。请使用本文提供的 compose（`setup` 服务会自动初始化 `kibana_system` 密码）。 |
| 查询报 `The client noticed that the server is not Elasticsearch ... unknown product` | kproxy 缺少 `REF_HEADER_KEY=X-Elastic-Product` / `REF_HEADER_VALUE=Elasticsearch` 环境变量。使用本文提供的 compose 即可。 |
| Kibana 日志报 Elasticsearch 版本不兼容 | 本地 ES 版本低于 Kibana 的 minor 版本，按「版本说明」同时升级 `es`、`setup`、`kibana` 三个服务。 |
| ES/Kibana 返回 401 | 检查 `ES_PASSWORD` 是否含 `#` 被截断（见上方警告）；修改密码后需清空 `data` 目录重新初始化。 |
| 管理页「无法加载页面」 | 已知限制 1。主链路（Discover/Dashboard）不受影响；如需管理功能可暂用 Kibana 8 栈操作后再迁移。 |
| Discover 切 ES\|QL 后报 `verification_exception` / `Unknown index` | 已知限制 2，ES\|QL 不支持 SLS 数据源，切回 KQL / Lucene。 |
| 脚本调 Kibana API 报 "not available with the current configuration" | 已知限制 5，请求需带 `elastic-api-version` 头。 |
| Discover 有 index pattern 但查不到数据 | 多为时间范围不匹配；也可能该 logstore 本身为空，可换一个 logstore 验证。 |