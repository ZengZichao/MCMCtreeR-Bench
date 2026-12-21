# MCMCtreeR Bench 文档

MCMCtreeR Bench 是基于 Shiny 的中英文双语、亮/暗主题应用，用于通过 `MCMCtreeR`
准备 MCMCtree 时间先验，并可视化时间标定系统发育树。版本 **0.1.0**。

- **线上应用：**
  <https://zengzichao-mcmctreer-bench.share.connect.posit.cloud/>
- **源码与问题反馈：**
  <https://github.com/ZengZichao/MCMCtreeR-Bench>
- **许可：** GPL-2.0-or-later

## 从哪里开始

| 我想…… | 从这里开始 |
| --- | --- |
| 安装并完成第一次分析 | [安装](user-guide/installation.md) 与 [快速开始](user-guide/quickstart.md) |
| 准备并核对 MCMCtree 先验 | [模块 A](user-guide/module-a.md)、[参数参考](reference/parameters.md) 与 [导出](user-guide/export.md) |
| 绘制时间标定树 | [模块 B](user-guide/module-b.md) 与 [故障排查](user-guide/troubleshooting.md) |
| 部署或运维线上应用 | [本地部署](deployment/local.md)、[Connect Cloud 部署](deployment/connect-cloud.md) 与 [运维](deployment/operations.md) |
| 贡献代码或维护文档 | [架构](development/architecture.md)、[测试](development/testing.md)、[贡献指南](development/contributing.md) 与 [文档维护](development/documentation.md) |

## 本应用做什么

本界面包装原始 `MCMCtreeR` 包，但不修改它。应用包含两个一级模块：

- **先验标定**：准备节点标定、估计分布参数，并导出可用于 MCMCtree 的 `.tre`
  文件。
- **时间树可视化**：从 MCMCtree、MrBayes、RevBayes 或 User 数据绘制
  phylogram、cladogram 与后验分布图。

应用不运行 MCMCtree/PAML，也不判断化石年龄在生物学上是否合理。线上使用受
[运维](deployment/operations.md)中列出的额度限制。

## 截图

| 模式 | 亮色 | 暗色 |
| --- | --- | --- |
| English | ![Light English](../assets/screenshot-light-en.png) | ![Dark English](../assets/screenshot-dark-en.png) |
| 中文 | ![Light Chinese](../assets/screenshot-light-zh.png) | ![Dark Chinese](../assets/screenshot-dark-zh.png) |

## 数据与隐私

上传文件在 Posit Connect Cloud 服务器的会话专属临时目录中处理，会话结束或实例
重启后会被删除。请勿上传敏感或未发表数据；如需让数据留在本机，请使用本地
安装。详情见[隐私](about/privacy.md)；漏洞报告方式见
[安全策略](https://github.com/ZengZichao/MCMCtreeR-Bench/blob/main/SECURITY.zh-CN.md)。

## 文档约定

中英文文档目录逐文件镜像，标题、代码围栏与内部链接由测试套件检查，站点使用
`mkdocs build --strict` 构建。页面地图、本地预览命令与发布检查见
[文档维护](development/documentation.md)。

## 许可与引用

本界面采用 GPL-2.0-or-later，版权归曾子超所有。原始 `MCMCtreeR` 包采用
GPL (>= 2)，作者为 Mark N. Puttick，Pascal Title 为 contributor。详见
[致谢](about/credits.md)、[许可](about/license.md) 与 [引用](about/citation.md)。

本文档对应版本 0.1.0。`DESCRIPTION` 中的版本号是唯一事实源；页脚在运行时读取
该值。
