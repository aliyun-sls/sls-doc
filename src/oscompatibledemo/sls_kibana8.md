# Docker compose的方式对接Kibana 8

本文介绍通过 Docker compose 部署 Kibana 8，经 kproxy 访问日志服务（SLS）的 Elasticsearch 兼容接口。配套文档：[对接Kibana（7.x）](./sls_kibana.md)。

## 环境依赖
* Docker >= 1.18，且支持 `docker compose`（v2）命令
* 建议预留 4GB 以上可用内存（本地 Elasticsearch 堆内存 2GB + Kibana 约 1.5GB）

## 版本说明

本文提供的 compose 文件默认使用 **Kibana / Elasticsearch 8.19.26 + kproxy 2.1.12**：

* 8.19.26 已包含 Elastic 官方对 CVE-2026-78592、CVE-2026-78608 等 Kibana 安全漏洞的修复（修复分别自 8.19.16、8.19.21 起）。7.17 系列已停止维护，官方不再为上述漏洞提供 7.x 修复版本，建议新部署直接使用 8.19.x。
* **版本耦合**：Kibana 8.x 要求本地 Elasticsearch 的版本不低于 Kibana 的 minor 版本（如 Kibana 8.19 需要 ES >= 8.19）。升级时请**同时修改 compose 中 `es`、`setup`、`kibana` 三个服务的镜像版本**，只升 Kibana 会导致启动失败。
* 镜像中已预置 Kibana 8 所需的两项适配，无需手工配置：
  * Kibana 8 禁止使用 `elastic` 超级用户连接 ES。compose 中的 `setup` 服务会自动把内置 `kibana_system` 用户的密码设置为 `ES_PASSWORD`，Kibana 使用该用户连接。
  * Kibana 8 的 ES 客户端会校验响应头 `X-Elastic-Product: Elasticsearch`。kproxy 通过 `REF_HEADER_KEY` / `REF_HEADER_VALUE` 环境变量自动注入该头。
* 海外地域可将镜像仓库前缀替换为 `sls-registry.ap-southeast-1.cr.aliyuncs.com/kproxy/`（同名 tag 已同步）。

::: warning 从 7.x 升级注意
如果之前按[对接Kibana（7.x）](./sls_kibana.md)部署过 ES 7 + Kibana 7 的栈，**不能直接把旧的 `data` 目录挂给 ES 8 容器复用**：ES 7 与 ES 8 的数据目录不兼容，直接复用会导致 ES 8 启动失败。正确做法：
1. 新建一个目录按本文重新部署（`.env` 可以沿用旧栈的配置）；
2. index pattern 无需手工迁移，`index-patterner` 会在新栈中自动重建；
3. 在 7.x Kibana 中自定义的 Dashboard / 可视化，先在旧栈 `Stack Management → Saved Objects` 导出（勾选 Include related objects），再导入新栈即可。已实测 7.17 → 8.19 导出导入兼容，面板正常出数。由于 kproxy 自动创建的 index pattern ID 由名称决定（新旧栈中 project/logstore 名称一致时 ID 相同），**SLS 旧栈迁移到 SLS 新栈无需替换 ID**；[Kibana Dashboard迁移](./kibana_dashboard_transfer.md)中的 ID 替换步骤仅适用于从自建 ES（随机 UUID 的 index pattern）迁移的场景；
4. 确认新栈可用后再下线旧栈。SLS 中的日志数据不受影响（数据始终在 SLS 侧，本地 ES 只存 Kibana 元数据）。
:::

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
wget https://sls.aliyun.com/doc/docker-compose-8.yaml -O docker-compose.yaml
```

* 执行以下命令，启动服务。

```
docker compose up -d
```

* 执行以下命令，查看服务状态。

```
docker compose ps
```

正常情况下 `es`、`kproxy`、`kibana`、`index-patterner` 均为运行状态；`setup` 为一次性任务，显示 `Exited (0)` 属正常（它负责初始化 `kibana_system` 密码）。

* 部署完成后，在浏览器中输入http://${部署Kibana的IP地址}:5601，进入Kibana的登录页面，用户名输入 `elastic`，密码输入步骤二中设置的 `ES_PASSWORD`。

* 登录后进入 Discover，选择自动创建的 index pattern（名称形如 `<project或别名>.<logstore>`）即可查询 SLS 数据。注意把时间范围调整到数据实际写入的时间段，默认「最近 15 分钟」可能查不到历史数据。

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| Kibana 启动即退出，日志报 `value of "elastic" is forbidden ... Use a service account token instead` | 使用了旧版 compose 或手工把 `ELASTICSEARCH_USERNAME` 改成了 `elastic`。Kibana 8 只允许 `kibana_system` 等非超级用户连接，请使用本文提供的 compose（`setup` 服务会自动初始化密码）。 |
| Kibana 查询报 `The client noticed that the server is not Elasticsearch and we do not support this unknown product` | kproxy 缺少 `REF_HEADER_KEY=X-Elastic-Product` / `REF_HEADER_VALUE=Elasticsearch` 环境变量，响应头未注入。使用本文提供的 compose 即可。 |
| Kibana 日志报 Elasticsearch 版本不兼容 | 本地 ES 版本低于 Kibana 的 minor 版本，按「版本说明」同时升级 `es`、`setup`、`kibana` 三个服务。 |
| ES/Kibana 返回 401 | 检查 `ES_PASSWORD` 是否含 `#` 被截断（见上方警告）；修改密码后需清空 `data` 目录重新初始化，或进入 ES 容器手动重置密码。 |
| `setup` 长时间不退出 | ES 未就绪或密码不对，`docker compose logs es` 查看 ES 状态。 |
| Discover 有 index pattern 但查不到数据 | 多为时间范围不匹配；也可能该 logstore 本身为空，可换一个 logstore 验证。 |