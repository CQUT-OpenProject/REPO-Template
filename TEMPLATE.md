# 仓库使用说明

按以下步骤初始化新仓库，完成后删除本文件。

## 初始化步骤

1. 在 GitHub 通过本模板创建新仓库（不要勾选额外初始化 README 或 `.gitignore`）。
2. 按技术栈补充 `.gitignore`（如 Quartus、Gradle、Conda、Rust `/target/`、LaTeX 中间产物 `*.aux` / `*.log` / `*.synctex.gz`），保留需要入库的 PDF。
3. 填写 `README.md` 中的课程名、目录结构、实验索引与运行命令，删去不用的占位符与注释。
4. 放入实验内容后，删除 [`EXP/.gitkeep`](EXP/.gitkeep)、`README.md` 顶部的 `> [!TIP]` 提示块及本文件 `TEMPLATE.md`。
5. 排除明文密钥与本地私有配置（如 `local.properties`）；若保留 `AGENTS.md`，仅记录公开协作规范。

## 命名约定

| 仓库类型 | 命名格式 | 示例 |
| --- | --- | --- |
| 课程主仓库 | 课程中文名拼音首字母大写 | `JSJWL`、`SDXX`、`WLWTXJS` |
| 独立课设 / 工具仓库 | `<课程缩写>_<项目或工具名>` | `CZXT_Coldchain-Tracker`、`CZXT_ws63flash`、`WLWTXJS_xzg-rs` |

独立复用的工具或平台仓库建议通过 Git 子模块引入，`.gitmodules` 统一使用 HTTPS URL。

## 目录约定

按需创建目录，不要保留空目录：

- **`EXP/`**：日常实验，每项实验放在 `EXP_n/`（如 `EXP_1/`）；纯题库类课程可按原书小节或专题组织。
- **`EXP/EXP_n/report/`**：单次实验同时包含报告 PDF、截图、模板或源码时收进 `report/`；仅有一份 PDF 时可直接平铺。
- **`resources/`**：全课程共用的指导书、手册与教师原始资料。
- **`EXP/report(template)/`**：统一从 [`LaTeX-Template`](https://github.com/CQUT-OpenProject/LaTeX-Template) 的 `通用课程报告/` 获取，不在本模板仓库留副本。

### 独立课设与衍生工具归属

- 课程主仓库只放日常实验、共用资料与衍生工具引用（如 `WLWTXJS_xzg-rs`），**不保留 `CCP/`，也不提及课程设计**。
- 课程设计的任务书、选题、评分细则、报告模板与代码全部放在对应的 `<课程缩写>_<项目名>` 仓库（建议归入 `report/` 或 `docs/`）。
- 公开展示型课设仓库不提交含个人信息的成稿报告；草稿与成稿放在被忽略的本地目录（如 `.local/report/`）。

## 提交信息约定

每次提交聚焦一个逻辑变更，使用 Gitmoji 标题（`<表情符号> <简明中文摘要>`）：

- `✨ 添加实验一工程`
- `📝 添加实验一报告`
- `🔧 调整构建配置`
- `♻️ 整理目录结构`
- `🙈 更新 .gitignore`
