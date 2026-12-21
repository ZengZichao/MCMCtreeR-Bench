# 贡献指南

## 开发环境

安装固定的上游包与开发工具，然后从源码加载本包：

```r
install.packages(c("remotes", "pkgload", "testthat"))
remotes::install_github(
  "PuttickMacroevolution/MCMCtreeR@2330e7a9916c3929513ee217d3854be993965f6b",
  build_vignettes = FALSE
)
pkgload::load_all()
mcmctreer::run_app()
```

## 分支与合并请求

- 使用聚焦的分支。
- 描述用户可见的变化以及覆盖它的测试。
- 不要把 `MCMCtreeR` 源码复制进本仓库；使用固定的 `Remotes` 依赖。
- 如果上游缺陷需要界面规避，请记录并增加回归测试。

## 测试与检查

```r
pkgload::load_all()
testthat::test_local()
```

发布前运行 `R CMD check --no-manual`。Lint 结果仅供参考；正确性修复不应被风格
警告阻塞。

## 文档构建

文档站点使用 MkDocs Material 与 static-i18n 插件，工具链版本固定于
`docs/requirements.txt`：

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate   # Windows: .venv-docs\Scripts\activate
pip install -r docs/requirements.txt
mkdocs build --strict
```

本地预览可使用 `mkdocs serve`。合并请求以 `--strict` 构建站点，推送到 `main`
后自动部署到 GitHub Pages。页面地图、编辑约定与发布检查见
[文档维护](docs/zh/development/documentation.md)。

## 双语文档

在同一次合并请求中更新 `docs/en` 与 `docs/zh`。标题与代码围栏必须一致。安装
步骤、项目范围或文档入口发生变化时，同步更新 `README.md` 与
`README.zh-CN.md`。截图必须来自真实运行的应用，且不得包含本地路径、token 或
私有数据。

## 安全

不要提交 `.Renviron`、`~/.rsconnect`、部署 token 或上传数据。漏洞请按
[SECURITY.zh-CN.md](SECURITY.zh-CN.md) 私下报告。
