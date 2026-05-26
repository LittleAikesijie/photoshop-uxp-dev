# 贡献指南

感谢你对这份 Photoshop UXP 开发指南的关注！无论是指出 typo、添加新的 `batchPlay` 配方，还是记录一个来之不易的坑点 —— 所有贡献都受欢迎。

## 如何贡献

1. **Fork** 本仓库
2. **创建分支** (`git checkout -b feat/add-recipe`)
3. **修改** `photoshop-uxp-dev.skill.md`
4. **提交** — 写清变更内容和原因
5. **Push** 并创建 Pull Request

## 准则

- **准确性优先** — 添加的任何代码片段或 API 用法都需要经过验证。UXP API 在不同 Photoshop 版本间有差异，请注明最低版本
- **言简意赅** — 优先使用简短的要点而非长篇描述。开发者通常是在调试间隙阅读的
- **保持结构** — 遵循现有的章节层级。新的 batchPlay 命令放在命令参考表；新坑点放在第 5 节
- **交代背景** — 记录修复时，解释**为什么**能解决（而不仅是**怎么做**），这能帮助读者将模式应用到自己的问题上
- **拒绝 AI 内容** — 这份技能来自真实的开发经验，投稿应来自实际的 UXP 工作

## 特别欢迎的内容

- 新的 `batchPlay` Action Descriptor 模式
- UXP v7 / manifestVersion 6 的差异
- Spectrum UXP 组件的使用模式
- 外部服务集成方案
- 性能优化技巧
- CI/CD 插件分发工作流

## 格式说明

技能文件是 Markdown 格式，后缀为 `.skill.md`，会被 Claude AI 作为系统提示加载：

- 代码块使用 ` ```javascript ` 或 ` ```json ` 围栏
- 参考数据使用表格
- 重要提示使用 `>` 引用块
- 引用外部 API 时附上 Adobe 官方文档链接

---

*每一份 PR 都在让 UXP 开发变得更容易一些。感谢你的贡献。*
