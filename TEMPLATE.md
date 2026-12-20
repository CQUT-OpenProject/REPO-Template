# 使用说明（初始化后可删除本文件）

## 1. 仓库命名约定

- 普通课程仓库：使用课程中文名拼音首字母大写缩写，如 `JSJWL`、`SDXX`、`WLWTXJS`。
- 课程设计或配套独立工具仓库：使用 `<课程缩写>_<项目或工具名>`，如 `CZXT_Coldchain-Tracker`、`CZXT_ws63flash`、`WLWTXJS_xzg-rs`。
- 独立复用的工具/平台仓库建议用 Git 子模块引用（`.gitmodules` 统一使用 HTTPS URL）。

## 2. 目录约定（按需创建，不建空目录）

- `EXP/`：日常实验。每项实验放 `EXP_n/`（如 `EXP_1/`）；纯题库类课程可按原书小节或专题组织。
- `EXP/EXP_n/report/`：当单次实验同时包含报告 PDF、截图、模板或源码时建议收进 `report/`；仅有一份报告 PDF 时也可直接平铺。
- `CCP/`：综合课程设计 / 课程设计资料与报告。
- `resources/`：全课程共用的指导书、手册和教师原始资料。
- `report(template)/`：放在对应 `EXP/` 或 `CCP/` 下，不要在本模板仓库里复制一份副本——统一从 [`LaTex-Template`](https://github.com/CQUT-OpenProject/LaTex-Template) 的 `通用课程报告/` 获取，避免多处漂移。

## 3. 新仓库初始化清单

1. 在 GitHub 上通过本模板创建新仓库（不要勾选额外初始化 README / `.gitignore`）。
2. 按课程技术栈补充 `.gitignore`（如 Quartus、Gradle、Conda、Rust `/target/`、LaTeX 中间产物 `*.aux` / `*.log` / `*.synctex.gz` 等，注意不要忽略需要入库的 PDF）。
3. 填写 `README.md` 中的课程名、目录结构、实验索引与环境说明；不需要的可选段落和注释直接删掉。
4. 删除 `README.md` 顶部的 `> [!TIP]` 提示块、[`EXP/.gitkeep`](EXP/.gitkeep)（放入实际内容后）以及本文件 `TEMPLATE.md`。
5. 若本仓库仅存放实验或课程代码，避免将包含明文密钥或个人本地配置的文件（如 `local.properties`）提交入库；如使用 `AGENTS.md`，建议与组织内约定保持一致（仅公开协作规范才入库）。

## 4. 提交信息约定

每次提交尽量只包含一个逻辑变更，使用 Gitmoji 标题（`<表情符号> <简明中文摘要>`），例如：

- `✨ 添加实验一工程`
- `📝 添加实验一报告`
- `🔧 调整构建配置`
- `♻️ 整理目录结构`
- `🙈 更新 .gitignore`
