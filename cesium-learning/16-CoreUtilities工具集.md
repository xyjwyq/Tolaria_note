# 16 - Core Utilities 工具集

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 对应 cesiumjs-skills：`cesiumjs-core-utilities`（~46 个公开符号）
> 前置要求：已完成 02-环境搭建
> 关联章节：02-环境搭建（配置）、08-材质与后处理（Color）、05-交互与事件（Event）

日常 Cesium 开发中，除了 Viewer/Entity/Primitive 这些"大头"，还有一批高频使用的小工具——Resource 请求管理、Color 颜色操作、Event 事件体系、错误处理等等。它们散落在各处但至关重要。

---

## 16.1 Resource——统一的资源请求层

`Resource` 是对网络请求（HTTP/HTTPS）、Blob URL 和 Data URI 的统一抽象。**推荐用它代替手写 fetch/XMLHttpRequest**，因为 Resource 会自动使用 Cesium 内部的请求调度（请求合并、限流、优先级）。

```typescript
import { Resource } from "cesium";

// 基础用法：构建一个资源
const res = new Resource({
  url: "https://example.com/data.geojson",
  headers: { Authorization: "Bearer token123" },
  queryParameters: { format: "geojson" },
});

// 获取文本
const text = await res.fetchText();

// 获取 JSON
const json = await res.fetchJson();

// 获取 Blob
const blob = await res.fetchBlob();

// 获取 ArrayBuffer（二进制）
const buffer = await res.fetchArrayBuffer();

// 获取 Image（直接生成 HTMLImageElement）
const img = await res.fetchImage();

// 快捷方式
const json2 = await Resource.fetchJson({
  url: "https://ion.cesium.com/api/assets/1234",
  headers: { "X-Custom": "value" }
});
```

### Resource 的特点

| 特性 | 说明 |
|:----|:----|
| 请求合并 | 同一 URL 多次请求只发一次 |
| 缓存控制 | 内置 HTTP 缓存策略 |
| 跨域支持 | 自动处理 CORS |
| 拦截 | 可挂载拦截器（调试/日志） |
| 取消 | 支持中断请求 |

---

## 16.2 Color——灵活的颜色系统

`Color` 是独立类（与 `ColorGeometryInstanceAttribute` 无关），提供了丰富的构造方式。通过 `ColorGeometryInstanceAttribute.fromColor(color)` 可将 Color 转换为几何实例属性：

```typescript
import { Color, Math as CesiumMath } from "cesium";

// 从 RGBA
const red = new Color(1.0, 0.0, 0.0, 1.0);

// 从 0-255 值
const by255 = Color.fromBytes(255, 0, 0, 255);

// 从 CSS 字符串
const byCss = Color.fromCssColorString("rgba(255,0,0,0.5)");

// 从十六进制
const byHex = Color.fromCssColorString("#FF0000");

// 预定义颜色
Color.RED;     // 红色
Color.BLUE;    // 蓝色
Color.GREEN;   // 绿色
Color.YELLOW;  // 黄色
Color.WHITE;   // 白色
Color.BLACK;   // 黑色
Color.TRANSPARENT; // 全透明

// 随机色
Color.fromRandom({ alpha: 1.0 });

// 带透明度的快捷方式
const semiRed = Color.RED.withAlpha(0.5);
```

---

## 16.3 Event——Cesium 事件系统

Cesium 有自己的 `Event` 类，不同于 DOM 事件。它在 API 中广泛存在：

```typescript
import { Event } from "cesium";

// 绑定事件监听（最常见的用法）
viewer.clock.onTick.addEventListener(clock => {
  // 每帧触发
});

// 移除
const handler = () => {};
viewer.clock.onTick.addEventListener(handler);
viewer.clock.onTick.removeEventListener(handler);

viewer.clock.onTick.removeAllEventListeners();    // 移除全部
```

### 常见事件

```typescript
// 场景事件
scene.preUpdate.addEventListener(() => {});    // 更新前
scene.postUpdate.addEventListener(() => {});   // 更新后
scene.preRender.addEventListener(() => {});    // 渲染前
scene.postRender.addEventListener(() => {});   // 渲染后

// 相机事件
camera.moveStart.addEventListener(() => {});   // 相机开始移动
camera.moveEnd.addEventListener(() => {});     // 相机停止移动

// 时钟事件
clock.onTick.addEventListener(clock => {});
clock.definitionChanged.addEventListener(() => {});

// 数据源事件
dataSource.changedEvent.addEventListener(() => {});
dataSource.errorEvent.addEventListener(error => {});

// 实体事件
entities.collectionChanged.addEventListener(
  (added, removed, changed) => {
    // added: 新增的实体
    // removed: 移除的实体
    // changed: 变化的实体
  }
);

// 地形加载
terrain.readyEvent.addEventListener(provider => {});
terrain.errorEvent.addEventListener(error => {});
```

### Event  vs  ScreenSpaceEventHandler

| | `Event` | `ScreenSpaceEventHandler` |
|:--|:-------|:------------------------|
| 用途 | 场景/时钟/数据源的内部状态 | 鼠标/触摸/键盘事件 |
| 触发频率 | 一次性或持续 | 持续（用户交互） |
| 示例 | `clock.onTick`, `scene.preUpdate` | `LEFT_CLICK`, `MOUSE_MOVE` |

---

## 16.4 错误处理

```typescript
// DataSource 加载错误
dataSource.errorEvent.addEventListener(error => {
  console.error("DataSource 加载失败:", error);
});

// 3D Tiles 加载错误
tileset.tileFailed.addEventListener(error => {
  console.warn("Tile 加载失败:", error.url);
  // 可以决定是否重试：error.retry = true;
});

// 地形加载错误
viewer.terrain.errorEvent.addEventListener(error => {
  console.error("Terrain 加载失败");
});

// Resource 请求错误
try {
  const data = await resource.fetchJson();
} catch (e) {
  console.error("Resource 请求失败", e);
}
```

---

## 16.5 实用 Helper 函数

```typescript
import {
  getAbsoluteUri,     // 获取绝对 URL
  getBaseUri,         // 提取 URL 目录
  getExtensionFromUri, // 提取 URL 扩展名
  isDataUri,           // 判断是否为 Data URI
  loadJson,            // 加载 JSON
  loadText,            // 加载文本
  loadWithXhr,         // 通过 XHR 加载
  queryToObject,       // URL 参数 → 对象
  objectToQuery,       // 对象 → URL 参数字符串
  combine,             // 合并两个对象
  clone,               // 深拷贝
  defaultValue,        // 默认值（类似于 ?? 或 || 但更安全）
  defined,             // 判断 !== undefined && !== null
  DeveloperError,      // 开发时错误
  RuntimeError,        // 运行时错误
} from "cesium";
```

---

## 16.6 RequestScheduler——请求调度

Cesium 内部有专门的请求调度器，控制 HTTP 请求的并发上限：

```typescript
import { RequestScheduler } from "cesium";

// 查看当前请求调度器状态
console.log("Maximum concurrent requests:", RequestScheduler.maximumRequests);

// 设置最大并发数（Cesium 默认 6，浏览器的域名并发限制为 6~30 不等）
RequestScheduler.maximumRequests = 10;

// 设置请求优先级
RequestScheduler.priority;
```

> Cesium 的 Resource 和 3D Tiles 请求**自动使用** RequestScheduler 的调度机制，不需要手动控制。

---

## 16.7 实用工具函数

```typescript
import { defaultValue, defined, DeveloperError, clone } from "cesium";

// defaultValue——安全的默认值
function createViewerOptions(provided) {
  return {
    animation: defaultValue(provided?.animation, true), // 如果 undefined/null → true
    // 但 0 或 "" 或 false 不会 fallback!
  };
}

// defined——检查值是否定义
if (defined(someVar)) {
  // someVar !== undefined && someVar !== null
}

// DeveloperError——仅在开发环境下触发（不会在生产编译）
if (!defined(options)) {
  throw new DeveloperError("options is required");
}
```

---

## 知识点对照

| 本节内容 | cesiumjs-skills 对应 |
|:--------|:-------------------:|
| Resource 请求管理 | core-utilities |
| Color 颜色系统 | core-utilities / primitives |
| Event 事件体系 | core-utilities |
| 错误处理 | core-utilities |
| 实用 Helper 函数 | core-utilities |
| RequestScheduler | core-utilities |