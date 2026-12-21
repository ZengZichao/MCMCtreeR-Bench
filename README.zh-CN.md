# MCMCtreeR Bench

**基于 Shiny 的中英文双语、亮/暗主题应用，用于通过
[MCMCtreeR](https://github.com/PuttickMacroevolution/MCMCtreeR) 准备 MCMCtree
时间先验，并可视化时间标定系统发育树。**

[English](README.md) | [简体中文](README.zh-CN.md)

[![版本](https://img.shields.io/badge/version-0.1.0-blue.svg)](CITATION.cff)
[![许可](https://img.shields.io/badge/license-GPL--2.0--or--later-green.svg)](LICENSE)
[![R-CMD-check](https://github.com/ZengZichao/MCMCtreeR-Bench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ZengZichao/MCMCtreeR-Bench/actions/workflows/ci.yml)
[![文档](https://github.com/ZengZichao/MCMCtreeR-Bench/actions/workflows/docs.yml/badge.svg?branch=main)](https://zengzichao.github.io/MCMCtreeR-Bench/zh/)

[线上应用](https://zengzichao-mcmctreer-bench.share.connect.posit.cloud/) ·
[中文文档](https://zengzichao.github.io/MCMCtreeR-Bench/zh/) ·
[English docs](https://zengzichao.github.io/MCMCtreeR-Bench/) ·
[问题反馈](https://github.com/ZengZichao/MCMCtreeR-Bench/issues)

MCMCtreeR Bench 是原始 `MCMCtreeR` 包的独立包装层，不修改原包，也不替代
MCMCtree 或 PAML。当前版本 **0.1.0**。

## 目录

- [功能亮点](#功能亮点)
- [界面截图](#界面截图)
- [快速开始](#快速开始)
- [文档](#文档)
- [适用范围与限制](#适用范围与限制)
- [隐私](#隐私)
- [项目结构](#项目结构)
- [开发](#开发)
- [引用](#引用)
- [许可与致谢](#许可与致谢)
- [支持](#支持)

## 功能亮点

- **无需写 R 代码即可准备先验。** 上传树、点击标定节点、填写化石年龄界限，
  选择 `cauchy`、`skewT`、`skewNormal`、`gamma`、`bound`、`upper` 或
  `fixed`，导出可直接用于 MCMCtree 的 `.tre` 文件。
- **核对标定范围。** 每个已选节点都会显示其后代物种，便于确认化石标定覆盖了
  目标类群。
- **可视化时间树。** 导入 MCMCtree、MrBayes、RevBayes 或 User 数据，绘制
  phylogram、cladogram 或后验分布图，并添加地质时间尺；支持 PDF、PNG、SVG
  导出。
- **下载前检查结果。** 输入变化后，结果失效保护会禁用导出；`.tre` 文本同时显示
  在可复制的预览块中。

## 界面截图

| 模式 | 亮色 | 暗色 |
| --- | --- | --- |
| English | ![Light English](man/figures/screenshot-light-en.png) | ![Dark English](man/figures/screenshot-dark-en.png) |
| 中文 | ![Light Chinese](man/figures/screenshot-light-zh.png) | ![Dark Chinese](man/figures/screenshot-dark-zh.png) |

<details>
<summary>更多截图：标定表、时间树与导出面板</summary>

| 视图 | 亮色英文 | 暗色英文 | 亮色中文 | 暗色中文 |
| --- | --- | --- | --- | --- |
| 标定表 | ![Light English calibration](man/figures/screenshot-calibration-light-en.png) | ![Dark English calibration](man/figures/screenshot-calibration-dark-en.png) | ![Light Chinese calibration](man/figures/screenshot-calibration-light-zh.png) | ![Dark Chinese calibration](man/figures/screenshot-calibration-dark-zh.png) |
| 时间树 | ![Light English time tree](man/figures/screenshot-timeline-light-en.png) | ![Dark English time tree](man/figures/screenshot-timeline-dark-en.png) | ![Light Chinese time tree](man/figures/screenshot-timeline-light-zh.png) | ![Dark Chinese time tree](man/figures/screenshot-timeline-dark-zh.png) |
| 导出面板 | ![Light English export](man/figures/screenshot-export-light-en.png) | ![Dark English export](man/figures/screenshot-export-dark-en.png) | ![Light Chinese export](man/figures/screenshot-export-light-zh.png) | ![Dark Chinese export](man/figures/screenshot-export-dark-zh.png) |

</details>

## 快速开始

### 线上使用

1. 打开 <https://zengzichao-mcmctreer-bench.share.connect.posit.cloud/>。
2. 在 **先验标定** 中载入内置示例或自己的树。
3. 选择内部节点，补全标定表，运行估计，下载 `.tre` 文件。
4. 在 **时间树可视化** 中载入数据源，调整绘图参数，下载图片。

请在关闭页面之前下载文件：服务器不会在会话之间保留结果。

### 本地使用

环境要求：R 4.1 或更高版本；首次安装需要联网。

```r
# 1) 如未安装 remotes，先安装一次
install.packages("remotes")

# 2) 安装固定 commit 的上游依赖
remotes::install_github(
  "PuttickMacroevolution/MCMCtreeR@2330e7a9916c3929513ee217d3854be993965f6b",
  build_vignettes = FALSE
)

# 3) 安装 MCMCtreeR Bench
remotes::install_github("ZengZichao/MCMCtreeR-Bench")
mcmctreer::run_app()
```

从源码目录运行时，如未安装 `pkgload` 请先安装，然后执行
`pkgload::load_all()`，再调用 `mcmctreer::run_app()`。

**不要**使用 `install.packages("MCMCtreeR")`：该包已从 CRAN 归档，该命令会失败。
`renv::restore()`、依赖说明与常见问题见
[安装指南](docs/zh/user-guide/installation.md)。

## 文档

文档站点提供[中文](https://zengzichao.github.io/MCMCtreeR-Bench/zh/)与
[English](https://zengzichao.github.io/MCMCtreeR-Bench/)两个版本，Markdown 源码位于
[`docs/zh`](docs/zh/index.md) 与 [`docs/en`](docs/en/index.md)。

| 区域 | 中文 | English |
| --- | --- | --- |
| 用户指南 | [安装](docs/zh/user-guide/installation.md) · [快速开始](docs/zh/user-guide/quickstart.md) · [模块 A](docs/zh/user-guide/module-a.md) · [模块 B](docs/zh/user-guide/module-b.md) · [导出](docs/zh/user-guide/export.md) · [故障排查](docs/zh/user-guide/troubleshooting.md) | [Installation](docs/en/user-guide/installation.md) · [Quick start](docs/en/user-guide/quickstart.md) · [Module A](docs/en/user-guide/module-a.md) · [Module B](docs/en/user-guide/module-b.md) · [Export](docs/en/user-guide/export.md) · [Troubleshooting](docs/en/user-guide/troubleshooting.md) |
| 参考 | [参数参考](docs/zh/reference/parameters.md) · [常见问题](docs/zh/reference/faq.md) · [术语表](docs/zh/reference/glossary.md) | [Parameters](docs/en/reference/parameters.md) · [FAQ](docs/en/reference/faq.md) · [Glossary](docs/en/reference/glossary.md) |
| 部署 | [本地部署](docs/zh/deployment/local.md) · [Connect Cloud 部署](docs/zh/deployment/connect-cloud.md) · [运维](docs/zh/deployment/operations.md) | [Local](docs/en/deployment/local.md) · [Connect Cloud](docs/en/deployment/connect-cloud.md) · [Operations](docs/en/deployment/operations.md) |
| 开发 | [架构](docs/zh/development/architecture.md) · [测试](docs/zh/development/testing.md) · [贡献指南](docs/zh/development/contributing.md) · [文档维护](docs/zh/development/documentation.md) | [Architecture](docs/en/development/architecture.md) · [Testing](docs/en/development/testing.md) · [Contributing](docs/en/development/contributing.md) · [Documentation system](docs/en/development/documentation.md) |
| 关于 | [致谢](docs/zh/about/credits.md) · [许可](docs/zh/about/license.md) · [隐私](docs/zh/about/privacy.md) · [引用](docs/zh/about/citation.md) | [Credits](docs/en/about/credits.md) · [License](docs/en/about/license.md) · [Privacy](docs/en/about/privacy.md) · [Citation](docs/en/about/citation.md) |

## 适用范围与限制

MCMCtreeR Bench 只负责准备输入与图形，**不**运行 MCMCtree/PAML，也不判断化石
年龄在生物学上是否合理。

- **先验分布：** 支持 `cauchy`、`skewT`、`skewNormal`、`gamma`、`bound`、
  `upper` 与 `fixed`，导出为 MCMCtree `.tre` 文本。
- **时间树数据源：** MCMCtree/FigTree、MrBayes、RevBayes 与 User。
- **线上额度：** 上传总量 50 MB、每棵树 3,000 tips 与 6,000 节点、后验
  200,000 行；大后验默认切换为手动重绘。
- **无账号、无持久化存储。** 请在关闭页面前下载产物；完整额度见
  [运维](docs/zh/deployment/operations.md)。

## 隐私

使用线上应用时，上传文件会发送到 Posit Connect Cloud 服务器，仅写入会话专属
临时目录。会话结束或实例重启后该目录会被删除。请勿上传敏感或未发表数据；
如需让数据留在本机，请在本地运行。详见[隐私](docs/zh/about/privacy.md)与
[安全策略](SECURITY.zh-CN.md)。

## 项目结构

```text
app.R                 # 生产环境 Shiny 入口
R/                    # 应用模块与纯函数
inst/app/www/         # 前端 JavaScript 与 CSS
inst/extdata/         # 内置示例树与后验表
tests/testthat/       # 单元、集成、冒烟与文档测试
docs/en/ docs/zh/     # 双语 Markdown 文档
dev/                  # 本地开发与 Connect Cloud 部署脚本
man/figures/          # README 截图与包文档资源
mkdocs.yml            # 文档站点配置
.github/workflows/    # R CMD check 与文档 CI
```

## 开发

```r
# 如未安装开发依赖，先安装
install.packages(c("pkgload", "testthat"))

pkgload::load_all()
testthat::test_local()
```

发布前运行 `R CMD check --no-manual`。本地预览文档站点：

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate   # Windows: .venv-docs\Scripts\activate
pip install -r docs/requirements.txt
mkdocs serve
```

完整流程见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md) 与
[文档维护](docs/zh/development/documentation.md)。

## 引用

```bibtex
@software{zeng2026mcmctreergui,
  author  = {Zeng, Zichao},
  title   = {{MCMCtreeR Bench}},
  version = {0.1.0},
  year    = {2026},
  url     = {https://github.com/ZengZichao/MCMCtreeR-Bench},
  note    = {R package version 0.1.0}
}

@article{puttick2019mcmctreer,
  author  = {Puttick, Mark N.},
  title   = {{MCMCtreeR}: functions to prepare {MCMCtree} analyses and
             visualize posterior ages on trees},
  journal = {Bioinformatics},
  year    = {2019},
  volume  = {35},
  number  = {24},
  pages   = {5321--5322},
  doi     = {10.1093/bioinformatics/btz554}
}
```

## 许可与致谢

MCMCtreeR Bench 采用 **GPL-2.0-or-later**，Copyright (C) 2026 Zichao Zeng。
原始 `MCMCtreeR` 包同样采用 GPL (>= 2)，版权归原作者所有。详见[许可](docs/zh/about/license.md)
与[致谢](docs/zh/about/credits.md)。

图形界面作者与维护者：**曾子超（Zichao Zeng）**，
<zengzichao@sjtu.edu.cn>，ORCID
[0000-0001-6553-970X](https://orcid.org/0000-0001-6553-970X)。

原始 `MCMCtreeR` 包：**Mark N. Puttick**（原包作者与维护者）；
**Pascal Title**（原 CRAN 1.1 包 contributor）。上游仓库与 commit：
<https://github.com/PuttickMacroevolution/MCMCtreeR> @
`2330e7a9916c3929513ee217d3854be993965f6b`。

MCMCtreeR Bench 是独立包装层。原包作者不对图形界面特有的错误负责。

## 支持

本项目是学术工具，按“尽力维护”原则提供，不承诺 SLA。可复现的问题请提交
GitHub Issue，并附上输入类型、节点编号、完整错误文本，以及问题能否用内置示例
复现。请勿附上敏感或未发表数据。安全问题请按
[SECURITY.zh-CN.md](SECURITY.zh-CN.md) 私下报告。另见
[贡献指南](CONTRIBUTING.zh-CN.md)与[行为准则](CODE_OF_CONDUCT.zh-CN.md)。
