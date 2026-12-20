# CHRITH3/project-template

个人通用项目 **GitHub Template Repository（模板仓库）**，内置中文 Issue 模板与 GitHub Issue 使用指南，支持一键创建 **Private（私有）** 或 **Public（公开）** 新仓库。

## 快速开始

### 方式 A：网页端创建
1. 打开本仓库页面，点击右上角绿色的 **Use this template → Create a new repository**。
2. 填写新仓库名称，按需选择 **Private** 或 **Public**，点击 **Create repository**。
3. 新仓库会自动带齐 `.github/ISSUE_TEMPLATE/` 和 `docs/GITHUB_ISSUE_GUIDE.md`，把本 `README.md` 替换成你新项目的介绍即可。

### 方式 B：命令行创建（需安装并登录 `gh` CLI）
```powershell
gh repo create <新仓库名> --template CHRITH3/project-template --private
```
需要公开仓库时把 `--private` 改为 `--public`。

## 详细使用说明

请参阅 [docs/GITHUB_ISSUE_GUIDE.md](./docs/GITHUB_ISSUE_GUIDE.md)，包含模板仓库与 `CHRITH3/.github` 的分工、已有项目复用方式、创建 Issue 时各选项说明、Commit 自动关单技巧以及隐私安全提醒。

## 目录结构

```text
.
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug.md       # 问题反馈 / Bug 模板（label: bug）
│       ├── feature.md   # 功能需求 / 优化模板（label: enhancement）
│       └── config.yml   # 保留空白 Issue 入口
├── docs/
│   └── GITHUB_ISSUE_GUIDE.md  # GitHub Issue 与模板使用指南
└── README.md
```
