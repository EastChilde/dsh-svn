# Changelog

## 0.2.0 — 2026-12-23

适配 DSH 0.3.0-rc.4 的版本。

### 兼容性

- `package.json` 声明 `engines.dsh: "^0.3.0-rc.4"`，基于当前运行的 DSH 0.3.0-rc.4 验证
- 修复 Agent 工具在 DSH 0.3 中注册失败（`svn_*` 工具此前不出现）：
  - link / junction 安装的插件通过 `DSH_INSTALL_DIR` 或 Electron `resourcesPath` 解析安装目录中的 `@deepseek-ai/dsh-tools`
  - 使用真正的 `defineTool`，并按 value DSL 保留 `output.schema` 属性上的 `required: true`
- WebServer 路由显式声明 `auth: 'required'`，客户端 fetch 显式使用同源凭据，适配 DSH 0.3 默认认证
- 客户端只使用 React 19 仍保留的 API（无 `ReactDOM.render` 等）
- 插件展示元数据：新增 `locale/en.json`、`locale/zh.json` 和 `icon.svg`，Plugin Manager 可读取标题、描述与图标

### 新功能

- 历史提交详情新增「更新到此版本」：确认后把工作副本更新到选中的历史 revision
- 侧栏显示插件版本（v0.2.0）

### 修复（来自 0.1.x 迭代）

- 内置目录浏览器：逐级选目录、标记 `.svn`、一键选用、筛选、隐藏目录开关、记住上次目录
- 目录选择器布局与浅色主题对比度优化
- Windows 中文路径的 diff / blame / 提交适配

## 0.1.0

- 初始版本：更改、历史、差异、blame、更新 / 提交 / 还原 / 解决冲突、5 个只读 Agent 工具、目录浏览器
