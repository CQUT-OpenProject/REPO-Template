# <课程中文名>

> [!TIP]
> 这是一个课程仓库模板。使用本模板创建新仓库后，请先阅读 [`TEMPLATE.md`](TEMPLATE.md) 完成初始化，然后删除本提示块和 `TEMPLATE.md`。

> [!NOTE]
> - <可选：环境限制、非官方工具链、子模块初始化等关键提醒；无则删除此条>

## 目录结构

| 目录 | 说明 |
| --- | --- |
| [`EXP/`](EXP/) | 实验工程、代码与实验报告 |
<!-- 按需保留或删除以下行，不要创建空目录 -->
<!-- | [`EXP/report(template)/`](<EXP/report(template)/>) | LaTeX 实验报告模板（`template.tex`） | -->
<!-- | [`CCP/`](CCP/) | 综合课程设计资料与报告 | -->
<!-- | [`resources/`](resources/) | 课程共用指导书、手册与原始资料 | -->

## 实验索引

| 实验 | 主题 | 产物 |
| --- | --- | --- |
| [`EXP_1`](EXP/EXP_1/) | <实验一主题> | <源码 / 报告 PDF / 工程文件> |

## 环境与运行

<!-- 按课程实际工具链填写，例如编译、运行、烧录、Packet Tracer 打开方式或 Conda 环境配置 -->

```bash
# 示例命令
```

## 报告模板

<!-- 若本仓库放入了 report(template)/，保留下面说明并删除多余内容；否则可改为直接指向 LaTex-Template -->
LaTeX 报告模板统一维护在 [`CQUT-OpenProject/LaTex-Template`](https://github.com/CQUT-OpenProject/LaTex-Template) 的 `通用课程报告/` 目录。放入 `EXP/report(template)/` 或 `CCP/report(template)/` 后，在对应目录运行 `tectonic template.tex`（或配合 `.latexmkrc` 使用 `latexmk`）即可编译。
