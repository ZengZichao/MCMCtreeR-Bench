# MCMCtreeR Bench

**A bilingual, light/dark-aware Shiny application for preparing MCMCtree time
priors with [MCMCtreeR](https://github.com/PuttickMacroevolution/MCMCtreeR) and
visualising time-calibrated phylogenies.**

[English](README.md) | [简体中文](README.zh-CN.md)

[![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)](CITATION.cff)
[![License](https://img.shields.io/badge/license-GPL--2.0--or--later-green.svg)](LICENSE)
[![R-CMD-check](https://github.com/ZengZichao/MCMCtreeR-Bench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ZengZichao/MCMCtreeR-Bench/actions/workflows/ci.yml)
[![Documentation](https://github.com/ZengZichao/MCMCtreeR-Bench/actions/workflows/docs.yml/badge.svg?branch=main)](https://zengzichao.github.io/MCMCtreeR-Bench/)

[Online application](https://zengzichao-mcmctreer-bench.share.connect.posit.cloud/) ·
[Documentation](https://zengzichao.github.io/MCMCtreeR-Bench/) ·
[中文文档](https://zengzichao.github.io/MCMCtreeR-Bench/zh/) ·
[Issue tracker](https://github.com/ZengZichao/MCMCtreeR-Bench/issues)

MCMCtreeR Bench is an independent wrapper around the original `MCMCtreeR`
package. It does not modify the upstream package and does not replace MCMCtree
or PAML. Version **0.1.0**.

## Contents

- [Highlights](#highlights)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- [Documentation](#documentation)
- [Scope and limits](#scope-and-limits)
- [Privacy](#privacy)
- [Project structure](#project-structure)
- [Development](#development)
- [Citation](#citation)
- [License and credits](#license-and-credits)
- [Support](#support)

## Highlights

- **Prepare priors without R code.** Upload a tree, click calibration nodes,
  enter fossil age bounds, choose `cauchy`, `skewT`, `skewNormal`, `gamma`,
  `bound`, `upper` or `fixed`, and export a MCMCtree-ready `.tre` file.
- **Inspect the calibration scope.** Every selected node shows its descendant
  tips, so you can check that a fossil calibration covers the intended clade.
- **Visualise a time tree.** Import MCMCtree, MrBayes, RevBayes or User data and
  draw phylograms, cladograms or posterior distribution plots with geological
  time scales. Export PDF, PNG or SVG.
- **Check results before downloading.** A staleness guard disables export when
  inputs change, and the `.tre` text is shown in a copyable preview block.

## Screenshots

| Mode | Light | Dark |
| --- | --- | --- |
| English | ![Light English](man/figures/screenshot-light-en.png) | ![Dark English](man/figures/screenshot-dark-en.png) |
| 中文 | ![Light Chinese](man/figures/screenshot-light-zh.png) | ![Dark Chinese](man/figures/screenshot-dark-zh.png) |

<details>
<summary>More screenshots: calibration table, time tree and export panel</summary>

| View | Light EN | Dark EN | Light 中文 | Dark 中文 |
| --- | --- | --- | --- | --- |
| Calibration table | ![Light English calibration](man/figures/screenshot-calibration-light-en.png) | ![Dark English calibration](man/figures/screenshot-calibration-dark-en.png) | ![Light Chinese calibration](man/figures/screenshot-calibration-light-zh.png) | ![Dark Chinese calibration](man/figures/screenshot-calibration-dark-zh.png) |
| Time tree | ![Light English time tree](man/figures/screenshot-timeline-light-en.png) | ![Dark English time tree](man/figures/screenshot-timeline-dark-en.png) | ![Light Chinese time tree](man/figures/screenshot-timeline-light-zh.png) | ![Dark Chinese time tree](man/figures/screenshot-timeline-dark-zh.png) |
| Export panel | ![Light English export](man/figures/screenshot-export-light-en.png) | ![Dark English export](man/figures/screenshot-export-dark-en.png) | ![Light Chinese export](man/figures/screenshot-export-light-zh.png) | ![Dark Chinese export](man/figures/screenshot-export-dark-zh.png) |

</details>

## Quick start

### Online

1. Open <https://zengzichao-mcmctreer-bench.share.connect.posit.cloud/>.
2. In **Priors**, load the bundled example or your own tree.
3. Select internal nodes, complete the calibration table, run the estimation,
   and download the `.tre` file.
4. In **Time tree**, load a data source, adjust the plot settings, and download
   the figure.

Download your files before closing the page: the server does not keep results
between sessions.

### Local

Requirements: R 4.1 or newer and internet access for the first installation.

```r
# 1) Install remotes once if needed
install.packages("remotes")

# 2) Upstream dependency, pinned to a reproducible commit
remotes::install_github(
  "PuttickMacroevolution/MCMCtreeR@2330e7a9916c3929513ee217d3854be993965f6b",
  build_vignettes = FALSE
)

# 3) MCMCtreeR Bench
remotes::install_github("ZengZichao/MCMCtreeR-Bench")
mcmctreer::run_app()
```

For a source checkout, install `pkgload` if needed, run `pkgload::load_all()`,
then call `mcmctreer::run_app()`.

Do **not** use `install.packages("MCMCtreeR")`: the package was archived on CRAN
and that command will fail. See the [installation guide](docs/en/user-guide/installation.md)
for `renv::restore()`, dependency notes and troubleshooting.

## Documentation

The documentation site is published in [English](https://zengzichao.github.io/MCMCtreeR-Bench/)
and [中文](https://zengzichao.github.io/MCMCtreeR-Bench/zh/). Its Markdown sources
live under [`docs/en`](docs/en/index.md) and [`docs/zh`](docs/zh/index.md).

| Area | English | 中文 |
| --- | --- | --- |
| User guide | [Installation](docs/en/user-guide/installation.md) · [Quick start](docs/en/user-guide/quickstart.md) · [Module A](docs/en/user-guide/module-a.md) · [Module B](docs/en/user-guide/module-b.md) · [Export](docs/en/user-guide/export.md) · [Troubleshooting](docs/en/user-guide/troubleshooting.md) | [安装](docs/zh/user-guide/installation.md) · [快速开始](docs/zh/user-guide/quickstart.md) · [模块 A](docs/zh/user-guide/module-a.md) · [模块 B](docs/zh/user-guide/module-b.md) · [导出](docs/zh/user-guide/export.md) · [故障排查](docs/zh/user-guide/troubleshooting.md) |
| Reference | [Parameters](docs/en/reference/parameters.md) · [FAQ](docs/en/reference/faq.md) · [Glossary](docs/en/reference/glossary.md) | [参数参考](docs/zh/reference/parameters.md) · [常见问题](docs/zh/reference/faq.md) · [术语表](docs/zh/reference/glossary.md) |
| Deployment | [Local](docs/en/deployment/local.md) · [Connect Cloud](docs/en/deployment/connect-cloud.md) · [Operations](docs/en/deployment/operations.md) | [本地部署](docs/zh/deployment/local.md) · [Connect Cloud 部署](docs/zh/deployment/connect-cloud.md) · [运维](docs/zh/deployment/operations.md) |
| Development | [Architecture](docs/en/development/architecture.md) · [Testing](docs/en/development/testing.md) · [Contributing](docs/en/development/contributing.md) · [Documentation system](docs/en/development/documentation.md) | [架构](docs/zh/development/architecture.md) · [测试](docs/zh/development/testing.md) · [贡献指南](docs/zh/development/contributing.md) · [文档维护](docs/zh/development/documentation.md) |
| About | [Credits](docs/en/about/credits.md) · [License](docs/en/about/license.md) · [Privacy](docs/en/about/privacy.md) · [Citation](docs/en/about/citation.md) | [致谢](docs/zh/about/credits.md) · [许可](docs/zh/about/license.md) · [隐私](docs/zh/about/privacy.md) · [引用](docs/zh/about/citation.md) |

## Scope and limits

MCMCtreeR Bench prepares inputs and figures. It does **not** run MCMCtree/PAML
or judge whether fossil ages are biologically plausible.

- **Priors:** `cauchy`, `skewT`, `skewNormal`, `gamma`, `bound`, `upper` and
  `fixed`, exported as MCMCtree `.tre` text.
- **Time-tree inputs:** MCMCtree/FigTree, MrBayes, RevBayes and User data.
- **Hosted limits:** 50 MB upload, 3,000 tips and 6,000 nodes per tree, and
  200,000 posterior rows. Large posteriors default to manual redraw.
- **No accounts or persistent storage.** Download outputs before closing the
  page. Full limits are listed in [Operations](docs/en/deployment/operations.md).

## Privacy

When you use the online application, uploaded files are sent to the Posit
Connect Cloud server and written only to a session-specific temporary directory.
That directory is deleted when the session ends or the instance restarts. Do not
upload sensitive or unpublished data; run the application locally if you need to
keep data on your own machine. See [Privacy](docs/en/about/privacy.md) and
[Security Policy](SECURITY.md).

## Project structure

```text
app.R                 # Production Shiny entry point
R/                    # Application modules and pure helpers
inst/app/www/         # Front-end JavaScript and CSS
inst/extdata/         # Bundled example tree and posterior table
tests/testthat/       # Unit, integration, smoke and documentation tests
docs/en/ docs/zh/     # Bilingual Markdown documentation
dev/                  # Local development and Connect Cloud deployment scripts
man/figures/          # README screenshots and package documentation assets
mkdocs.yml            # Documentation site configuration
.github/workflows/    # R CMD check and documentation CI
```

## Development

```r
# Install development dependencies if needed
install.packages(c("pkgload", "testthat"))

pkgload::load_all()
testthat::test_local()
```

Run `R CMD check --no-manual` before a release. To preview the documentation
site locally:

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate   # Windows: .venv-docs\Scripts\activate
pip install -r docs/requirements.txt
mkdocs serve
```

See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[documentation system guide](docs/en/development/documentation.md) for the full
contribution and documentation workflow.

## Citation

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

## License and credits

MCMCtreeR Bench is licensed under **GPL-2.0-or-later**. Copyright (C) 2026
Zichao Zeng. The original `MCMCtreeR` package is also GPL (>= 2) and remains
the copyright of its original authors. See [License](docs/en/about/license.md)
and [Credits](docs/en/about/credits.md).

GUI author and maintainer: **Zichao Zeng** (曾子超),
<zengzichao@sjtu.edu.cn>, ORCID
[0000-0001-6553-970X](https://orcid.org/0000-0001-6553-970X).

Original `MCMCtreeR` package: **Mark N. Puttick** (author and maintainer);
**Pascal Title** (contributor to the original CRAN 1.1 package). Upstream
repository and commit: <https://github.com/PuttickMacroevolution/MCMCtreeR> @
`2330e7a9916c3929513ee217d3854be993965f6b`.

MCMCtreeR Bench is an independent wrapper. The original authors are not
responsible for GUI-specific errors.

## Support

This is an academic tool maintained on a best-effort basis, without an SLA.
Please open a GitHub issue for reproducible bugs and include input type, node
numbers, error text and whether the bundled example reproduces the problem. Do
not include sensitive or unpublished data. Report security issues privately as
described in [SECURITY.md](SECURITY.md). See also
[CONTRIBUTING.md](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md).
