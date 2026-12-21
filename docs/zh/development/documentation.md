# 文档维护

本页说明文档体系如何组织、构建与维护。

## 文档地图

| 区域 | 位置 | 读者 |
| --- | --- | --- |
| 用户指南 | `docs/en/user-guide/`、`docs/zh/user-guide/` | 准备先验与绘制时间树的用户 |
| 参考 | `docs/en/reference/`、`docs/zh/reference/` | 查询参数、数据格式与术语的用户 |
| 部署 | `docs/en/deployment/`、`docs/zh/deployment/` | 维护本地或线上部署的维护者 |
| 开发 | `docs/en/development/`、`docs/zh/development/` | 修改代码、测试或文档的贡献者 |
| 关于 | `docs/en/about/`、`docs/zh/about/` | 需要引用、致谢、许可与隐私信息的读者 |
| 仓库入口文件 | `README*.md`、`CONTRIBUTING*`、`SECURITY*`、`CODE_OF_CONDUCT*` | GitHub 访客与贡献者 |

## 事实源

- **版本号：** `DESCRIPTION`（`Version`）。`CITATION.cff`、`inst/CITATION`、
  `README.md`、`README.zh-CN.md` 与双语文档首页与之保持一致。
- **运行期元数据：** `R/fct_meta.R`（`GUI_META`、`UPSTREAM`）与包 DESCRIPTION。
- **依赖：** `DESCRIPTION` 与 `renv.lock`；`Remotes` 与 `manifest.json` 必须固定到
  同一个 `MCMCtreeR` commit。
- **站点配置：** `mkdocs.yml` 定义导航、语言与发布地址；`docs/requirements.txt`
  固定构建工具链版本。
- **生成产物：** `site/` 由 MkDocs 生成，不得提交到仓库。

已有页面之间优先使用链接，不重复维护规则或参数表。事实发生变化时，先修改事实源，
再同步所有镜像引用。

## 双语一致性

- `docs/en` 与 `docs/zh` 逐文件镜像。
- 一级、二级标题数量与代码围栏必须一致。
- `tests/testthat/test-docs_parity.R` 还检查 Markdown 内部链接，并拒绝未完成的
  占位文本或草稿标记。
- 各页术语保持一致；新增术语写入术语表。
- 代码、URL 与技术标识符在两种语言中必须指向同一目标。

## 本地预览

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate   # Windows: .venv-docs\Scripts\activate
pip install -r docs/requirements.txt
mkdocs serve
```

`mkdocs serve` 会输出本地预览地址。提交前运行与 CI 相同的严格构建：

```bash
mkdocs build --strict
```

构建输出到 `site/`，该目录已被 Git 忽略。

## 编辑约定

- `docs/` 内部页面使用相对 `.md` 链接；外部站点与 `docs/` 之外的仓库文件使用
  绝对 URL。
- 代码块尽可能标注语言；资源与页面文件名使用 ASCII。
- 每页只保留一个一级标题；二级、三级标题保持简洁；正文在可行时按约 80 字符
  换行。
- 同一次修改中同步更新 `docs/en` 与 `docs/zh`。
- 范围、安装步骤或文档入口发生变化时，同步更新 `README.md` 与
  `README.zh-CN.md`。
- 截图必须来自真实运行的应用，使用示例数据，并移除本地路径、token 与私有数据。
- 不保留占位文本、未解析链接或未审阅草稿。

## 发布

`.github/workflows/docs.yml` 会在每个合并请求与每次推送到 `main` 时执行
`mkdocs build --strict`。`main` 构建成功后会部署到 GitHub Pages，地址由
`mkdocs.yml` 中的 `site_url` 指定。工作流会安装 `docs/requirements.txt` 中固定的
依赖版本。

首次配置时，请在仓库的 Settings → Pages 中把发布源设为 **GitHub Actions**，
部署任务才能发布站点。

## 发布检查清单

- [ ] `DESCRIPTION`、`CITATION.cff`、`inst/CITATION`、两份 README 与两个文档首页
      中的版本号一致。
- [ ] `testthat::test_local()` 与 `R CMD check --no-manual` 通过。
- [ ] `mkdocs build --strict` 通过，内部链接可解析。
- [ ] `renv.lock`、`manifest.json` 与 DESCRIPTION 固定到同一上游 commit。
- [ ] 截图与界面标签和当前版本一致。
