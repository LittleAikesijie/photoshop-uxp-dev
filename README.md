<div align="center">

# 🎨 Photoshop UXP Plugin Dev

**Adobe Photoshop UXP 插件开发完全指南 — 从脚手架到 batchPlay 精通**

[![Skill](https://img.shields.io/badge/Claude-Skill-7C3AED?logo=anthropic&style=flat-square)](https://claude.ai)
[![Adobe UXP](https://img.shields.io/badge/Adobe-UXP-FF0000?logo=adobe&style=flat-square)](https://developer.adobe.com/photoshop/uxp/)
[![License](https://img.shields.io/badge/License-MIT-3DA639?style=flat-square)](/LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](/CONTRIBUTING.md)

</div>

---

## 📖 概述

这是一个 **Claude AI 技能文件**，封装了 Adobe Photoshop UXP 插件开发的深度实战知识。它兼具两种身份：

- **🤖 交互式开发助手** — 加载到 Claude Code 中，获得即时的 UXP 开发专家指导
- **📚 完整技术参考** — 涵盖核心 API、manifest 配置、Spectrum UI、`batchPlay` 配方、调试技巧及常见坑点

---

## 🚀 快速开始

### 作为 Claude Skill 使用

```bash
git clone https://github.com/aikesijie/photoshop-uxp-dev.git

# 在 Claude Code 中加载技能
/claude photoshop-uxp-dev.skill.md
```

加载后，Claude 将拥有完整的 UXP 开发上下文，涵盖项目结构、API 模式、UI 开发、打包部署等全流程知识。

### 作为文档参考

直接浏览 [photoshop-uxp-dev.skill.md](./photoshop-uxp-dev.skill.md) 或阅读下方概要导航。

---

## 📋 内容导航

| # | 章节 | 核心内容 |
|---|------|---------|
| 1 | [项目初始化](#-项目初始化) | 环境要求、项目结构、脚手架 |
| 2 | [manifest.json 配置](#-manifestjson-配置) | 权限声明、入口点、图标、特性开关 |
| 3 | [核心 API](#-核心-api) | batchPlay、executeAsModal、DOM API、错误处理 |
| 4 | [用户界面](#-用户界面) | Spectrum UXP 组件、React JSX、CSS 限制 |
| 5 | [数据持久化](#-数据持久化) | pluginStorage、secureStorage、localFileSystem |
| 6 | [batchPlay 命令参考](#-batchplay-命令参考) | 常用操作、Action Descriptor 快速映射 |
| 7 | [构建部署](#-构建部署) | 开发模式、生产构建、ccx 打包 |
| 8 | [端到端示例](#-端到端示例) | 完整流程：加载→处理→导出 |

---

## 🏗 项目初始化

```bash
# 使用 Adobe 官方模板创建项目
npx @adobe/uxp-plugin-creator@latest
```

```
my-plugin/
├── manifest.json          # 插件配置
├── src/
│   ├── index.html         # 入口 HTML
│   ├── index.js           # 主逻辑
│   └── *.js               # 模块文件
├── webpack.config.js
└── package.json
```

---

## ⚙️ manifest.json 配置

```json
{
  "id": "com.example.my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "main": "index.html",
  "host": { "app": "PS", "minVersion": "23.0" },
  "manifestVersion": 5,
  "featureFlags": { "enableSWCSupport": true },
  "requiredPermissions": {
    "localFileSystem": "fullAccess",
    "clipboard": "readAndWrite",
    "network": { "domains": "all" }
  }
}
```

| 版本 | 说明 |
|------|------|
| `manifestVersion: 4` | 旧版 UXP v5 |
| `manifestVersion: 5` | UXP v6 标准版 ✅ |
| `manifestVersion: 6` | UXP v7（需对应主机版本） |

> 完整字段说明（权限级别、入口点图标、特性开关等）详见技能文件 [第 2 章](./photoshop-uxp-dev.skill.md#2-manifestjson-配置)。

---

## 🔧 核心 API

### batchPlay — Photoshop 操作底层 API

```javascript
const batchPlay = require("photoshop").action.batchPlay;

const result = await batchPlay([{
  _obj: "get",
  _target: [{ _ref: "layer", _enum: "ordinal", _value: "targetEnum" }]
}], { modalBehavior: "execute" });
```

### executeAsModal — 安全的修改上下文

```javascript
const core = require("photoshop").core;

await core.executeAsModal(async (context) => {
  await batchPlay([...], { modalBehavior: "execute" });
}, { commandName: "我的命令" });
```

> **原则**：任何修改文档状态的 batchPlay 调用都应包装在 `executeAsModal` 中，以获得 undo 合并、UI 阻塞和清晰的错误报告。

### 错误处理

```javascript
// batchPlay 返回数组，需手动检查 error 字段
const results = await batchPlay([...], { modalBehavior: "execute" });
for (const res of results) {
  if (res.error) console.warn("操作失败:", res.error);
}

// executeAsModal 中的异常会传播到外层
await core.executeAsModal(async () => { ... }, { commandName: "操作" })
  .catch(err => console.error("操作被取消:", err.message));
```

---

## 🎨 用户界面

### Spectrum UXP 组件

UXP 内置了 Adobe Spectrum 设计系统的 Web Component，可直接在 HTML 中使用：

```html
<sp-button variant="cta" onclick="handleClick()">执行</sp-button>
<sp-textfield placeholder="输入名称" id="nameField"></sp-textfield>
<sp-dropdown id="modeSelect">
  <sp-menu>
    <sp-menu-item value="auto">自动</sp-menu-item>
    <sp-menu-item value="manual">手动</sp-menu-item>
  </sp-menu>
</sp-dropdown>
<sp-checkbox>启用</sp-checkbox>
<sp-slider min="0" max="100" value="50"></sp-slider>
```

### CSS 限制

UXP WebView 基于旧版 Chromium：

| 特性 | 支持情况 |
|------|---------|
| CSS Grid | ❌ 不支持 |
| `position: sticky` | ❌ 不支持 |
| `:has()` 选择器 | ❌ 不支持 |
| Flexbox | ✅ 推荐用于布局 |
| Spectrum 内置样式 | ✅ 优先使用 |

### React JSX 支持

通过 `@swc-uxp-wrappers` 使用 React，需在 manifest 中启用 `enableSWCSupport`。

---

## 💾 数据持久化

```javascript
const storage = require("uxp").storage;

// 持久化键值存储
const pluginStorage = storage.localFileSystem.getDataStorage();
await pluginStorage.setItem("key", JSON.stringify({ theme: "dark" }));
const data = JSON.parse(await pluginStorage.getItem("key"));
await pluginStorage.removeItem("key");

// 加密存储（适合令牌/凭证）
const secureStorage = storage.localFileSystem.getSecureStorage();
await secureStorage.setItem("token", "encrypted-value");
```

---

## 📋 batchPlay 命令参考

| 操作 | _obj 值 | 说明 |
|-----|---------|------|
| 读取 | `"get"` | 读取数据 |
| 设置 | `"set"` | 修改属性 |
| 创建 | `"make"` | 新建对象 |
| 删除 | `"delete"` | 删除对象 |
| 复制图层 | `"duplicate"` | 复制图层 |
| 选中 | `"select"` | 选中图层 |
| 合并 | `"mergeLayersNew"` | 向下合并 |
| 裁切 | `"trim"` | 基于透明像素裁切 |
| 编辑智能对象 | `"placedLayerEditContents"` | 编辑智能对象内容 |

### 常见需求快速映射

| 需求 | 实现方式 |
|------|---------|
| 读取活动图层名称 | `app.activeDocument.activeLayer.name` |
| 重命名图层 | `executeAsModal(() => { layer.name = "新名称"; })` |
| 创建新文档 | `app.createDocument(width, height, res, name)` |
| 导出 PNG | `batchPlay([{ _obj: "exportPng" }])` |
| 高斯模糊 | `batchPlay([{ _obj: "gaussianBlur", radius: { _value: 5 } }])` |
| 复制图层到其他文档 | `layer.duplicate(targetDoc)` |
| 获取文档分辨率 | `doc.resolution` |

---

## 🐛 常见坑点

| 问题 | 解决方案 |
|------|---------|
| 面板空白，报 "Cannot resolve module: index.html" | manifest 的 `main` 路径在加载目录中不存在 |
| batchPlay 返回 undefined | 缺少 `modalBehavior: "execute"` |
| CSS 不生效 | UXP 不支持 Grid / sticky / `:has()` |
| 网络请求被阻止 | 缺少 `requiredPermissions.network` 声明 |
| 智能对象循环操作始终选中第一个图层 | 使用显式图层 ID，不用 `targetEnum` |
| 面板入口点图标不显示 | 需要在 `entrypoints[].icons` 单独声明 |

---

## 📦 构建部署

```bash
# 开发模式
npm run dev

# 生产构建
npm run build

# 打包为 .ccx 分发文件
npm install -g @adobe/uxp-cli
uxp plugin package dist

# UDT 加载
# 打开 UXP Developer Tools → Load Plugin → 选择 dist 目录
```

---

## 🔬 端到端示例

技能文件第 8 章包含一个完整的示例：从本地选取图像 → 导入 Photoshop 作为新图层 → 缩放处理 → 导出 PNG。详见 [`photoshop-uxp-dev.skill.md`](./photoshop-uxp-dev.skill.md#8-端到端示例加载图像--处理--导出)。

---

## 🔗 推荐资源

- [Adobe Photoshop UXP SDK](https://developer.adobe.com/photoshop/uxp/) — 官方文档
- [UXP Developer Tools](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_dev_tool/) — 调试工具
- [bubblydoo/uxp-toolkit](https://github.com/bubblydoo/uxp-toolkit) — 社区开发工具库
- [Action Manager 枚举参考](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/actions/) — Action Descriptor 完整参考

---

## 🤝 贡献指南

欢迎贡献！如果你遇到了技能文件中未涵盖的 UXP 坑点，或者有更好的实现模式，欢迎提交 Issue 或 PR。

详见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

---

<div align="center">

**MIT Licensed** © [aikesijie](https://github.com/aikesijie)

</div>
