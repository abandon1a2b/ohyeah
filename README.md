# ohyeah

![ohyeah · 本地工作记忆，保留原始请求、结论与后续纠错](docs/assets/ohyeah-cover.svg)

**给编码 Agent 的本地工作记忆与证据检索服务。** 当你想知道「上次为什么改了这个路由，后来又纠正了什么」，ohyeah 可以从接入的 Codex 对话和项目文档中找回相关记录，并给出原始出处。

[快速开始](#快速开始) · [检索示例](#检索示例) · [同步与恢复](#同步与恢复) · [文档导航](#文档导航)

## 快速开始

**1. 启动本地服务。** 在仓库根目录运行以下命令。Go 和 Node.js 版本分别见 [go.mod](go.mod) 和 [.node-version](.node-version)。

```bash
npm ci
make build
./ohyeah serve
```

打开 [本地控制台](http://127.0.0.1:8787)。默认托管模式首次启动时会从 GitHub Releases 下载并校验 Meilisearch，随后启动本地搜索引擎。

**2. 接入一个来源。** 在控制台的配置页添加项目、采集器和挂载点。项目填工作区绝对路径，采集器填本机可执行文件，挂载点指向待检索的文档或会话目录。Codex 和 Markdown 的采集器由外部扩展提供，首次接入前需准备相应程序。[配置示例](config.example.yaml) · [采集器协议](docs/collector-protocol.md)

**3. 找回第一条记录。** 保存配置后，在来源页执行同步。打开搜索页，选择项目，输入需求编号、服务名或故障现象。点开结果即可查看正文和来源，再按需回到代码或日志核实当前状态。

## 检索示例

服务运行时，可从[本地下载页](http://127.0.0.1:8787/downloads)获取 Python 或 Node.js 客户端。以下命令在解压后的 `ohyeah` 目录运行，`example` 换成自己的项目 ID。

```bash
python3 scripts/ohyeah.py projects
python3 scripts/ohyeah.py search "OrderService 路由 回滚" --project example
python3 scripts/ohyeah.py search "缓存 失效" --project example --kind conclusion,verification
```

把相关关键词放在同一对引号内。用结果中的记忆 ID 执行 `python3 scripts/ohyeah.py get <memory-id>` 可读完整记录。Agent 也可通过 [Codex Skill](SKILL.md) 使用同一套工作流。

## 同步与恢复

| 你关心的问题 | ohyeah 如何处理 |
| --- | --- |
| 后来有人纠正了结论？ | 保存采集器声明的纠错关系，检索时抑制已被推翻的记录，并保留来源供复核。 |
| 一次同步会删掉什么？ | 本机 CLI 的 `sync --dry-run` 会预览变更和删除数量。完整快照会清理该来源中本次缺失的文档。 |
| 某个采集器失败了？ | 各挂载点独立提交。失败来源保留上次成功的数据，其他来源继续同步。 |
| 搜索索引需要重建？ | SQLite 保存记录、来源关系和待投递的索引更新，可从中重建 Meilisearch 索引。 |

控制台提供手动同步和索引诊断。使用本机 Go CLI 直接操作状态库前，先停止 `serve`；服务运行期间使用控制台或 HTTP 客户端。[使用与设计指南](docs/guide.md)

## 文档导航

| 想做什么 | 从这里开始 |
| --- | --- |
| 配置 CLI、文件监听、全文或混合检索 | [使用与设计指南](docs/guide.md) · [完整配置示例](config.example.yaml) |
| 为新数据源编写采集器 | [Collector 协议](docs/collector-protocol.md) |
| 将另一台机器的采集结果上传到中央服务 | [远程采集上传](docs/uploads.md) |
| 配置团队登录、项目权限和机器账号 | [授权指南](docs/authorization.md) · [Keycloak 本地示例](deploy/oidc-demo/README.md) |
| 开发、测试、备份或重建索引 | [维护指南](docs/maintenance.md) · [HTTP API Schema](docs/api.schema.json) |
