# GitHub Issue 与项目模板使用指南

这份文档说明如何在新项目与老项目中复用这套中文 Issue 模板，以及日常一个人开发时如何最省心地使用 GitHub Issue 管理需求和 Bug。

---

## 1. 如何使用本模板仓库创建新项目

本仓库已开启 **Template Repository** 特性，创建新项目时直接基于它生成即可（同时支持 **Private** 与 **Public**）。

### 网页端
1. 打开 https://github.com/CHRITH3/project-template ，点击右上角 **Use this template → Create a new repository**。
2. 输入仓库名，选择可见性（涉及个人数据或隐私的项目务必选 **Private**），点击 **Create repository**。
3. 克隆到本地后，将根目录 `README.md` 改写为新项目说明即可；`docs/GITHUB_ISSUE_GUIDE.md` 可按需保留或删除。

### 命令行（GitHub CLI）
```powershell
# 创建私有新项目
gh repo create <新仓库名> --template CHRITH3/project-template --private

# 创建公开新项目
gh repo create <新仓库名> --template CHRITH3/project-template --public
```
如果当前网络访问 GitHub 需要本机代理，可先设置环境变量：
```powershell
$env:HTTP_PROXY='http://127.0.0.1:7897'
$env:HTTPS_PROXY='http://127.0.0.1:7897'
```

---

## 2. 与 `CHRITH3/.github` 全局默认仓库的分工

| 仓库 | 可见性 | 适用范围 | 使用方式 |
| --- | --- | --- | --- |
| [`CHRITH3/.github`](https://github.com/CHRITH3/.github) | Public | 仅 **Public** 仓库（未自带本地模板时） | GitHub 自动继承，无需任何操作 |
| [`CHRITH3/project-template`](https://github.com/CHRITH3/project-template) | Public（Template） | 新建 **Private** 或 **Public** 仓库 | 点击 **Use this template** 或用 `gh repo create --template` |

- **原因**：GitHub 官方限制账号级 `.github` 默认模板**不会**应用到 Private 仓库。
- **优先级**：只要某个仓库自己的 `.github/ISSUE_TEMPLATE/` 目录里存在模板，就会覆盖账号级默认模板。

---

## 3. 已有老项目如何复用模板

如果是已经建好的仓库（尤其是 Private 仓库），直接把本仓库的 `.github/ISSUE_TEMPLATE/` 整个文件夹（共 3 个文件）复制到目标仓库根目录对应的 `.github/ISSUE_TEMPLATE/` 下，提交并推送到**默认分支**即可生效：

- `.github/ISSUE_TEMPLATE/feature.md`
- `.github/ISSUE_TEMPLATE/bug.md`
- `.github/ISSUE_TEMPLATE/config.yml`

> 提示：模板里预设了 `labels: enhancement` 和 `labels: bug`。GitHub 新建仓库默认自带这两个标签；若某个仓库删除了同名标签，创建 Issue 时只是不会自动挂标签，不会报错。

---

## 4. 新建 Issue 时各选项说明

在 GitHub 新版创建 Issue 界面底部可以看到这些属性（**全部为可选项**）：

### `Status`（当前进度状态）
- **Draft（草稿）**：想法还没整理完，先存起来。
- **Backlog（需求池 / 待定）**：已记下来，但暂时不急着做，先排队。
- **Todo（待办）**：近期确认要动手处理。
- **In progress（进行中）**：正在开发修改中。
- **In review（待验收 / 审核中）**：改完代码，等待自己测试验证或合并 PR。

### 其他属性
- **Label（标签）**：用于分类筛选。使用模板会自动带上 `enhancement`（需求）或 `bug`（缺陷）。
- **Assignee（负责人）**：指定谁负责。个人项目留空或选自己即可。
- **Issue type（类型）**：GitHub 官方结构化类型（如 `Bug` / `Feature` / `Task`），与 Label 略有重叠，个人项目可不填。
- **Project（项目看板）**：将 Issue 加入可视化看板视图；未建看板时留空。
- **Milestone（里程碑）**：把一批 Issue 归到同一阶段目标或版本号（如 `v1.2`）下看进度；初期任务少时留空。
- **Create more（勾选框）**：勾选后提交当前 Issue 会保留弹窗，方便一口气连续录入多条想法。

### 个人开发极简推荐流
**写标题和内容 → 确认 `Label` → `Status` 选 `Backlog`（以后做）或 `Todo`（马上做）→ 创建。** 其他字段等 Issue 多了再按需使用。

---

## 5. 用 Commit 自动关联与关闭 Issue

在 Git 提交信息（commit message）里写上关键字和 Issue 编号，推送到仓库的**默认分支**后，GitHub 会自动联动：

- **自动关闭 Issue**：`Closes #1`、`Fixes #1`、`Resolves #1`
  ```powershell
  git commit -m "feat: 支持导入配置校验 (Closes #1)"
  ```
- **仅关联、不关闭**（适合一个需求分多次提交时使用）：`Ref #1` 或直接写 `#1`
  ```powershell
  git commit -m "refactor: 拆分解析辅助函数 (Ref #1)"
  ```
- **常用提交前缀参考**：
  - `feat:` 新功能
  - `fix:` 修复 Bug
  - `docs:` 文档改动
  - `refactor:` 代码重构（不改外部行为）
  - `chore:` 构建、配置或模板等杂项

> **生效前提**：自动关单只在推送到仓库的**默认分支**（例如 `main`）时触发。

---

## 6. 隐私与安全提醒

- 提 Issue 时**不要**粘贴 `.env` 内容、API Key、密码、Cookie、令牌或真实账单/个人敏感数据原文。
- 如果项目代码或业务规则包含个人信息，请务必把对应仓库设为 **Private**。
- 在公开模板仓库或 `.github` 仓库中，也不要提交任何与具体私有项目相关的真实隐私信息。
