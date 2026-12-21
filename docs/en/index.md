# MCMCtreeR Bench documentation

MCMCtreeR Bench is a bilingual, light/dark-aware Shiny application for preparing
MCMCtree time priors with `MCMCtreeR` and visualising time-calibrated
phylogenies. Version **0.1.0**.

- **Online application:**
  <https://zengzichao-mcmctreer-bench.share.connect.posit.cloud/>
- **Source code and issues:**
  <https://github.com/ZengZichao/MCMCtreeR-Bench>
- **License:** GPL-2.0-or-later

## Start here

| I want to... | Start with |
| --- | --- |
| Install and run a first analysis | [Installation](user-guide/installation.md) and [Quick start](user-guide/quickstart.md) |
| Prepare and validate MCMCtree priors | [Module A](user-guide/module-a.md), [Parameter reference](reference/parameters.md) and [Export](user-guide/export.md) |
| Plot a time-calibrated tree | [Module B](user-guide/module-b.md) and [Troubleshooting](user-guide/troubleshooting.md) |
| Deploy or operate the hosted application | [Local deployment](deployment/local.md), [Connect Cloud](deployment/connect-cloud.md) and [Operations](deployment/operations.md) |
| Contribute or maintain documentation | [Architecture](development/architecture.md), [Testing](development/testing.md), [Contributing](development/contributing.md) and [Documentation system](development/documentation.md) |

## What the application does

The GUI wraps the original `MCMCtreeR` package without modifying it. It has two
first-class modules:

- **Priors** prepares node calibrations, estimates distribution parameters, and
  exports a MCMCtree-ready `.tre` file.
- **Time tree** draws phylograms, cladograms and posterior distribution plots
  from MCMCtree, MrBayes, RevBayes or User data.

The application does not run MCMCtree/PAML and does not judge whether fossil
ages are biologically plausible. Hosted use is subject to the quotas listed
under [Operations](deployment/operations.md).

## Screenshots

| Mode | Light | Dark |
| --- | --- | --- |
| English | ![Light English](../assets/screenshot-light-en.png) | ![Dark English](../assets/screenshot-dark-en.png) |
| Chinese | ![Light Chinese](../assets/screenshot-light-zh.png) | ![Dark Chinese](../assets/screenshot-dark-zh.png) |

## Data and privacy

Uploaded files are processed in a session-specific temporary directory on the
Posit Connect Cloud server and deleted when the session ends or the instance
restarts. Do not upload sensitive or unpublished data; use the local
installation when data must remain on your machine. Read
[Privacy](about/privacy.md) for details and the
[Security Policy](https://github.com/ZengZichao/MCMCtreeR-Bench/blob/main/SECURITY.md)
for vulnerability reporting.

## Documentation conventions

The English and Chinese documentation trees mirror each other file for file.
Headings, code fences and internal links are checked by the test suite, and the
site is built with `mkdocs build --strict`. See
[Documentation system](development/documentation.md) for the page map, local
preview commands and release checks.

## License and citation

MCMCtreeR Bench is GPL-2.0-or-later, copyright (C) 2026 Zichao Zeng. The original
`MCMCtreeR` package is GPL (>= 2) by Mark N. Puttick, with Pascal Title as a
contributor. See [Credits](about/credits.md), [License](about/license.md) and
[Citation](about/citation.md).

This documentation describes version 0.1.0. The version in `DESCRIPTION` is the
single source of truth; the footer reads it at runtime.
