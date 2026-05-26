# Photoshop UXP 插件开发流程

## 入口
当用户需要开发、调试或打包 Adobe Photoshop UXP 插件时使用本技能，包括：
- 插件项目初始化与 manifest 配置
- batchPlay / executeAsModal 等核心 API 的使用
- 用户界面开发（Spectrum UXP 组件）
- 数据持久化（uxp.storage）
- 常见坑点与调试方法
- 构建、打包与部署

## 1. 项目初始化

### 1.1 环境要求
- Node.js 16+
- Photoshop 2022+ (建议 2024+)
- UXP Developer Tools

### 1.2 创建项目
```bash
# 使用 Adobe 官方模板或 webpack
npx @adobe/uxp-plugin-creator@latest
# 或使用现有项目结构
```

### 1.3 项目结构
```
my-plugin/
├── manifest.json          # 插件配置
├── src/
│   ├── index.html       # 入口 HTML
│   ├── index.js         # 主逻辑
│   └── *.js             # 模块文件
├── webpack.config.js
└── package.json
```

---

## 2. manifest.json 配置

```json
{
  "id": "my-plugin-id",
  "name": "My Plugin",
  "version": "1.0.0",
  "main": "index.html",
  "host": {
    "app": "PS",
    "minVersion": "23.0"
  },
  "manifestVersion": 5,
  "featureFlags": {
    "enableSWCSupport": true
  },
  "requiredPermissions": {
    "localFileSystem": "fullAccess",
    "clipboard": "readAndWrite",
    "network": {
      "domains": "all"
    },
    "launchProcess": {
      "schemes": ["file", "https"],
      "extensions": [".command", ".sh", ".bat"]
    }
  },
  "icons": [
    { "width": 48, "height": 48, "path": "icons/icon.png", "theme": "light", "scale": [1, 2] },
    { "width": 48, "height": 48, "path": "icons/icon-dark.png", "theme": "dark", "scale": [1, 2] }
  ],
  "entrypoints": [{
    "type": "panel",
    "id": "my-panel",
    "label": { "default": "My Panel" },
    "icons": [
      { "width": 48, "height": 48, "path": "icons/icon.png", "theme": "light", "scale": [1, 2] }
    ],
    "preferredDockedSize": { "width": 320, "height": 480 },
    "minimumSize": { "width": 200, "height": 200 }
  }]
}
```

| 字段 | 说明 |
|------|------|
| `manifestVersion` | `5` = UXP v6 标准版；`4` = 旧版 UXP v5；`6` = UXP v7（需对应主机版本） |
| `featureFlags` | `enableSWCSupport` 启用 React JSX SWC 支持；`enableHermes` 启用 Hermes 引擎 |
| `requiredPermissions.localFileSystem` | `"fullAccess"` 或 `"plugin"`（更受限）或 `"request"`（按需请求） |
| `requiredPermissions.clipboard` | 剪贴板读写权限 |
| `requiredPermissions.network` | 网络访问。可指定 `domains` 数组限制范围而非用 `"all"` |
| `requiredPermissions.launchProcess` | 启动外部进程的权限，需指定 scheme 和文件扩展名 |
| `entrypoints[].icons` | 面板入口点需单独声明 icons（仅根级别声明有时不够） |
| `preferredDockedSize` / `minimumSize` | 面板的默认停靠尺寸和最小尺寸 |

---

## 3. 核心 API

### 3.1 获取模块
```javascript
const require = globalThis.require;
const photoshop = require("photoshop");
const uxp = require("uxp");
```

### 3.2 batchPlay（执行 PS 操作）

`batchPlay` 是通过 Action Descriptor 执行 Photoshop 操作的底层 API。注意 `options` 中应传入 `modalBehavior`：

```javascript
const batchPlay = photoshop.action.batchPlay;

// 示例：获取活动图层（读取操作）
const result = await batchPlay([
  {
    _obj: "get",
    _target: [{ _ref: "layer", _enum: "ordinal", _value: "targetEnum" }]
  }
], { modalBehavior: "execute" });
```

> `modalBehavior: "execute"` 对于可变操作是必需的。使用空 `{}` 可能导致操作静默失败或行为不符合预期。在 UXP v6.5+ 中，`photoshop.action.execute` 是 `batchPlay` 的现代替代方案，提供更好的类型推断。

### 3.3 executeAsModal（修改操作上下文）

修改文档状态的操作（特别是 batchPlay）应包装在 `executeAsModal` 中，它能提供 undo 合并、UI 阻塞和更清晰的错误报告：

```javascript
const core = photoshop.core;

await core.executeAsModal(async (context) => {
  // 在此上下文中执行修改操作
  await batchPlay([...], { modalBehavior: "execute" });
}, { commandName: "My Command" });
```

> **注意**：并非所有修改都需要 `executeAsModal`。例如 `app.displayDialogs = DialogModes.NO` 等属性设置可直接工作。但对于任何修改文档状态的 batchPlay 调用，始终使用 `executeAsModal` 包装是最安全的做法。

### 3.4 DOM API（读取为主）
```javascript
const app = photoshop.app;
const doc = app.activeDocument;
const layer = doc.activeLayer;
const guides = doc.guides;
```

### 3.5 错误处理

**batchPlay 错误处理**：batchPlay 返回的数组元素可能包含 `"error"` 字段而非抛出异常，需手动检查：

```javascript
const results = await batchPlay([...], { modalBehavior: "execute" });
for (const res of results) {
  if (res.error) {
    console.warn("batchPlay 操作失败:", res.error);
    // 根据错误码决定是否继续或回滚
  }
}
```

**executeAsModal 中的异常**：`executeAsModal` 内抛出的异常会被传播到外层：

```javascript
await core.executeAsModal(async (context) => {
  if (!app.activeDocument) {
    throw new Error("没有打开的文档");
  }
  // ... 执行操作
}, { commandName: "My Command" }).catch(err => {
  console.error("操作被取消或失败:", err.message);
});
```

**防御性检查**：操作图层或文档前验证其存在：
```javascript
const doc = app.activeDocument;
if (!doc) return;
const layer = doc.activeLayer;
if (!layer) return;
```

---

## 4. 用户界面与数据持久化

### 4.1 Spectrum UXP UI 组件

UXP 内置了 Spectrum 设计系统的 Web Component 组件，可直接在 HTML 中使用：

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

常用组件：`<sp-button>`、`<sp-textfield>`、`<sp-dropdown>`、`<sp-checkbox>`、`<sp-radio>`、`<sp-slider>`、`<sp-action-menu>`、`<sp-progress-bar>`，以及布局组件 `<sp-theme>`、`<sp-body>`。

**导入方式**：在 JS 中引入样式包：
```javascript
import "@spectrum-web-components/styles/typography.css";
// 或通过 CDN / 本地构建产物引入
```

### 4.2 React JSX 支持

UXP 支持通过 `@swc-uxp-wrappers` 使用 React JSX 开发 UI：

```javascript
import React from "react";
import { Button, Textfield } from "@swc-uxp-wrappers/button";
```

**Webpack 配置要点**：需要配置别名（alias）将 React 组件映射到 `@swc-uxp-wrappers`，并在 manifest 中启用：

```json
"featureFlags": {
  "enableSWCSupport": true
}
```

### 4.3 CSS 与样式限制

UXP WebView 基于旧版 Chromium，CSS 支持有限：
- **不支持** CSS Grid
- **不支持** `position: sticky`
- **不支持** 部分 CSS 选择器（如 `:has()`）
- **有限支持** CSS Flexbox（推荐用于布局）
- **推荐**：使用 Spectrum 组件内置样式，避免自定义复杂 CSS

### 4.4 uxp.storage 数据持久化

用于保存插件配置、用户偏好等数据（跨 Photoshop 会话保留）：

```javascript
const storage = require("uxp").storage;

// pluginStorage - 持久化键值存储
const pluginStorage = storage.localFileSystem.getDataStorage();

// 写入
await pluginStorage.setItem("settingKey", JSON.stringify({ theme: "dark" }));
// 读取
const raw = await pluginStorage.getItem("settingKey");
const settings = JSON.parse(raw);
// 删除
await pluginStorage.removeItem("settingKey");
```

**secureStorage**（加密存储，适合令牌/凭证）：
```javascript
const secureStorage = storage.localFileSystem.getSecureStorage();
await secureStorage.setItem("token", "encrypted-value");
```

**localFileSystem** 沙箱注意事项：
- `fs.getFolder()` 接受预定义的 Folder 枚举对象，不支持任意路径字符串
- 要访问任意路径，使用 `fs.getEntryWithUrl("file:///..." + encodeURI(path))`
- `File` 对象在 batchPlay 中必须通过 `createSessionToken()` 转换为 session token 使用

---

## 5. 开发流程与踩坑经验

### 5.1 文件系统与权限
如果插件需要自动在本地保存文件或创建文件夹，必须在 `manifest.json` 中声明权限：
```json
"requiredPermissions": {
  "localFileSystem": "fullAccess"
}
```
**路径处理陷阱：**
- `fs.getFolder()` 无法直接使用字符串路径。若要通过路径获取文件夹，应使用 `fs.getEntryWithUrl("file:///" + path)`。
- 保存文件前，必须将 `File` 对象转换为 Session Token：
  ```javascript
  const saveFileToken = await fs.createSessionToken(saveFile);
  // 然后在 batchPlay 的 "in" 字段中使用 { _path: saveFileToken, _kind: "local" }
  ```

### 5.2 智能对象处理
使用 `batchPlay` 操作智能对象时，**千万不要**依赖 `targetEnum`（当前活动图层），特别是在循环处理多个图层时，它会导致一直操作第一个选中的对象。
**正确做法**：先显式选中目标图层，然后通过图层 ID 明确指定目标。
```javascript
// 1. 显式选中
await batchPlay([{ _obj: "select", _target: [{ _ref: "layer", _id: layerId }] }], { modalBehavior: "execute" });
// 2. 指定 ID 操作
await batchPlay([{ _obj: "placedLayerEditContents", _target: [{ _ref: "layer", _id: layerId }] }], { modalBehavior: "execute" });
```

### 5.3 图像复制与裁切
- **获取图层宽高**：DOM API 中的 `layer.bounds` 不直接提供 `width/height`，需通过 `right - left` 和 `bottom - top` 计算。
- **图层复制**：使用 `copyToClipboard` 经常失败（特别是未激活选框或跨文档时）。推荐使用 DOM API `layer.duplicate(targetDocument)` 直接复制到新文档。
- **去除透明像素**：复制到新文档后，使用 `trim` 命令基于透明像素裁切，确保导出的尺寸精确匹配图层内容。

### 5.4 打包/加载常见问题（Webpack + UXP）
**插件面板空白，控制台报：`Cannot resolve module: index.html`**
- 常见原因：UXP Developer Tools 加载的目录里找不到 `manifest.json` 指向的 `main` 文件。
- 处理原则：`manifest.json` 的 `"main": "index.html"` 是相对 `manifest.json` 的路径，打包产物目录中必须同时存在 `manifest.json` 和 `index.html`。
- 建议做法：构建输出到 `dist/`，在 UXP Developer Tools 里加载 `dist`（或直接选择 `dist/manifest.json`）。

**打包时校验失败：`Icons are not specified for panel entrypoints in the manifest.`**
- 仅在 `manifest.json` 根级别声明 `icons` 有时不够，面板型 entrypoint 也需要单独声明 `icons`。
- 建议做法：在 `entrypoints[].icons` 中补全 dark/light 图标配置（并确保 `dist/icons/*` 被复制）。

**Webpack 打包后运行时报内置模块找不到**
- UXP 运行时自带 `photoshop`/`uxp`/`fs`/`os`/`path` 等模块（受限版），Webpack 不应把它们打进 bundle。
- 建议做法：在 Webpack 配置里将这些模块设置为 `externals`，让运行时 `require()` 去解析。

**打包时资源丢失（server、icons、html 等）**
- 需要显式把静态文件复制到 `dist`（`CopyWebpackPlugin`），否则运行时读取不到脚本、图标或预览页。
- 尤其注意：若插件要启动本地服务，`server/` 目录（脚本、Node 服务、public 资源）也必须随 dist 分发。

### 5.5 本地预览服务与手机访问（局域网）
**为什么手机不能用 `http://localhost:3000`？**
- `localhost` 在手机上代表“手机自己”，不是电脑。
- 正确方式：在手机浏览器打开 `http://<电脑局域网IP>:3000`，并确保手机和电脑在同一 Wi‑Fi/网段。

**如何获取电脑的局域网 IP**
- Windows：`ipconfig` 查看无线网卡的 IPv4 地址（通常是 192.168.x.x / 10.x.x.x）。
- macOS：系统设置 → 网络 → Wi‑Fi → 详情 → IP 地址。

**访问失败排查清单**
- Windows 防火墙 / macOS 防火墙是否拦截了 3000 端口。
- 服务是否监听 `0.0.0.0`（而不是只监听 `127.0.0.1`）。
- 路由器是否开启了客户端隔离（AP Isolation）。

### 5.6 插件内启动本地服务（打开脚本/启动进程）
如果希望“像工具插件一样一键启动服务”，通常需要：
- `manifest.json` 申请 `requiredPermissions.launchProcess`（不同宿主/版本支持差异较大）。
- 使用 `uxp.shell.openPath(pathString)` 打开脚本文件。

**`shell.openPath` 入参注意**
- 某些 UXP 版本只接受字符串路径；如果拿到的是 Entry 对象，要传 `entry.nativePath`。

**macOS 常见权限问题：`.command` 无法执行**
- 脚本需要可执行权限：`chmod +x start_server.command`
- 还可能被 Gatekeeper 拦截：Finder 右键脚本 → 打开 → 确认允许。

**Node.js 依赖**
- 如果本地服务用 Node.js 跑（`node server/index.js`），则 Windows/macOS 都需要安装 Node.js，并保证 `node` 在 PATH 中可用。

### 5.7 其他常见陷阱

**面板空白 / 渲染失败**
- 原因：`index.html` 未正确复制到 `dist`（`CopyWebpackPlugin` 配置遗漏），或 JS 运行时崩溃导致渲染中断
- 排查：检查 `dist/` 目录是否包含 `index.html`，在 UDT 控制台查看是否有未捕获的 JS 错误

**batchPlay 返回 undefined 或静默失败**
- 原因：Action Descriptor 中的属性名称错误、目标图层不存在、或未使用 `modalBehavior: "execute"`
- 排查：检查 `_target` 引用的对象是否存在，确保 options 中包含了 `modalBehavior`

**CORS / 网络请求被阻止**
- 原因：manifest 中缺少 `requiredPermissions.network` 声明
- 修复：在 manifest 中配置 `"network": { "domains": ["your-api.com"] }`，允许访问指定域名

**CSS 加载失败 / 样式不生效**
- 原因：UXP WebView 基于旧版 Chromium，不支持 CSS Grid、`position: sticky`、`:has()` 等特性
- 建议：使用 `display: flex` 布局，依赖 Spectrum 组件内置样式

---

## 6. 常见 batchPlay 命令参考

| 操作 | _obj 值 | 说明 |
|-----|---------|-----|
| 获取 | "get" | 读取数据 |
| 设置 | "set" | 修改属性 |
| 创建 | "make" | 新建对象 |
| 删除 | "delete" | 删除对象 |
| 复制 | "duplicate" | 复制图层 |
| 翻转 | "flip" | 水平/垂直翻转 |
| 移动 | "move" | 移动位置 |
| 选择 | "select" | 选中图层 |
| 合并 | "mergeLayersNew" | 向下合并 |
| 裁切 | "trim" | 基于透明像素裁切 |
| 编辑智能对象 | "placedLayerEditContents" | 编辑智能对象内容 |

### 6.1 常见需求到代码的快速映射

| 需求 | 实现方式 |
|------|---------|
| 读取活动图层名称 | `photoshop.app.activeDocument.activeLayer.name` |
| 重命名图层 | `executeAsModal(() => { layer.name = "新名称"; })` |
| 创建新文档 | `photoshop.app.createDocument(width, height, resolution, name)` |
| 导出图层为 PNG | `batchPlay([{ _obj: "exportPng" }], ...)` |
| 应用高斯模糊 | `batchPlay([{ _obj: "gaussianBlur", radius: { _value: 5 } }], ...)` |
| 复制图层到另一文档 | `layer.duplicate(targetDoc)` |
| 获取文档分辨率 | `doc.resolution` |
| 保存文档为 PSD | `batchPlay([{ _obj: "save" }], ...)` |

> 完整的 Action Descriptor 参考：[Adobe Photoshop Action Manager 枚举](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/actions/)

---

## 7. 构建、调试与部署

### 7.1 开发模式
```bash
npm run dev  # 或 webpack --watch
```

### 7.2 生产构建
```bash
npm run build
```

### 7.3 打包与分发
```bash
# 安装 UXP CLI 工具
npm install -g @adobe/uxp-cli

# 打包为 .ccx 分发文件
uxp plugin package dist

# 导出插件
uxp plugin export dist
```
> `.ccx` 文件可用于签名分发。开发阶段通过 UXP Developer Tools 加载 `dist` 目录即可。

### 7.4 加载插件
1. 打开 UXP Developer Tools
2. 点击 "Load Plugin"
3. 选择 dist 文件夹（或 dist/manifest.json）

### 7.5 调试方法

- **控制台日志**：`console.log()` 输出显示在 UXP Developer Tools 的 Console 面板
- **远程 DevTools**：在 UDT 中点击插件旁的 "DevTools" 按钮，打开 Chromium DevTools 进行断点调试、网络监控
- **常见错误解读**：
  - `Cannot resolve module: index.html` → manifest 的 `main` 指向的文件在加载目录中不存在
  - 面板空白且无错误 → HTML 中 JS 运行时崩溃，或使用了不受支持的 HTML/CSS 特性
  - `Permission denied` → manifest 中缺少对应权限声明

---

## 8. 端到端示例：加载图像 → 处理 → 导出

以下示例演示在一个面板插件中，从本地选取图像文件，将其导入 Photoshop 作为新图层，进行缩放处理后导出的完整流程：

```javascript
const photoshop = require("photoshop");
const { app, core, action } = photoshop;
const uxp = require("uxp");
const fs = uxp.storage.localFileSystem;

async function importImageToPhotoshop() {
  // 1. 选取文件
  const file = await fs.getFileForOpening({ types: ["png", "jpg", "jpeg"] });
  if (!file) return;

  // 2. 获取 session token
  const token = await fs.createSessionToken(file);

  // 3. 执行 Photoshop 操作
  await core.executeAsModal(async (context) => {
    // 用 batchPlay 将图像作为图层置入
    await action.batchPlay([{
      _obj: "placeEvent",
      _target: [{ _ref: "layer", _enum: "ordinal", _value: "targetEnum" }],
      in: { _path: token, _kind: "local" },
      scale: { _value: 100 }
    }], { modalBehavior: "execute" });
  }, { commandName: "导入图像" });
}

async function scaleAndExport() {
  const doc = app.activeDocument;
  if (!doc) return;

  // 4. 缩放处理
  await core.executeAsModal(async () => {
    await action.batchPlay([{
      _obj: "transform",
      _target: [{ _ref: "layer", _enum: "ordinal", _value: "targetEnum" }],
      width: { _value: 800 },
      height: { _value: 600 }
    }], { modalBehavior: "execute" });
  }, { commandName: "缩放" });

  // 5. 保存导出
  const saveFile = await fs.getFileForSaving({ types: ["png"] });
  if (!saveFile) return;
  const saveToken = await fs.createSessionToken(saveFile);
  await core.executeAsModal(async () => {
    await action.batchPlay([{
      _obj: "exportPng",
      in: { _path: saveToken, _kind: "local" },
      qualify: { _value: 12 }
    }], { modalBehavior: "execute" });
  }, { commandName: "导出 PNG" });
}
```

---

## 9. 推荐工具

- [bubblydoo/uxp-toolkit](https://github.com/bubblydoo/uxp-toolkit) - 开发工具库
- [Adobe Photoshop UXP SDK](https://developer.adobe.com/photoshop/uxp/) - 官方文档
- [UXP Developer Tools](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_dev_tool/) - 调试工具
