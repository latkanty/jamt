# DsZq Resource Hub

DsZq Resource Hub is a curated technical aggregation and redirection platform designed for developers, data analysts, and sports-tech enthusiasts who require high-frequency access to domain-specific live data streams, match result endpoints, and analytical reference surfaces. The project does not host original match data but instead provides a structured, maintainable, and human-readable catalog of external resources that are essential for building downstream applications such as real-time scoreboards, historical match databases, trend analysis dashboards, and predictive modeling pipelines.

Target users include backend engineers integrating third-party sports data APIs, frontend developers building reactive match tracking interfaces, data scientists conducting performance regression studies, and DevOps engineers who need a reliable source-of-truth reference for external endpoint availability. By centralizing these URLs into a single version-controlled repository, the project reduces fragmentation, minimizes manual bookmark sprawl, and enables team-wide consistency when referencing external data origins. The repository is designed to be cloned, extended, and deployed as a lightweight static reference hub or integrated into CI/CD workflows for automated endpoint health checks.

## 功能概览

**结构化外链目录** - Provides a logically grouped markdown-based index of all external resource URLs, categorized by data type such as match schedules, real-time odds, final scores, and team rankings, enabling rapid visual scanning and programmatic parsing.

**端点和可用性备注** - Each listed URL includes a companion metadata field (maintained via comments in the configuration layer) that describes expected data format, update frequency, and typical latency characteristics, which assists in integration planning.

**轻量级本地预览服务器** - Includes a zero-dependency Python HTTP server script that serves the index page locally, allowing developers to browse the resource catalog in a browser without internet access to the repository hosting platform.

**自动化链接健康检查脚本** - Provides a bash-based cron-compatible validation tool that sends HEAD requests to each configured URL and logs response status codes, facilitating proactive monitoring of external service availability.

**环境变量驱动配置** - Supports optional override of base URLs via `.env` file, enabling developers to switch between production, staging, or mock endpoints without modifying the core catalog files.

**可扩展分类标签系统** - Implements a simple tag-based classification (e.g., `[live]`, `[archive]`, `[odds]`, `[standings]`) within the resource list, which can be filtered using grep or integrated into custom dashboard frontends.

**Markdown 模板生成器** - Includes a helper script that generates new resource entry templates with predefined fields, reducing human error when adding new endpoints and enforcing consistent formatting.

**离线文档包** - Bundles a printable PDF-friendly version of the resource catalog generated via pandoc, suitable for air-gapped environments or physical documentation binders.

## 应用场景

**实时赛事数据聚合原型开发** - A backend team building a proof-of-concept live score aggregator can clone this repository and immediately obtain eight distinct endpoint candidates for match flows, results, and analytical feeds, eliminating the need to manually search for and verify URLs from disparate sources.

**数据管道周期性抽取任务** - Data engineers designing an ETL pipeline that pulls match statistics on an hourly basis can reference the resource list as the configuration source for their scheduler, and use the provided health check script to pre-validate endpoint responsiveness before each extraction window.

**团队内部知识库与新人入职培训** - Development teams onboarding new members can direct them to this repository as the canonical reference for all external data origins used across projects, reducing scattered documentation and ensuring everyone operates from the same set of validated URLs.

**离线环境下的文档镜像准备** - For deployments in restricted network zones where external browsing is limited, administrators can use the included offline generation script to produce a static HTML mirror of the resource catalog and serve it via an internal web server, maintaining reference availability without external internet access.

**持续集成中的端点回归测试** - CI pipelines can invoke the link validation script as a non-blocking test step, alerting the team via log outputs whenever any external resource returns a non-2xx or non-3xx status, enabling rapid detection of third-party API changes or outages.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/dszq-hub/dszq-resource-hub.git
cd dszq-resource-hub

# Install dependencies (Python 3.6+ required for local server)
# No additional pip packages are required for core functionality.
# For optional PDF generation, install pandoc separately.

# Run the local preview server on port 8000
python3 -m http.server 8000

# Alternatively, run the health check script to validate all URLs
chmod +x scripts/check_links.sh
./scripts/check_links.sh

# Open your browser and navigate to http://localhost:8000 to view the index.
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Python | 3.6 及以上 | 用于运行内置 HTTP 服务器及辅助脚本；低于此版本可能导致 `http.server` 模块行为异常 |
| Bash | 4.0 及以上 | 执行链接健康检查脚本，旧版本可能不支持关联数组和正则表达式扩展 |
| curl | 7.68 及以上 | 健康检查脚本依赖 curl 发送 HTTP HEAD 请求，旧版本可能缺少超时控制参数 |
| pandoc | 2.9 及以上（可选） | 如需生成 PDF 离线文档，必须安装 pandoc 及其 LaTeX 引擎 |
| Git | 2.20 及以上 | 用于克隆仓库和管理版本更新，推荐使用最新稳定版以支持稀疏检出等高级功能 |
| 操作系统 | Linux / macOS / WSL2 | 脚本工具基于 Unix 风格命令行；Windows 原生环境未经测试，建议使用 WSL2 或 Cygwin |
| 网络访问 | 出站 HTTPS/HTTP 可达 | 所有外部资源链接均需公网访问；内网部署需另行配置代理或 hosts 解析 |
| 磁盘空间 | 少于 50 MB | 仓库体积极小，仅包含纯文本文件、脚本和静态资源，不占用大量存储 |

## 文档导航

| 层面 | 目录 / 文件 | 回答的问题 |
|------|-------------|------------|
| 用户入门 | `README.md` | 项目定位是什么？包含哪些功能？如何快速启动预览服务器？ |
| 资源索引 | `docs/resources.md` | 全部外部 URL 的完整列表、分类标签、以及每条资源的预期用途说明是什么？ |
| 运维参考 | `scripts/check_links.sh` | 如何自动化验证所有链接的可达性？如何解读健康检查的返回码和日志输出？ |
| 扩展开发 | `docs/contribution-guide.md` | 新增外部资源时应遵循什么格式？提交变更需要经过哪些审查步骤？ |
| 配置管理 | `.env.example` | 如何通过环境变量覆盖默认端点？如何为不同部署环境（开发/预发布/生产）维护独立的配置？ |
| 故障排查 | `docs/troubleshooting.md` | 当本地服务器无法启动或健康检查大面积失败时，应按照什么顺序排查网络、权限和依赖问题？ |
| 版本历史 | `CHANGELOG.md` | 每个版本更新了哪些资源链接？哪些脚本得到了改进？是否存在破坏性变更？ |
| 架构概览 | `docs/architecture.md` | 项目的目录组织原则是什么？各脚本之间的调用关系如何？静态生成与动态检查如何分离？ |

## 资源列表

### 赛事数据核心端点

- dszuqiuw.com.cn
- dszuqiubifengw.com.cn
- dszuqiujishibifengw.com.cn

### 赛程与赛果专用端点

- dszuqiusaicheng.com.cn
- dszuqiusaiguo.com.cn
- dszuqiubisaijieguo.com.cn

### 排名与分析数据端点

- dszuqiujifenbang.com.cn
- dszuqiufenxi.com.cn

## 项目结构

```
dszq-resource-hub/
├── README.md                      # 项目总览、快速开始、安装要求与文档导航
├── CHANGELOG.md                   # 按语义化版本记录每次增删改的资源链接和脚本变更
├── LICENSE                        # MIT 许可证全文
├── .env.example                   # 环境变量模板，展示可覆盖的 BASE_URL 和 TIMEOUT 参数
├── .gitignore                     # 忽略本地临时文件、日志输出和 IDE 配置目录
├── docs/                          # 详细文档目录
│   ├── resources.md               # 完整资源列表，含分类、标签、最后验证时间和备注
│   ├── contribution-guide.md      # 贡献者操作流程：分支策略、提交规范、PR 模板
│   ├── troubleshooting.md         # 常见故障现象、诊断步骤和修复建议
│   └── architecture.md            # 项目设计决策、脚本交互关系和数据流示意图
├── scripts/                       # 可执行工具脚本目录
│   ├── check_links.sh             # 并发发送 HEAD 请求，输出 CSV 格式可达性报告
│   ├── generate_template.sh       # 交互式脚本，引导用户生成新资源条目的 Markdown 模板
│   └── offline_build.sh           # 调用 pandoc 将 resources.md 转换为 PDF 和 HTML 离线包
├── src/                           # 源代码目录（预留未来扩展为动态仪表盘）
│   ├── parser.py                  # 解析 resources.md 并输出 JSON 格式供其他程序消费
│   └── validator.py               # 校验 URL 格式、去重和协议一致性，用于 pre-commit 钩子
├── tests/                         # 单元测试和集成测试目录
│   ├── test_parser.py             # 测试 parser.py 对异常格式和缺失字段的处理
│   └── test_validator.py          # 测试 validator.py 对各类非法输入的错误检测能力
└── static/                        # 静态资源目录（用于本地预览服务器的样式和图标）
    ├── index.html                 # 资源目录的可视化入口页面，引用 style.css
    └── style.css                  # 简洁响应式样式，针对桌面和移动端阅读优化
```

## 贡献指南

1.  **派生仓库并创建功能分支** - 从主仓库派生个人副本，然后使用 `git checkout -b feature/add-resource-xxx` 创建新分支，确保分支名称简明描述变更内容，例如 `feature/add-odds-endpoint` 或 `fix/broken-standings-url`。

2.  **遵循资源条目模板格式** - 在 `docs/resources.md` 中新增或修改 URL 时，必须严格按照现有条目的格式：每行包含分类标签（如 `[live]`）、裸 URL（严格按原始形式）、以及一段简短用途说明。提交前运行 `src/validator.py` 进行本地格式验证。

3.  **更新变更日志** - 在 `CHANGELOG.md` 的 `[Unreleased]` 节下添加变更记录，格式为 `- 添加资源: dszuqiusaicheng.com.cn (赛程端点)` 或 `- 移除失效链接: dszuqiuold.com.cn`，保持历史清晰可追溯。

4.  **提交并通过 CI 健康检查** - 提交代码后，GitHub Actions 或本地 pre-commit 钩子会自动运行 `scripts/check_links.sh` 对所有列出的 URL 进行可达性验证。若新增端点返回非 2xx/3xx 状态，需在备注中说明预期行为或提供替代端点。

5.  **发起拉取请求并等待审查** - 推送分支到远程仓库后，创建 Pull Request 并填写 PR 模板中的检查项（包括是否通过链接验证、是否更新文档、是否添加测试）。至少一名维护者审查通过后，变更将被合并入主分支，并随下一个版本发布。

## 常见问题

**问：我按快速启动步骤运行 `python3 -m http.server` 后，浏览器访问 `localhost:8000` 显示目录列表而不是资源索引页面，怎么办？**

答：这是正常行为，因为项目根目录下默认没有 `index.html` 文件。请直接点击或导航至 `docs/resources.md` 查看资源列表。若希望默认显示美化页面，可以手动将 `static/index.html` 复制到根目录，或修改启动命令为 `python3 -m http.server --directory static/` 来指定静态目录。推荐使用 `docs/resources.md` 作为主要阅读入口，它包含最完整的元数据。

**问：健康检查脚本 `check_links.sh` 对所有域名都返回 `000` 或 `timeout`，但我在浏览器中可以正常访问这些网站，是什么原因？**

答：该脚本使用 `curl --head --max-time 5` 发送 HEAD 请求，部分外部服务器可能禁用 HEAD 方法或对非浏览器 User-Agent 返回 403/405。此时可以修改脚本，将 `--head` 替换为 `--get --max-time 10` 以发送 GET 请求（但注意这会消耗更多流量）。另外，请检查您的网络环境是否要求配置 HTTP 代理，若是，请在脚本中通过 `-x` 参数指定代理地址。若所有端点均不可达，也可能是因为这些域名仅在特定地理区域或特定网络环境下可解析，请与您的网络管理员确认。

**问：我想在 CI 流水线中使用这个仓库作为外部 URL 的配置源，但我不希望每次构建都克隆整个仓库，有轻量级方案吗？**

答：推荐使用 Git 的稀疏检出（sparse checkout）功能，仅拉取 `docs/resources.md` 文件。具体命令为：`git clone --filter=blob:none --sparse <repo-url>` 后执行 `git sparse-checkout set docs/resources.md`。另外，您也可以直接通过原始文件链接（如 `https://raw.githubusercontent.com/dszq-hub/dszq-resource-hub/main/docs/resources.md`）使用 `curl` 或 `wget` 获取最新版本的资源列表，无需克隆仓库。但请注意，此方式无法获取脚本工具和文档上下文，适合仅需静态列表的场景。

## 许可证

MIT

> 外链数量: 8 | 生成时间: 2026-07-06 04:56:10
