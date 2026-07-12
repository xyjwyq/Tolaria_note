# 03 - 核心 API 详解

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 前置要求：已完成 01-基础认知、02-环境搭建
> 关联章节：04-数据加载、05-交互与事件、14-时间系统与Property

> 掌握 Cesium 的核心 API 体系，是你后续开发的地基。

## API 整体架构

```mermaid
graph TB
    Viewer["Viewer（顶层容器）"]

    Viewer --> Scene["Scene（渲染核心）"]
    Viewer --> Camera["Camera（相机）"]
    Viewer --> Clock["Clock（时间系统）"]
    Viewer --> Entities["EntityCollection（实体集合）"]
    Viewer --> DataSources["DataSourceCollection（数据源）"]
    Viewer --> ImageryLayers["ImageryLayerCollection（影像图层）"]
    Viewer --> TerrainProvider["TerrainProvider（地形）"]

    Scene --> Globe["Globe（地球）"]
    Scene --> Primitives["PrimitiveCollection（图元集合）"]
    Scene --> PostProcess["PostProcessStageCollection（后处理）"]

    Entities --> Entity["Entity（单个实体）"]
    Entity --> PointG["PointGraphics"]
    Entity --> BillboardG["BillboardGraphics"]
    Entity --> PolylineG["PolylineGraphics"]
    Entity --> PolygonG["PolygonGraphics"]
    Entity --> ModelG["ModelGraphics"]
    Entity --> OtherG["...其他 12 种 Graphics"]

    DataSources --> GeoJSON["GeoJsonDataSource"]
    DataSources --> KML["KmlDataSource"]
    DataSources --> CZML["CzmlDataSource"]
    DataSources --> Custom["CustomDataSource"]

    Primitives --> Primitive["Primitive（几何+外观）"]
    Primitives --> Ground["GroundPrimitive（贴地）"]
    Primitives --> Labels["LabelCollection"]
    Primitives --> Billboards["BillboardCollection"]

    Clock --> JulianDate["JulianDate（天文时间）"]
    Clock --> Property["Property（时变属性）"]
    Property --> Sampled["SampledProperty"]
    Property --> Callback["CallbackProperty"]
    Property --> Composite["CompositeProperty"]
```

> **分层思路：** Viewer → Scene/Camera/Clock 是骨架；Entity 是高层数据驱动接口（推荐日常使用）；Primitive 是底层高性能接口（大数据量时使用）；DataSource 负责外部数据格式的加载与管理。


## 3.1 Viewer — 一切从这里开始

`Viewer` 是 Cesium 应用中**最顶层的容器**，封装了场景、控件、数据源等全部内容。

### 3.1.1 构造参数

```typescript
const viewer = new Viewer('cesiumContainer', options)
```

**重要 options 详解：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `animation` | boolean | true | 动画控件（时间轴滑块） |
| `baseLayerPicker` | boolean | true | 基础图层选择器 |
| `fullscreenButton` | boolean | true | 全屏按钮 |
| `geocoder` | boolean | true | 搜索框（地名搜索） |
| `homeButton` | boolean | true | 主页（复位）按钮 |
| `infoBox` | boolean | true | 信息面板 |
| `sceneModePicker` | boolean | true | 场景模式切换（3D/2D/哥伦布） |
| `selectionIndicator` | boolean | true | 选中高亮指示器 |
| `timeline` | boolean | true | 时间轴 |
| `navigationHelpButton` | boolean | true | 导航帮助 |
| `scene3DOnly` | boolean | false | 仅 3D 模式（性能稍好） |
| `shouldAnimate` | boolean | false | 是否自动播放动画 |
| `skyBox` | boolean/object | true | 星空背景 |
| `skyAtmosphere` | boolean/object | true | 大气层效果 |
| `terrain` | Terrain | undefined | 异步地形（推荐，不可与 terrainProvider 同时使用） |
| `terrainProvider` | TerrainProvider | EllipsoidTerrainProvider | 同步地形提供者（旧式，推荐用 terrain） |
| `baseLayer` | ImageryLayer/false | ImageryLayer.fromWorldImagery() | 底图图层（false 表示不加载；需配合 baseLayerPicker: false） |
| `targetFrameRate` | number | undefined | 目标帧率限制 |
| `useDefaultRenderLoop` | boolean | true | 是否使用默认渲染循环 |
| `vrButton` | boolean | false | WebVR 切换按钮 |
| `projectionPicker` | boolean | false | 透视/正交投影切换按钮 |
| `requestRenderMode` | boolean | false | 按需渲染（静态场景推荐开启） |
| `maximumRenderTimeChange` | number | 0.0 | 触发重渲染的最大仿真时间变化量 |
| `creditContainer` | Element/string | undefined | 版权信息容器（用于自定义 Logo 显示位置或去除默认版权区域） |

### 3.1.2 渲染循环相关参数详解

这三个参数共同决定 Cesium **如何驱动渲染循环**，是性能调优的第一关。

---

#### `targetFrameRate` — 目标帧率上限

| | 说明 |
|---|---|
| 类型 | `number` |
| 默认值 | `undefined`（不限制，跑满设备刷新率） |
| 原理 | Cesium 默认使用 `requestAnimationFrame` 驱动渲染，帧率跟随浏览器刷新率（通常 60/120Hz）。设置此值后，Cesium 会在每帧内主动等待，把实际帧率压到目标值以下 |
| 推荐值 | 正常展示场景不需要设置；若页面同时运行其他高消耗逻辑（如 WebSocket 数据处理、Canvas 图表），可设 `30` 给其他模块让出 CPU |
| 注意 | 只能**降低**帧率，不能突破设备刷新率上限。设置过低（如 `10`）会导致相机拖拽、飞行动画明显卡顿，用户体验差 |

```typescript
const viewer = new Cesium.Viewer('cesiumContainer', {
  targetFrameRate: 30,  // 限制到 30fps，给其他逻辑让出算力
})

// 也可以在运行时动态调整
viewer.targetFrameRate = 60
```

---

#### `useDefaultRenderLoop` — 是否托管渲染循环

| | 说明 |
|---|---|
| 类型 | `boolean` |
| 默认值 | `true` |
| 原理 | `true` 时 Cesium 内部自动调用 `requestAnimationFrame` 循环渲染。`false` 时 Cesium 停止自动驱动，你必须在自己的循环里**手动调用** `viewer.render()` |
| 推荐值 | 绝大多数场景保持 `true`；仅在需要与外部渲染引擎（Three.js、自定义 WebGL 管线）共享一个渲染循环时才设为 `false` |
| 注意 | 设为 `false` 后若忘记调用 `viewer.render()`，画面会完全冻结。外部循环中也需处理好帧率控制，避免过度渲染 |

```typescript
// 场景：Cesium 与 Three.js 共享渲染循环
const viewer = new Cesium.Viewer('cesiumContainer', {
  useDefaultRenderLoop: false,
})

function externalLoop() {
  requestAnimationFrame(externalLoop)
  // 先渲染 Three.js
  threeRenderer.render(threeScene, threeCamera)
  // 再渲染 Cesium
  viewer.render()
}
externalLoop()
```

---

#### `maximumRenderTimeChange` — 按需渲染的触发灵敏度

| | 说明 |
|---|---|
| 类型 | `number`（秒） |
| 默认值 | `0.0` |
| 生效条件 | 仅在 `requestRenderMode: true` 时有效，单独使用无意义 |
| 原理 | `requestRenderMode` 开启后，Cesium 会在每帧检查**仿真时钟的时间变化量**。若变化量超过此阈值，就触发一次重绘（即使没有相机或场景变化）。`0.0` 表示时钟只要走动就重绘；`Infinity` 表示完全忽略时钟变化，只在主动调用 `requestRender()` 时才绘制 |
| 推荐值 | 静态展示（无动画）：`Infinity`；有时间轴动画但希望节能：设为动画帧间隔（如 `1 / 30`，即 30fps 精度触发）；实时追踪：`0.0` |

```typescript
// 组合用法：静态地图展示，最大省电
const viewer = new Cesium.Viewer('cesiumContainer', {
  requestRenderMode: true,
  maximumRenderTimeChange: Infinity,
})
// 手动触发：添加/修改实体后必须调用
viewer.scene.requestRender()

// 组合用法：有动画但希望控制帧率
const viewer2 = new Cesium.Viewer('cesiumContainer', {
  requestRenderMode: true,
  maximumRenderTimeChange: 1 / 30,  // 时钟每推进 1/30 秒触发一帧
})
```

> **三者关系速查：**
>
> | 场景 | 推荐配置 |
> |---|---|
> | 纯静态地图（无动画、无交互动效） | `requestRenderMode: true` + `maximumRenderTimeChange: Infinity` |
> | 有时间轴动画（轨迹回放） | `requestRenderMode: true` + `maximumRenderTimeChange: 1/30` |
> | 实时数据流（每秒更新位置） | 默认循环渲染，或 `requestRenderMode: true` + 数据到来时调用 `requestRender()` |
> | 与外部引擎共享循环 | `useDefaultRenderLoop: false` + 外部循环调用 `viewer.render()` |
> | 降低高刷屏功耗 | `targetFrameRate: 30` 或 `60` |

---

### 3.1.3 Viewer 的核心子对象

```typescript
viewer.scene          // Scene 对象 - 场景核心管理
viewer.camera         // Camera 对象 - 相机控制
viewer.globe          // Globe 对象 - 地球
viewer.entities       // EntityCollection - 实体集合
viewer.dataSources    // DataSourceCollection - 数据源
viewer.imageryLayers  // ImageryLayerCollection - 影像图层
viewer.terrainProvider // 地形提供者
viewer.clock          // Clock 对象 - 时间系统
viewer.canvas         // HTMLCanvasElement - 渲染画布
viewer.container      // 容器元素
viewer.creditDisplay  // CreditDisplay 对象 - 版权信息管理（可操控 Logo 显示）
```

### 3.1.4 去除 / 自定义 Cesium Logo

Cesium 默认在画面左下角显示 **"Cesium ion"** 版权 Logo（由 `CreditDisplay` 渲染到 `creditContainer` 容器中）。生产环境中常需将其隐藏或替换为自己的版权信息，以下是几种常见方式：

---

#### 方式一：CSS 隐藏（最简单）

直接用 CSS 将版权区域设为不可见，不影响任何 API 行为：

```css
/* 隐藏 Cesium 版权信息栏 */
.cesium-widget-credits {
  display: none !important;
}
```

> **注意**：若使用 Cesium ion 的在线资源（如 World Terrain、Bing 影像），在协议上**不允许**完全隐藏版权声明，仅自托管数据或替换为自有版权时才可隐藏。

---

#### 方式二：`creditContainer` 参数——挂载到隐藏容器

将版权区域挂载到一个已隐藏的 DOM 元素上，Cesium 不会渲染到默认位置：

```typescript
// HTML 中提前准备一个隐藏容器
// <div id="credit-hidden" style="display:none"></div>

const viewer = new Cesium.Viewer('cesiumContainer', {
  creditContainer: document.getElementById('credit-hidden')!,
})
```

也可传入选择器字符串：

```typescript
const viewer = new Cesium.Viewer('cesiumContainer', {
  creditContainer: 'credit-hidden',  // 等价于 getElementById('credit-hidden')
})
```

---

#### 方式三：运行时操作 `viewer.creditDisplay`

`viewer.creditDisplay` 是 `CreditDisplay` 实例，可在运行时控制版权显示行为：

```typescript
// 隐藏整个版权容器
viewer.creditDisplay.container.style.display = 'none'

// 或者只让版权容器透明
viewer.creditDisplay.container.style.visibility = 'hidden'
```

---

#### 方式四：添加自定义版权（Credit）

如果你使用了自己的图层或数据服务，可以向 `creditDisplay` 注入自定义版权文字或 Logo：

```typescript
// 纯文字版权
const textCredit = new Cesium.Credit('© 2024 My Company')
viewer.creditDisplay.addStaticCredit(textCredit)

// 带超链接的 HTML 版权
const htmlCredit = new Cesium.Credit(
  '<a href="https://example.com" target="_blank">© My GIS Platform</a>',
  true  // 第二参数 true = 允许渲染 HTML
)
viewer.creditDisplay.addStaticCredit(htmlCredit)
```

---

#### 方式对比速查

| 方式 | 是否修改 DOM | 版权内容 | 推荐场景 |
|---|---|---|---|
| CSS 隐藏 | 否（仅视觉） | 保留（不可见） | 快速原型、自托管数据 |
| `creditContainer` 隐藏容器 | 是（挂载位置变化） | 保留（不显示） | 需要完全控制挂载点 |
| `creditDisplay.container` 隐藏 | 是（运行时） | 保留（不显示） | 动态切换显示/隐藏 |
| 添加自定义 `Credit` | 否 | 追加自定义内容 | 替换或补充版权信息 |

---

## 3.2 Scene — 场景管理

`Scene` 是渲染核心，管理所有渲染相关的状态。

### 3.2.1 常用属性和方法

```typescript
const scene = viewer.scene

// 渲染控制
scene.requestRender()              // 手动触发渲染（requestRenderMode 时使用）
scene.render()                     // 强制立即渲染
scene.debugShowFramesPerSecond     // 显示 FPS（调试用）
scene.debugShowFrustumPlanes       // 显示视锥体
scene.fxaa = true                  // 开启抗锯齿
scene.postProcessStages            // 后处理效果集合

// 模式切换
scene.mode = Cesium.SceneMode.SCENE3D  // 3D
scene.mode = Cesium.SceneMode.SCENE2D  // 2D
scene.mode = Cesium.SceneMode.COLUMBUS_VIEW  // 哥伦布

// 地球控制
scene.globe.show = true                    // 显示/隐藏地球
scene.globe.enableLighting = true          // 开启光照
scene.globe.depthTestAgainstTerrain = true // 地形深度测试
scene.skyBox.show = false                  // 隐藏星空

// 垂直缩放（v1.116+ 替代 terrainExaggeration）
scene.verticalExaggeration = 1.0          // 垂直缩放比例
scene.verticalExaggerationRelativeHeight = 0.0  // 相对高度

// 选择与拾取
scene.pick(windowPosition)                // 拾取指定位置的 Primitive
scene.drillPick(windowPosition)           // 穿透拾取（所有层）
scene.pickPosition(windowPosition)        // 拾取世界坐标

// 颜色空间
scene.highDynamicRange = true             // 开启 HDR
scene.globe.baseColor = Cesium.Color.WHITE // 无影像时地球基础颜色
```

### 3.2.2 性能敏感属性详解

#### `scene.fxaa` — 快速近似抗锯齿

| | 说明 |
|---|---|
| 类型 | `boolean` |
| 默认值 | `true` |
| 原理 | 后处理阶段对边缘做模糊处理，消除锯齿感，消耗较低（相比 MSAA） |
| 推荐值 | 保持 `true`。若已开启 MSAA（`msaaSamples ≥ 2`），两者可共存，但 MSAA 优先级更高，此时 fxaa 作用有限 |
| 注意 | fxaa 会让细线（如折线、标注边框）略显模糊；对于强调清晰线条的工程图场景可设为 `false` |

```typescript
scene.fxaa = false  // 关闭，适合需要清晰线条的场景
```

---

#### `scene.globe.depthTestAgainstTerrain` — 地形深度测试

| | 说明 |
|---|---|
| 类型 | `boolean` |
| 默认值 | `false` |
| 原理 | 开启后，Entity/Primitive 会被地形遮挡（山体会盖住山后的点线面）；关闭则所有对象始终渲染在地球表面上方 |
| 推荐值 | 有地形数据时建议开启 `true`，以获得正确的遮挡关系 |
| 注意 | **关闭时**：贴地的 Point / Billboard / Label 可能"浮"在地表上方，视觉上不贴地。**开启时**：未使用 `HeightReference.CLAMP_TO_GROUND` 的实体若高度为 0，会被地形直接吃掉（消失）；务必配合 `HeightReference` 使用 |

```typescript
scene.globe.depthTestAgainstTerrain = true

// 配套使用：实体高度参考地形
point: {
  heightReference: Cesium.HeightReference.CLAMP_TO_GROUND
}
```

---

#### `scene.globe.enableLighting` — 太阳光照

| | 说明 |
|---|---|
| 类型 | `boolean` |
| 默认值 | `false` |
| 原理 | 根据 `viewer.clock` 当前时间模拟太阳方位，对地球表面进行光照计算，背阴面变暗 |
| 推荐值 | 有时间动态需求（昼夜模拟）时开启；纯地图/静态展示场景建议关闭，否则夜间区域过暗 |
| 注意 | 开启后影像图层的颜色会随时间变化；若 `clock.shouldAnimate = false` 且当前时间在夜间，画面可能一片漆黑——可手动设置 `clock.currentTime` 到白天时段 |

```typescript
scene.globe.enableLighting = true
// 建议同时确保时钟处于白天
viewer.clock.currentTime = Cesium.JulianDate.fromIso8601('2024-06-01T06:00:00Z')
```

---

#### `scene.verticalExaggeration` — 地形垂直夸张

| | 说明 |
|---|---|
| 类型 | `number` |
| 默认值 | `1.0`（不夸张） |
| 原理 | 将地形高度乘以该系数，使山脉起伏视觉上更明显；`1.0` 为真实比例，`3.0` 表示高度放大 3 倍 |
| 推荐值 | 地形分析/演示场景可用 `2.0`–`5.0`；正常使用保持 `1.0` |
| 注意 | v1.116+ 引入，替代旧的 `globe.terrainExaggeration`。夸张会导致贴地实体位置偏移，需配合 `verticalExaggerationRelativeHeight` 指定基准高度 |

```typescript
scene.verticalExaggeration = 3.0                   // 地形高度放大 3 倍
scene.verticalExaggerationRelativeHeight = 0.0      // 以海平面为基准
```

---

#### `scene.highDynamicRange` — HDR 高动态范围渲染

| | 说明 |
|---|---|
| 类型 | `boolean` |
| 默认值 | 自动检测（支持 HDR 的设备默认 `true`） |
| 原理 | 使用 16bit 浮点帧缓冲进行渲染，再通过色调映射（Tone Mapping）输出到屏幕；亮部和暗部细节更丰富 |
| 推荐值 | 现代设备建议保持开启；在 WebGL1 或低端移动设备上可关闭以节省显存 |
| 注意 | 开启 HDR 后，颜色值不再是 `[0,1]` 线性映射，`Color.fromCssColorString` 的纯白 `#ffffff` 视觉效果不变，但自定义 Shader 中的颜色计算需注意数值范围 |

```typescript
scene.highDynamicRange = false  // 低端设备或 WebGL1 环境关闭
```

---

#### `scene.pick` / `drillPick` / `pickPosition` — 拾取三兄弟

| 方法 | 返回 | 适用场景 | 性能 |
|---|---|---|---|
| `pick(pos)` | 最顶层对象（`{primitive, id}`） | 点击交互、高亮选中 | 快（单次深度查询） |
| `drillPick(pos)` | 所有层对象数组 | 多层叠加（如点盖面） | 慢（逐层渲染查询，慎用） |
| `pickPosition(pos)` | 世界坐标 `Cartesian3` | 获取点击点的三维坐标 | 中（需 depthTestAgainstTerrain 或 3D Tiles） |

```typescript
// 推荐写法：先用 pick 判断是否有对象，再用 pickPosition 取坐标
const handler = new Cesium.ScreenSpaceEventHandler(viewer.canvas)
handler.setInputAction((click) => {
  const picked = scene.pick(click.position)
  if (Cesium.defined(picked)) {
    // 点击到了实体
    console.log(picked.id)  // Entity 对象
  }

  // 获取点击位置的三维坐标（需开启 depthTestAgainstTerrain 或有 3D Tiles）
  let worldPos = scene.pickPosition(click.position)
  if (Cesium.defined(worldPos)) {
    // ✅ 有 3D Tiles 或开启了 depthTestAgainstTerrain，直接拿到真实地形坐标
    const carto = Cesium.Cartographic.fromCartesian(worldPos)
    console.log(Cesium.Math.toDegrees(carto.longitude), Cesium.Math.toDegrees(carto.latitude), carto.height)
  } else {
    // Fallback：pickPosition 无效时（无 3D Tiles 且未开启 depthTestAgainstTerrain），
    // 改用 pickEllipsoid 拾取椭球面坐标（高度固定为 0，但坐标始终有效）
    worldPos = viewer.camera.pickEllipsoid(click.position, viewer.scene.globe.ellipsoid)
    if (Cesium.defined(worldPos)) {
      const carto = Cesium.Cartographic.fromCartesian(worldPos)
      console.log(Cesium.Math.toDegrees(carto.longitude), Cesium.Math.toDegrees(carto.latitude))
      // 注意：此时 carto.height ≈ 0，为椭球面高度，不含地形信息
    }
  }
}, Cesium.ScreenSpaceEventType.LEFT_CLICK)
```

> **pickPosition 的坑**：在没有 3D Tiles 且未开启 `depthTestAgainstTerrain` 的场景里，`pickPosition` 只能拾取到**已渲染 Primitive 表面**的坐标，对空白地球表面无效（返回 `undefined`）。此时应改用 `camera.pickEllipsoid(pos)` 拾取椭球面坐标。

---

### 3.2.3 requestRenderMode（按需渲染）

默认 Cesium 每帧都在渲染。在静态页面中，可以开启**按需渲染**来大幅降低 CPU/GPU 占用：

```typescript
const scene = viewer.scene
scene.requestRenderMode = true
scene.maximumRenderTimeChange = Infinity  // 减少因微小变化触发的重渲染

// 注意：当你主动修改场景（添加实体、移动相机等）后，需要手动触发一次渲染
scene.requestRender()
```

> **对缩放/平移等交互操作的影响说明：**
>
> - **不影响瓦片/地形数据的网络加载**：瓦片请求、解析、GPU 上传是独立的异步流程，与渲染循环无关。
> - **交互操作期间画面仍然流畅**：`ScreenSpaceCameraController`（鼠标拖拽、滚轮缩放）在检测到输入事件时会自动调用 `requestRender()`，无需手动干预。
> - **瓦片加载完成后会自动触发重绘**：新瓦片上 GPU 后，Cesium 内部会自动调用一次 `requestRender()`，视觉上不会出现"数据到了但画面不更新"的情况。
> - **唯一需要留意的场景**：用代码控制相机（`camera.flyTo()` / `camera.setView()`）后，若场景随后完全静止，新视窗内延迟加载完成的瓦片依赖 Cesium 内部的自动触发。通常没问题，但若发现极端情况下瓦片不刷新，可在 `flyTo` 的 `complete` 回调里手动调用 `scene.requestRender()`。

## 3.3 Camera — 相机控制

Camera 控制"你看什么位置、从哪里看"。

### 3.3.1 飞行到指定位置（最常用）

```typescript
viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(116.397, 39.907, 10000), // 飞到经纬度
  orientation: {
    heading: Cesium.Math.toRadians(0),     // 偏航角（正北为 0）
    pitch: Cesium.Math.toRadians(-45),     // 俯仰角（-90 垂直向下）
    roll: 0,                                // 翻滚角（通常为 0）
  },
  duration: 2,                              // 飞行时间（秒）
  complete: () => console.log('飞完了'),     // 完成回调
  cancel: () => console.log('被取消了'),     // 取消回调
})
```

### 3.3.2 其他相机控制方法

```typescript
// 飞到某个实体
viewer.camera.flyTo(entity)

// 飞到某个矩形范围
viewer.camera.flyTo({
  destination: Cesium.Rectangle.fromDegrees(116.0, 39.5, 117.0, 40.5),
})

// 缩放到某个范围（无飞行动画）
viewer.camera.setView({
  destination: Cesium.Cartesian3.fromDegrees(116.397, 39.907, 20000),
  orientation: {
    heading: Cesium.Math.toRadians(45),
    pitch: Cesium.Math.toRadians(-30),
    roll: 0,
  },
})

// 相机围绕某个点旋转
viewer.camera.rotate(axis, angle)

// 拉近/拉远
viewer.camera.zoomIn(amount)
viewer.camera.zoomOut(amount)

// 平移
viewer.camera.move(amount)
viewer.camera.moveLeft(amount)
viewer.camera.moveUp(amount)
```

### 3.3.3 相机的 lookAt

```typescript
// 盯着一个点看（锁定相机到目标点，适合跟踪场景）
// 第二参数必须是 HeadingPitchRange
// ⚠️ 旧版曾支持传 Cartesian3 作偏移向量，现已废弃——同样的偏移在不同纬度视觉效果不一致，
//    改用"偏航角+俯仰角+距离"语义更直觉，不要写：lookAt(target, new Cartesian3(0, -1000, 500))
viewer.camera.lookAt(
  Cesium.Cartesian3.fromDegrees(116.397, 39.907, 0),
  new Cesium.HeadingPitchRange(
    Cesium.Math.toRadians(0),    // heading：偏航角
    Cesium.Math.toRadians(-45),  // pitch：俯仰角
    10000                         // range：距离（米）
  )
)

// ⚠️ 注意：lookAt 会锁定相机，使用完毕后需释放锁定：
viewer.camera.lookAtTransform(Cesium.Matrix4.IDENTITY)
```

### 3.3.4 获取当前相机状态

```typescript
const camera = viewer.camera

// 相机位置（笛卡尔坐标）
const pos = camera.position
const cartographic = Cesium.Cartographic.fromCartesian(pos)
const lng = Cesium.Math.toDegrees(cartographic.longitude)
const lat = Cesium.Math.toDegrees(cartographic.latitude)
const height = cartographic.height

// 相机朝向
const heading = camera.heading   // 弧度
const pitch = camera.pitch       // 弧度
const roll = camera.roll         // 弧度

// 当前视野范围
camera.frustum   // 视锥体
```

## 3.4 Entity — 实体体系（推荐）

Entity 是 Cesium **最高层**的 API，设计简洁，适用于大多数常见场景。

### 3.4.1 创建实体的方式

```typescript
// 方式一：添加到 entities 集合（推荐）
const entity = viewer.entities.add({
  id: 'my-marker',
  position: Cesium.Cartesian3.fromDegrees(116.397, 39.907, 0),
  point: {
    pixelSize: 10,
    color: Cesium.Color.RED,
    outlineColor: Cesium.Color.WHITE,
    outlineWidth: 2,
  },
  label: {
    text: '天安门',
    font: '14px sans-serif',
    fillColor: Cesium.Color.WHITE,
    showBackground: true,
    backgroundColor: new Cesium.Color(0, 0, 0, 0.7),
    pixelOffset: new Cesium.Cartesian2(0, -20),
  },
})

// 方式二：先创建再添加
const entity = new Cesium.Entity({
  id: 'my-entity',
})
viewer.entities.add(entity)
```

### 3.4.2 Entity 支持的类型

| 属性名 | 类型 | 说明 |
|--------|------|------|
| `point` | PointGraphics | 点标记 |
| `billboard` | BillboardGraphics | 图片标记（支持图标、图片） |
| `label` | LabelGraphics | 文字标签 |
| `polyline` | PolylineGraphics | 折线（2D 线） |
| `polygon` | PolygonGraphics | 多边形 |
| `rectangle` | RectangleGraphics | 矩形 |
| `ellipse` | EllipseGraphics | 椭圆/圆 |
| `cylinder` | CylinderGraphics | 圆柱 |
| `box` | BoxGraphics | 立方体 |
| `corridor` | CorridorGraphics | 走廊（沿路径宽度） |
| `ellipsoid` | EllipsoidGraphics | 椭球体 |
| `model` | ModelGraphics | 3D 模型（glTF/GLB） |
| `path` | PathGraphics | 轨迹路径 |
| `wall` | WallGraphics | 墙体 |
| `polylineVolume` | PolylineVolumeGraphics | 沿路径拉伸的体积 |
| `plane` | PlaneGraphics | 平面（无限面板） |
| `tileset` | Cesium3DTilesetGraphics | 3D Tiles 瓦片集 |

### 3.4.3 常用 Entity 示例

**点标记（Point）：**
```typescript
viewer.entities.add({
  position: Cesium.Cartesian3.fromDegrees(lng, lat, height),
  point: {
    pixelSize: 10,
    color: Cesium.Color.RED,
    outlineColor: Cesium.Color.WHITE,
    outlineWidth: 2,
    scaleByDistance: new Cesium.NearFarScalar(1.5e2, 2.0, 8.0e6, 0.5), // 距离缩放
    translucencyByDistance: new Cesium.NearFarScalar(1.5e2, 1.0, 8.0e6, 0.0),
  },
})
```

**图片标记（Billboard）详解：**

Billboard 是 Cesium 中最高频使用的标注方式之一，始终面向相机（屏幕对齐），适合 POI 图标、状态标记等场景。

**① image 的四种写法**

```typescript
// 方式一：URL（最常用）
billboard: { image: '/icons/marker.png' }

// 方式二：base64 Data URL（内联，无需网络请求）
billboard: { image: 'data:image/png;base64,iVBORw0KGgo...' }

// 方式三：HTMLCanvasElement（动态绘制，如实时数字标牌）
const canvas = document.createElement('canvas')
canvas.width = 64
canvas.height = 64
const ctx = canvas.getContext('2d')!
ctx.fillStyle = '#ff4444'
ctx.beginPath()
ctx.arc(32, 32, 28, 0, Math.PI * 2)
ctx.fill()
ctx.fillStyle = '#fff'
ctx.font = 'bold 20px sans-serif'
ctx.textAlign = 'center'
ctx.textBaseline = 'middle'
ctx.fillText('A', 32, 32)
billboard: { image: canvas }

// 方式四：回调函数（每次需要时动态返回图片）
// 注意：此方式性能较差，仅在图片需要动态变化时使用
billboard: {
  image: new Cesium.CallbackProperty(() => canvas, false)
}
```

**② PinBuilder — Cesium 内置图钉生成器（image 的第五种来源）**

`PinBuilder` 是 Cesium 提供的图标生成工具，能在 Canvas 上快速画出"水滴形图钉 + 文字/数字/颜色"的图标，免去了手动写 Canvas 绘图代码。生成的结果是 `HTMLCanvasElement`，可直接赋给 `billboard.image`。

```typescript
const pinBuilder = new Cesium.PinBuilder()

// 纯色图钉（无文字）
billboard: { image: pinBuilder.fromColor(Cesium.Color.RED, 48) }  // 48 = 图钉高度像素

// 文字图钉
billboard: { image: pinBuilder.fromText('A', Cesium.Color.BLUE, 48) }

// 数字图钉（自动居中）
billboard: { image: pinBuilder.fromNumber(42, Cesium.Color.GREEN, 48) }

// 转 base64 Data URL（可缓存/持久化）
const dataUrl = pinBuilder.fromText('B', Cesium.Color.ORANGE, 48).toDataURL()
billboard: { image: dataUrl }

// ⚠️ 性能提示：PinBuilder 每次调用都重新在 Canvas 上绘图，批量使用时务必缓存
const cache = new Map()
function getPinnedIcon(text: string, color: Cesium.Color, size: number) {
  const key = `${text}-${color.toCssColorString()}-${size}`
  if (!cache.has(key)) {
    cache.set(key, pinBuilder.fromText(text, color, size).toDataURL())
  }
  return cache.get(key)!
}

// 批量使用
for (const poi of poiList) {
  viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(poi.lng, poi.lat),
    billboard: { image: getPinnedIcon(poi.label, Cesium.Color.RED, 48) },
  })
}
```

> **PinBuilder vs 手写 Canvas**：PinBuilder 只能画"水滴图钉"这一种形状，适合 POI 标注、编号标记等标准化图标。如果需要自定义形状（五角星、菱形、品牌 Logo），仍需手写 Canvas（方式三）。
>
> **PinBuilder 还有个 fromUrl 方法**：可以在图钉内嵌一个小图标（如 maki 图标），但仍受水滴轮廓限制，无法自定义底图形状。

**③ 自定义图标工厂——"底图 + 文字"合成方案**

PinBuilder 不支持自定义底图，但实际项目中"图标背景 + 动态文字"是最常见的需求。可以自己封装一个 `IconFactory`，用 Canvas 合成底图与文字，代码量小且灵活：

```typescript
/**
 * 自定义图标工厂：合成 + 雪碧图生成
 * 解决 PinBuilder 不支持自定义底图的问题，同时提供雪碧图能力
 */
class IconFactory {
  private _iconCache = new Map<string, string>()   // 单图标 dataURL 缓存
  private _imageCache = new Map<string, HTMLImageElement>()  // 网络图片缓存（key 为原始 URL，不含 dataURL）

  // 雪碧图状态：保留 Canvas 引用，避免 dataURL 往返；cols 首次初始化后锁定
  private _spriteState = new Map<string,{
    canvas: HTMLCanvasElement
    cols: number                 // 首次 initSprite 锁定，追加时不变
    count: number                // 当前已放入的图标总数
    regions: Map<string, { x: number; y: number; w: number; h: number }>
  }>()

  private defaults = { fontSize: 14, fontColor: '#fff', offsetX: 0, offsetY: 0 }

  /** 核心：在 Canvas 上合成"底图 + 文字"，返回 dataURL 并缓存 */
  private _render(
    bg: HTMLImageElement, text: string,
    fontSize: number, fontColor: string, offsetX: number, offsetY: number,
    targetW?: number, targetH?: number,
  ) {
    const w = targetW ?? bg.width
    const h = targetH ?? bg.height
    const key = `${bg.src}|${text}|${fontSize}|${fontColor}|${offsetX}|${offsetY}|${w}x${h}`
    if (this._iconCache.has(key)) return this._iconCache.get(key)!

    const canvas = document.createElement('canvas')
    canvas.width = w
    canvas.height = h
    const ctx = canvas.getContext('2d')!
    ctx.drawImage(bg, 0, 0, w, h)
    ctx.font = `bold ${fontSize}px sans-serif`
    ctx.fillStyle = fontColor
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillText(text, w / 2 + offsetX, h / 2 + offsetY)

    const dataUrl = canvas.toDataURL()
    this._iconCache.set(key, dataUrl)
    return dataUrl
  }

  /** 加载网络图片（仅缓存 URL → Image，不接受 dataURL 为 key） */
  private _loadImage(url: string): Promise<HTMLImageElement> {
    if (this._imageCache.has(url)) return Promise.resolve(this._imageCache.get(url)!)
    return new Promise((resolve, reject) => {
      const img = new Image()
      img.crossOrigin = 'anonymous'
      img.onload = () => { this._imageCache.set(url, img); resolve(img) }
      img.onerror = reject
      img.src = url
    })
  }

  /** 将 dataURL 字符串转为 HTMLImageElement（不走 _imageCache，避免内存泄漏） */
  private _dataUrlToImage(dataUrl: string): Promise<HTMLImageElement> {
    return new Promise((resolve, reject) => {
      const img = new Image()
      img.onload = () => resolve(img)
      img.onerror = reject
      img.src = dataUrl
    })
  }

  // ---- 公开 API ----

  /** 合成"底图 + 文字"，返回 base64 Data URL（异步，自动加载底图） */
  async create(options: {
    bgUrl: string
    text: string
    fontSize?: number
    fontColor?: string
    offsetX?: number
    offsetY?: number
  }) {
    const { bgUrl, text } = options
    const fontSize = options.fontSize ?? this.defaults.fontSize
    const fontColor = options.fontColor ?? this.defaults.fontColor
    const offsetX = options.offsetX ?? this.defaults.offsetX
    const offsetY = options.offsetY ?? this.defaults.offsetY
    const bg = await this._loadImage(bgUrl)
    return this._render(bg, text, fontSize, fontColor, offsetX, offsetY)
  }

  /** 合成"底图 + 文字"（同步，需传入已加载的 Image 对象） */
  createSync(
    bgImage: HTMLImageElement, text: string,
    fontSize = this.defaults.fontSize,
    fontColor = this.defaults.fontColor,
    offsetX = this.defaults.offsetX,
    offsetY = this.defaults.offsetY,
  ) {
    return this._render(bgImage, text, fontSize, fontColor, offsetX, offsetY)
  }

  /**
   * 初始化雪碧图：确定 cols 并将首批图标写入。
   * cols 一旦锁定就不再变化，确保后续追加时坐标稳定。
   */
  async initSprite(
    iconList: Array<{ id: string; bgUrl: string; text: string; fontSize?: number; fontColor?: string }>,
    iconWidth: number,
    iconHeight: number,
    maxCols = 16,
    spriteId = 'default',
  ) {
    if (this._spriteState.has(spriteId)) {
      console.warn(`[IconFactory] spriteId "${spriteId}" 已初始化，请用 appendSprite 追加`)
      return this.getSpriteResult(spriteId)!
    }

    const cols = Math.min(iconList.length, maxCols)  // 首次锁定列数
    const rows = Math.ceil(iconList.length / cols)
    const canvas = document.createElement('canvas')
   canvas.width = iconWidth * cols
    canvas.height = iconHeight * rows
    const ctx = canvas.getContext('2d')!
    const regions = new Map<string, { x: number; y: number; w: number; h: number }>()

    for (let i = 0; i < iconList.length; i++) {
      const icon = iconList[i]
      const bg = await this._loadImage(icon.bgUrl)
      const fontSize = icon.fontSize ?? this.defaults.fontSize
      const fontColor = icon.fontColor ?? this.defaults.fontColor
      const dataUrl = this._render(bg, icon.text, fontSize, fontColor, 0, 0, iconWidth, iconHeight)
      const img = await this._dataUrlToImage(dataUrl)
      const col = i % cols
      const row = Math.floor(i / cols)
      ctx.drawImage(img, col * iconWidth, row * iconHeight)
      regions.set(icon.id, { x: col * iconWidth, y: row * iconHeight, w: iconWidth, h: iconHeight })
    }

    this._spriteState.set(spriteId, { canvas, cols, count: iconList.length, regions })
    return this.getSpriteResult(spriteId)!
  }

  /**
   * 向已有雪碧图追加新图标。
   * 只追加 regions 中不存在的 id；cols 保持 initSprite 时的值，仅扩展行数。
   */
  async appendSprite(
    newIcons: Array<{ id: string; bgUrl: string; text: string; fontSize?: number; fontColor?: string }>,
    iconWidth: number,
    iconHeight: number,
    spriteId = 'default',
  ) {
    const state = this._spriteState.get(spriteId)
    if (!state) throw new Error(`[IconFactory] spriteId "${spriteId}" 尚未初始化�请先调用 initSprite`)

    const toAdd = newIcons.filter(i => !state.regions.has(i.id))
    if (toAdd.length === 0) return this.getSpriteResult(spriteId)!

    const { canvas, cols, count, regions } = state
    const newTotal = count + toAdd.length
    const newRows = Math.ceil(newTotal / cols)

    // 扩展 Canvas 高度（新建 Canvas 并复制旧内容）
    const newCanvas = document.createElement('canvas')
    newCanvas.width = canvas.width                // 宽度不变（cols 锁定）
    newCanvas.height = iconHeight * newRows
    const ctx = newCanvas.getContext('2d')!
    ctx.drawImage(canvas, 0, 0)                   // 复制已有内容

    for (let i = 0; i < toAdd.length; i++) {
      const icon = toAdd[i]
      const bg = await this._loadImage(icon.bgUrl)
      const fontSize = icon.fontSize ?? this.defaults.fontSize
      const fontColor = icon.fontColor ?? this.defaults.fontColor
      const dataUrl = this._render(bg, icon.text, fontSize, fontColor, 0, 0, iconWidth, iconHeight)
      const img = await this._dataUrlToImage(dataUrl)
      const idx = count + i
      const col = idx % cols
      const row = Math.floor(idx / cols)
      ctx.drawImage(img, col * iconWidth, row * iconHeight)
      regions.set(icon.id, { x: col * iconWidth, y: row * iconHeight, w: iconWidth, h: iconHeight })
    }

    // 更新状态（用新 Canvas 替换旧的）
    state.canvas = newCanvas
    state.count = newTotal
    return this.getSpriteResult(spriteId)!
  }

  /** 获取雪碧图最终结果：dataURL + regions */
  getSpriteResult(spriteId = 'default') {
    const state = this._spriteState.get(spriteId)
    if (!state) return null
    return { spriteUrl: state.canvas.toDataURL(), regions: state.regions }
  }
}

// ===== 基础用法：单个图标合成 =====
const iconFactory = new IconFactory()

const img1 = await iconFactory.create({
  bgUrl: '/icons/marker-bg.png',
  text: 'A01',
  fontSize: 12,
  fontColor: '#fff',
})
viewer.entities.add({
  position: Cesium.Cartesian3.fromDegrees(116.3, 39.9),
  billboard: { image: img1, verticalOrigin: Cesium.VerticalOrigin.BOTTOM },
})

// ===== 性能优化用法：雪碧图 + imageSubRegion =====
// 场景：5 种状态的 POI 图标，合并成 1 张雪碧图 → 1 次 Draw Call
const { spriteUrl, regions } = await iconFactory.initSprite([
  { id: 'normal',  bgUrl: '/icons/poi-bg.png', text: '正常' },
  { id: 'warning', bgUrl: '/icons/poi-bg.png', text: '预警', fontColor: '#ff4444' },
  { id: 'alarm',   bgUrl: '/icons/poi-bg.png', text: '告警', fontColor: '#ff0000' },
  { id: 'offline', bgUrl: '/icons/poi-bg.png', text: '离线', fontColor: '#888888' },
  { id: 'repair',  bgUrl: '/icons/poi-bg.png', text: '维修', fontColor: '#ffaa00' },
], 32, 32, 16, 'poi-status')// maxCols=16 首次锁定列数，spriteId='poi-status'

// 用 BillboardCollection + 雪碧图渲染大量点位（1 次 Draw Call）
const billboards = viewer.scene.primitives.add(new Cesium.BillboardCollection())
for (const poi of poiList) {
  const region = regions.get(poi.status)!
  billboards.add({
    position: Cesium.Cartesian3.fromDegrees(poi.lng, poi.lat),
    image: spriteUrl,
    imageSubRegion: new Cesium.BoundingRectangle(region.x, region.y, region.w, region.h),
    width: 32,
    height: 32,
  })
}

// 后续追加新图标：只传新增的，接口语义清晰
const updated = await iconFactory.appendSprite([
  { id: 'testing', bgUrl: '/icons/poi-bg.png', text: '测试', fontColor: '#aa00ff' },
], 32, 32, 'poi-status')
// 获取最新 spriteUrl（cols 不变，旧图标坐标不受影响）
const { spriteUrl: newSpriteUrl, regions: newRegions } = updated
```

> **IconFactory vs PinBuilder 对比：**
> | | PinBuilder | IconFactory（自封装） |
> |---|---|---|
> | 底图形状 | 固定水滴形 | 任意图片（png/svg/Canvas） |
> | 文字叠加 | ✅ fromText / fromNumber | ✅ 任意字体/颜色/偏移 |
> | 图标内嵌 | ✅ fromMakiIconId / fromUrl | ✅ Canvas drawImage 嵌任意图 |
> | 雪碧图生成 | ❌ | ✅ 网格布局（自动换行，防过宽） |
> | 增量追加 | ❌ | ✅ appendSprite 只传新增图标，接口语义清晰 |
> | 配合 imageSubRegion | 不需要 | ✅ regions 自动计算坐标 |
> | 缓存 | 需自己实现 | 三层缓存（图片/图标/雪碧图） |
> | 依赖 | Cesium 内置 | 约 80 行代码，零依赖 |
> | 推荐场景 | 标准化 POI 编号标记 | 品牌图标、状态标记、多形状底图、性能优化 |

**④ 锚点与偏移——控制图标对齐位置**

```typescript
billboard: {
  image: '/icons/pin.png',
  // 水平锚点：LEFT / CENTER（默认） / RIGHT
  horizontalOrigin: Cesium.HorizontalOrigin.CENTER,
  // 垂直锚点：TOP / CENTER / BASELINE / BOTTOM（默认）
  // BOTTOM 使图标底部对准地理坐标点，适合"图钉"类图标
  verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
  // 像素偏移（屏幕坐标，x 向右，y 向下）
  // 配合 label 使用时常用于错开位置
  pixelOffset: new Cesium.Cartesian2(0, -10),
}
```

**⑤ 尺寸控制**

```typescript
billboard: {
  image: '/icons/marker.png',
  // 固定像素宽高（覆盖图片原始尺寸）
  width: 32,
  height: 32,
  // 整体缩放比例（与 width/height 叠加）
  scale: 1.5,
  // 随距离缩放：NearFarScalar(近距离, 近比例, 远距离, 远比例)
  // 近距离 150m 时 scale=2，远距离 8000km 时 scale=0.5
  scaleByDistance: new Cesium.NearFarScalar(1.5e2, 2.0, 8.0e6, 0.5),
}
```

**⑥ 可见性控制**

```typescript
billboard: {
  image: '/icons/marker.png',
  // 距离显示条件：只在 [min, max] 距离范围内显示
  distanceDisplayCondition: new Cesium.DistanceDisplayCondition(0, 50000),
  // 随距离透明度衰减
  translucencyByDistance: new Cesium.NearFarScalar(1.5e2, 1.0, 8.0e6, 0.0),
  // 直接控制显示/隐藏
  show: true,
}
```

**⑦ 旋转与朝向**

```typescript
billboard: {
  image: '/icons/arrow.png',
  // 图标旋转角度（弧度，顺时针）
  rotation: Cesium.Math.toRadians(45),
  // 旋转轴：默认绕屏幕 Z 轴旋转（始终朝向相机）
  // 设为 Cartesian3.UNIT_Z 可让图标绕地球 Z 轴旋转（朝向固定地理方向）
  alignedAxis: Cesium.Cartesian3.ZERO,  // ZERO = 默认屏幕对齐
}
```

**⑧ 深度偏移（eyeOffset）**

```typescript
billboard: {
  image: '/icons/marker.png',
  // 相机空间的偏移（x右, y上, z朝相机）
  // z 值为正时图标向相机前移，可避免被地形/建筑遮挡
  eyeOffset: new Cesium.Cartesian3(0, 0, -500),
}
```

**⑨ 大量 Billboard 的性能方案：BillboardCollection**

当需要渲染 **数百~数千个** Billboard 时，Entity 方式（每个点一个 Entity）性能差，应改用底层的 `BillboardCollection`：

```typescript
const billboards = viewer.scene.primitives.add(
  new Cesium.BillboardCollection()
)

// 批量添加（共享一次 GPU 上传）
const points = [
  { lng: 116.3, lat: 39.8 },
  { lng: 116.4, lat: 39.9 },
  // ...数千个点
]

for (const { lng, lat } of points) {
  billboards.add({
    position: Cesium.Cartesian3.fromDegrees(lng, lat),
    image: '/icons/marker.png',
    width: 24,
    height: 24,
    verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
  })
}

// 动态修改单个 billboard（直接操作引用，无需重建集合）
const b = billboards.add({ position: ..., image: '...' })
b.scale = 2.0          // 直接修改，高效
b.show = false
b.image = '/icons/selected.png'

// 移除
billboards.remove(b)
billboards.removeAll()
```

> **Draw Call 合并原理（不需要你手动控制）：**
>
> `BillboardCollection` 在每帧渲染时，会自动把集合内所有 billboard 按图片分组，**每组图片合并为一次 Draw Call**。你只管往集合里 `.add()`，合并是自动发生的。
>
> 唯一需要你配合的是：**尽量让多个点复用同一张图片**，这样所有点只产生 1 次 Draw Call。如果每个点用不同图片，就会退化为 N 次 Draw Call，合并优势消失。
>
> ```typescript
> // 好：所有点用同一张图，1 次 Draw Call
> for (const p of points) {
>   billboards.add({ position: ..., image: '/icons/marker.png' })
> }
>
> // 差：每个点图片不同，N 次 Draw Call（与 Entity 方式性能相近）
> for (const p of points) {
>   billboards.add({ position: ..., image: p.uniqueIconUrl })
> }
> // 解决方案：把多个图标合并成一张雪碧图，用 imageSubRegion 切分
> billboards.add({
>   position: ...,
>   image: '/icons/sprite.png',           // 所有图标共用一张图
>   imageSubRegion: new Cesium.BoundingRectangle(0, 0, 32, 32),  // 切取坐标
> })
> ```
>
> **性能对比：**
> | 方案 | 适用量级 | 说明 |
> |---|---|---|
> | Entity billboard | < 200 | 开发便捷，自动管理生命周期 |
> | BillboardCollection（单图） | 200 ~ 50000 | 1 次 Draw Call，性能最优 |
> | BillboardCollection（多图） | 200 ~ 10000 | N 次 Draw Call，用雪碧图优化 |
> | 超大量（> 5万） | — | 考虑 Cluster 聚合或自定义 Primitive |

**⑩ 聚合（Clustering）——超多点位的终极方案**

```typescript
const dataSource = new Cesium.CustomDataSource('pois')
viewer.dataSources.add(dataSource)

// 开启聚合
dataSource.clustering.enabled = true
dataSource.clustering.pixelRange = 50      // 50px 范围内的点聚合
dataSource.clustering.minimumClusterSize = 3  // 至少 3 个点才触发聚合

// 自定义聚合样式（可选）
dataSource.clustering.clusterEvent.addEventListener((clusteredEntities, cluster) => {
  cluster.billboard.show = true
  cluster.billboard.image = createClusterCanvas(clusteredEntities.length)
  cluster.label.show = false
})

// 添加大量点到该数据源
for (const poi of poiList) {
  dataSource.entities.add({
    position: Cesium.Cartesian3.fromDegrees(poi.lng, poi.lat),
    billboard: { image: '/icons/poi.png', width: 24, height: 24 },
  })
}
```
**⑪ Primitive 聚合方案——大数据量的高性能选择**

> **何时升级到本方案：** 数据量超过 2 万、需要高频更新（如实时设备位置），或需要完全自定义聚合气泡样式时，`dataSource.clustering` 的 Entity 渲染开销会成为瓶颈。此时将 **Supercluster 聚合算法** 与 **`BillboardCollection` 批量渲染**结合，可获得最佳性能。

**方案架构：**

```
原始数据（万级点位）
    ↓ Supercluster（JS 层四叉树空间分箱）
聚合结果（少量气泡 + 未聚合单点）
    ↓ BillboardCollection（所有点一次 Draw Call）
画面
```

**第一步：安装依赖**

```bash
npm install supercluster
npm install -D @types/supercluster
```

当数据量超过 2 万、需要高频更新（如实时设备位置），或需要完全自定义聚合气泡样式时，`dataSource.clustering` 的 Entity 渲染开销会成为瓶颈。此时可以将**聚合算法**（Supercluster）与 **Primitive 批量渲染**（`BillboardCollection`）结合，获得最佳性能。

**方案架构：**

```
原始数据（万级点位）
    ↓ Supercluster（JS 层空间分箱聚合）
聚合结果（少量聚合点 + 未聚合单点）
    ↓ BillboardCollection（一次 Draw Call 渲染）
画面
```

**第一步：安装 Supercluster**

```bash
npm install supercluster
npm install -D @types/supercluster
```

**第二步：实现聚合管理器**

```typescript
import Supercluster from 'supercluster'
import type { ClusterFeature, PointFeature } from 'supercluster'

interface PoiItem {
  id: string
  lng: number
  lat: number
  [key: string]: unknown
}

type PoiFeature = PointFeature<PoiItem>

class PrimitiveClusterManager {
  private _viewer: Cesium.Viewer
  private _billboards: Cesium.BillboardCollection
  private _index: Supercluster<PoiItem>
  private _points: PoiFeature[] = []
  private _removeListener: (() => void) | null = null
  // Bug 8 修复：按 count 缓存 Canvas，避免每帧重建
  private _canvasCache = new Map<number, HTMLCanvasElement>()

  constructor(viewer: Cesium.Viewer, options?: Supercluster.Options) {
    this._viewer = viewer
    this._billboards = viewer.scene.primitives.add(new Cesium.BillboardCollection())
    this._index = new Supercluster<PoiItem>({
      radius: 60,
      maxZoom: 20,
      ...options,
    })
  }

  /** 加载数据，建立 Supercluster 索引并启动监听 */
  load(data: PoiItem[]) {
    // Bug 4 修复：type 字段加 as const，确保 TS 收窄为字面量类型
    this._points = data.map(item => ({
      type: 'Feature' as const,
      geometry: { type: 'Point' as const, coordinates: [item.lng, item.lat] },
      properties: { id: item.id, ...item },
    }))
    this._index.load(this._points)
    this._setupCameraListener()
    this._render()
  }

  /** 监听相机 moveEnd（视野稳定后才重算，避免拖拽时高频触发） */
  private _setupCameraListener() {
    if (this._removeListener) {
      this._removeListener()
    }
    // Bug 1 修复：addEventListener 直接返回移除函数，无需再包一层 () =>
    this._removeListener = this._viewer.camera.moveEnd.addEventListener(
      () => this._render()
    )
  }

  /** 核心渲染：根据当前视野 + zoom 获取聚合结果，刷新 BillboardCollection */
  private _render() {
    const scene  = this._viewer.scene
    const camera = this._viewer.camera

    const rect = camera.computeViewRectangle(scene.globe.ellipsoid)
    if (!rect) return

    const west  = Cesium.Math.toDegrees(rect.west)
    const south = Cesium.Math.toDegrees(rect.south)
    const east  = Cesium.Math.toDegrees(rect.east)
    const north = Cesium.Math.toDegrees(rect.north)

    // Bug 7 修复：height 限制最小值 1，防止 log2(Infinity) 或 NaN
    const height = Math.max(camera.positionCartographic.height, 1)
    const zoom   = Math.round(Math.log2(6378137 / height) + 1)
    const clampedZoom = Math.max(0, Math.min(20, zoom))

    const clusters = this._index.getClusters([west, south, east, north], clampedZoom)

    this._billboards.removeAll()

    for (const feature of clusters) {
      const [lng, lat] = feature.geometry.coordinates

      // Bug 10 修复：通过 props.cluster 收窄类型，避免 TS 类型报错
      if (feature.properties?.cluster === true) {
        const clusterFeature = feature as ClusterFeature<PoiItem>
        const count     = clusterFeature.properties.point_count
        const clusterId = clusterFeature.properties.cluster_id

        this._billboards.add({
          position: Cesium.Cartesian3.fromDegrees(lng, lat),
          image: this._createClusterCanvas(count),   // Bug 8：已缓存，不重复创建
          verticalOrigin: Cesium.VerticalOrigin.CENTER,
          id: { type: 'cluster', clusterId, count },
        })
      } else {
        const pointFeature = feature as PointFeature<PoiItem>
        this._billboards.add({
          position: Cesium.Cartesian3.fromDegrees(lng, lat),
          image: '/icons/poi.png',
          width: 32,
          height: 32,
          verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
          id: { type: 'single', data: pointFeature.properties },
        })
      }
    }

    // Bug 9 修复：requestRenderMode 下手动触发重绘
    this._viewer.scene.requestRender()
  }

  /**
   * 动态生成聚合气泡图标。
   * Bug 8 修复：按 count 缓存 Canvas，相同数量复用同一对象，避免每帧 GC。
   * count > 999 统一用 key=1000 缓存，显示 "999+"。
   */
  private _createClusterCanvas(count: number): HTMLCanvasElement {
    const cacheKey = count > 999 ? 1000 : count
    if (this._canvasCache.has(cacheKey)) return this._canvasCache.get(cacheKey)!

    const size   = count < 10 ? 40 : count < 100 ? 48 : 56
    const canvas = document.createElement('canvas')
    canvas.width  = size
    canvas.height = size
    const ctx = canvas.getContext('2d')!
    // 外圆（半透明光晕）
    ctx.beginPath()
    ctx.arc(size / 2, size / 2, size / 2, 0, Math.PI * 2)
    ctx.fillStyle = 'rgba(30, 120, 255, 0.35)'
    ctx.fill()
    // 内圆（实色）
    ctx.beginPath()
    ctx.arc(size / 2, size / 2, size / 2 - 6, 0, Math.PI * 2)
    ctx.fillStyle = 'rgba(30, 120, 255, 0.85)'
    ctx.fill()
    // 数字
    ctx.fillStyle = '#fff'
    ctx.font = `bold ${size > 48 ? 16 : 13}px sans-serif`
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillText(count > 999 ? '999+' : String(count), size / 2, size / 2)

    this._canvasCache.set(cacheKey, canvas)
    return canvas
  }

  /**
   * 点击聚合气泡时展开。
   * Bug 6 修复：直接以聚合点的坐标（质心）为中心飞行，不再依赖 getLeaves。
   */
  expandCluster(clusterId: number, clusterLng: number, clusterLat: number) {
    const expansionZoom = this._index.getClusterExpansionZoom(clusterId)
    const clampedZoom   = Math.max(0, Math.min(20, expansionZoom))
    // zoom → 相机高度（粗略反算）
    const targetHeight  = 6378137 / Math.pow(2, clampedZoom - 1)
    this._viewer.camera.flyTo({
      destination: Cesium.Cartesian3.fromDegrees(clusterLng, clusterLat, targetHeight),
      duration: 0.8,
    })
  }

  /** 销毁：移除相机监听和图元 */
  destroy() {
    if (this._removeListener) this._removeListener()
    this._viewer.scene.primitives.remove(this._billboards)
  }
}
```

**折线与多边形：**
```typescript
// 折线
viewer.entities.add({
  polyline: {
    positions: Cesium.Cartesian3.fromDegreesArray([
      116.3, 39.8, 116.4, 39.9, 116.5, 39.85
    ]),
    width: 3,
    material: Cesium.Color.RED,
    clampToGround: true,        // 贴地（v1.118 推荐用此方式）
  },
})

// 多边形
viewer.entities.add({
  polygon: {
    hierarchy: Cesium.Cartesian3.fromDegreesArray([
      116.3, 39.8, 116.5, 39.8, 116.5, 40.0, 116.3, 40.0
    ]),
    material: new Cesium.ColorMaterialProperty(
      new Cesium.Color(1, 0, 0, 0.5)
    ),
    outline: true,
    outlineColor: Cesium.Color.RED,
    outlineWidth: 2,
    perPositionHeight: true,          // 每个点独立高度
    extrudedHeight: 1000,             // 拉伸高度（变成 3D 体）
  },
})
```

**模型加载：**
```typescript
viewer.entities.add({
  position: Cesium.Cartesian3.fromDegrees(116.397, 39.907, 0),
  model: {
    uri: '/models/airplane.glb',
    scale: 1.0,
    minimumPixelSize: 64,
    maximumScale: 100,
    silhouetteColor: Cesium.Color.WHITE,     // 描边色
    silhouetteSize: 1,                       // 描边大小
    color: Cesium.Color.WHITE.withAlpha(0.8), // 整体颜色/透明度
    runAnimations: true,                      // 运行动画
  },
})
```

**路径轨迹（动态）：**
```typescript
const startTime = Cesium.JulianDate.fromIso8601('2024-06-01T00:00:00Z')
const stopTime = Cesium.JulianDate.fromIso8601('2024-06-01T00:01:00Z')

// 配置时钟范围
viewer.clock.startTime = startTime.clone()
viewer.clock.stopTime = stopTime.clone()
viewer.clock.currentTime = startTime.clone()
viewer.clock.clockRange = Cesium.ClockRange.LOOP_STOP
viewer.clock.multiplier = 1
viewer.clock.shouldAnimate = true
viewer.timeline.zoomTo(startTime, stopTime)

// 构建 SampledPositionProperty，逐帧采样位置
const positionProperty = new Cesium.SampledPositionProperty()

// 示例：每隔 15 秒添加一个采样点
const sampledCoords = [
  { seconds: 0,  lng: 116.30, lat: 39.80 },
  { seconds: 15, lng: 116.35, lat: 39.85 },
  { seconds: 30, lng: 116.40, lat: 39.90 },
  { seconds: 45, lng: 116.45, lat: 39.85 },
  { seconds: 60, lng: 116.50, lat: 39.80 },
]
for (const { seconds, lng, lat } of sampledCoords) {
  const time = Cesium.JulianDate.addSeconds(startTime, seconds, new Cesium.JulianDate())
  positionProperty.addSample(time, Cesium.Cartesian3.fromDegrees(lng, lat, 1000))
}

viewer.entities.add({
  position: positionProperty,
  // 可选：让模型自动朝向飞行方向
  // orientation: new Cesium.VelocityOrientationProperty(positionProperty),
  path: {
    resolution: 1,        // 插值精度（秒）
    material: Cesium.Color.YELLOW,
    width: 3,
    leadTime: 0,          // 显示前方轨迹的秒数（0 = 不显示）
    trailTime: 60,        // 显示历史轨迹的秒数
  },
  point: { pixelSize: 8, color: Cesium.Color.YELLOW },
})
```


### 3.4.4 Entity 的 CRUD

```typescript
// 增
const entity = viewer.entities.add({ /* ... */ })

// 查
const found = viewer.entities.getById('my-id')     // 按 id 查找

// 删
viewer.entities.remove(entity)                       // 移除此实体
viewer.entities.removeById('my-id')                  // 按 id 移除
viewer.entities.removeAll()                          // 移除全部

// 改（修改属性会自动更新渲染）
entity.billboard!.scale = 1.5                        // TypeScript 需要非空断言
entity.position = Cesium.Cartesian3.fromDegrees(117, 40, 0)

// 可见性控制（show 是可读写属性）
entity.show = false
```

## 3.5 Primitive — 底层图元（高性能）

Primitive 是比 Entity **更底层**的 API，性能更好、更灵活，但写法复杂。适合大批量数据（数万个点、数千个多边形）。

### 3.5.1 Geometry + Appearance 模式

```typescript
// 创建几何
const geometry = new Cesium.PolygonGeometry({
  polygonHierarchy: new Cesium.PolygonHierarchy(
    Cesium.Cartesian3.fromDegreesArray([...])
  ),
  perPositionHeight: true,
})

// 创建图元
const primitive = new Cesium.Primitive({
  geometryInstances: new Cesium.GeometryInstance({
    geometry: geometry,
    id: 'my-polygon',
    attributes: {
      color: Cesium.ColorGeometryInstanceAttribute.fromColor(
        Cesium.Color.RED.withAlpha(0.5)
      ),
    },
  }),
  appearance: new Cesium.PerInstanceColorAppearance({
    translucent: true,
    closed: true,
  }),
})

// 添加到场景
viewer.scene.primitives.add(primitive)
```

### 3.5.2 Entity vs Primitive 对比

| 维度 | Entity | Primitive |
|------|--------|-----------|
| 易用性 | ⭐⭐⭐⭐⭐ 极高 | ⭐⭐ 较低 |
| 性能 | ⭐⭐⭐ 适合少量（<1000） | ⭐⭐⭐⭐⭐ 适合大量 |
| 动态更新 | ✅ 自动 | ❌ 需手动重建 |
| 动画/时间线 | ✅ 原生支持 | ❌ 需自行实现 |
| 拾取交互 | ✅ 方便 | ⚠️ 较复杂 |
| 自定义渲染 | ❌ 受限于 Entity 类型 | ✅ 自由度极高 |

> 💡 **Primitive 的深入用法见 [07-渲染原语.md](./07-渲染原语.md)**，包括 GeometryInstance 多实例、集合类（Billboard/Label/Point 集合）、GroundPrimitive、ClassificationPrimitive 等完整体。

## 3.6 DataSource — 数据源管理

用于管理外部数据文件（GeoJSON、KML、CZML、GPX）。

```typescript
// 加载 GeoJSON
const geoJsonPromise = Cesium.GeoJsonDataSource.load('/path/to/data.geojson', {
  stroke: Cesium.Color.RED,
  fill: Cesium.Color.RED.withAlpha(0.3),
  strokeWidth: 3,
  markerSize: 12,
  clampToGround: true,
})
viewer.dataSources.add(geoJsonPromise)

// 加载 KML
const kmlPromise = Cesium.KmlDataSource.load('/path/to/data.kml')
viewer.dataSources.add(kmlPromise)

// 加载 CZML（动态数据）
const czmlPromise = Cesium.CzmlDataSource.load('/path/to/data.czml')
viewer.dataSources.add(czmlPromise)

// 移除数据源
viewer.dataSources.remove(dataSource, true)  // 第二个参数：是否销毁
viewer.dataSources.removeAll(true)
```

## 3.7 坐标转换工具（Utils 封装建议）

将常用转换封装为工具函数，项目中高频使用：

```typescript
// cesium/utils.ts
import * as Cesium from 'cesium'

/** 经纬度转 Cartesian3 */
export function deg2cart(lng: number, lat: number, height = 0) {
  return Cesium.Cartesian3.fromDegrees(lng, lat, height)
}

/** Cartesian3 转经纬度（角度制） */
export function cart2deg(cartesian: Cesium.Cartesian3) {
  // fromCartesian 返回的 Cartographic，其 longitude/latitude 单位是弧度而非角度
  const cartographic = Cesium.Cartographic.fromCartesian(cartesian)
  return {
    // 需要用 toDegrees 将弧度转为日常使用的角度制经纬度
    lng: Cesium.Math.toDegrees(cartographic.longitude),
    lat: Cesium.Math.toDegrees(cartographic.latitude),
    height: cartographic.height, // height 本身就是米，无需转换
  }
}

/** 经纬度数组转 Cartesian3 数组 */
export function degs2carts(coords: number[]) {
  return Cesium.Cartesian3.fromDegreesArray(coords)
}

/** 经纬度+高度数组转 Cartesian3 数组 */
export function degsHeights2carts(coords: number[]) {
  return Cesium.Cartesian3.fromDegreesArrayHeights(coords)
}

/** 计算两点间距离（米） */
export function distance(pos1: Cesium.Cartesian3, pos2: Cesium.Cartesian3) {
  return Cesium.Cartesian3.distance(pos1, pos2)
}
```

## 3.8 常用工具类速查

| 类名 | 用途 |
|------|------|
| `Cartesian3` | 3D 笛卡尔坐标（地心坐标） |
| `Cartographic` | 经纬度高度 |
| `Cartesian2` | 屏幕 2D 坐标 |
| `Math` | 数学工具（`toRadians`、`toDegrees`、`clamp`...） |
| `JulianDate` | 天文时间（Cesium 时间系统） |
| `Iso8601` | ISO8601 时间常量 |
| `Color` | 颜色工具（`RED`、`fromCssColorString`...） |
| `BoundingSphere` | 包围球 |
| `Rectangle` | 矩形范围（经纬度） |
| `NearFarScalar` | 距离缩放因子 |
| `DistanceDisplayCondition` | 可见距离条件 |
| `Matrix4` | 4x4 变换矩阵 |
| `Quaternion` | 四元数（旋转） |
| `HeadingPitchRoll` | 朝向角（航偏/俯仰/翻滚） |
| `Ray` | 射线（用于拾取检测） |
| `IntersectionTests` | 交叉检测工具 |

## 3.9 时间系统详解

Cesium 的时间系统围绕 `Clock` + `JulianDate` 构建，是动态场景的灵魂。

### 3.9.1 JulianDate

> **为什么用 JulianDate 而不是 JS Date？**
> JS 的 `Date` 精度只到毫秒，而 Cesium 的动态场景（卫星轨道、飞行动画）需要**微秒级精度**。
> JulianDate 基于 Julian Day Number（儒略日），是天文领域的标准时间表示，精度远超毫秒。
> **Cesium 内部所有时间参数都只接受 JulianDate**，所以必须转换。

**典型使用场景：**

| 场景 | 说明 |
|------|------|
| 设置动画时间范围 | 定义 `startTime` / `stopTime` 控制 Clock 播放区间 |
| 计算时间差 | 判断两个时刻间隔多少秒，用于动画插值 |
| 与后端 API 交互 | 后端返回 ISO8601 字符串，前端转为 JulianDate 驱动场景 |
| 时序数据关联 | SampledProperty 添加采样点时，时间轴必须是 JulianDate |

```typescript
import { JulianDate, ClockRange, ClockStep } from "cesium";

// ========== 创建 ==========

// 从 ISO8601 字符串创建（最常用，后端接口通常返回这种格式）
const date = JulianDate.fromIso8601("2025-06-15T12:00:00Z");

// 获取当前时间
const now = JulianDate.now();

// ========== 转换为其他格式 ==========

// 转回 ISO8601 字符串 → 传给后端 API
const isoStr = JulianDate.toIso8601(date);
// "2025-06-15T12:00:00Z"

// 转为 JS Date → 用于 UI 显示（如日期选择器）
const jsDate = JulianDate.toDate(date);

// 转为格里高利历 → 获取年月日时分秒等字段
const gregorian = JulianDate.toGregorianDate(date);
// { year: 2025, month: 6, day: 15, hour: 12, minute: 0, second: 0, millisecond: 0 }

// ========== 运算（注意：结果需传入第三个参数，避免频繁 GC） ==========

// 场景：计算 1 小时后的时刻（如飞行航段到达时间）
const r = new JulianDate();
JulianDate.addSeconds(date, 3600, r);  // +3600 秒 = +1 小时
JulianDate.addMinutes(date, 30, r);    // +30 分钟
JulianDate.addHours(date, 24, r);      // +24 小时

// 计算两个时刻的差值（如计算飞行时长）
const start = JulianDate.fromIso8601("2025-06-15T08:00:00Z");
const stop  = JulianDate.fromIso8601("2025-06-15T14:30:00Z");
const diffSeconds = JulianDate.secondsDifference(stop, start); // 23400 秒 = 6.5 小时
const diffDays = JulianDate.daysDifference(stop, start);       // ≈ 0.27 天

// ========== 比较（用于条件判断） ==========

// 场景：判断当前时间是否在某个区间内（如活动是否已结束）
const deadline = JulianDate.fromIso8601("2025-12-31T23:59:59Z");
if (JulianDate.lessThan(now, deadline)) {
  console.log("活动尚未结束");
}

// 排序用：返回 -1 / 0 / 1
JulianDate.compare(date, stop);

// 判等
JulianDate.equals(date, stop);

// ========== 完整示例：设置一天的动画时间范围 ==========

const dayStart = JulianDate.fromIso8601("2025-06-15T00:00:00Z");
const dayEnd   = JulianDate.fromIso8601("2025-06-16T00:00:00Z");

viewer.clock.startTime = dayStart;
viewer.clock.stopTime  = dayEnd;
viewer.clock.currentTime = dayStart;
viewer.clock.clockRange = ClockRange.LOOP_STOP; // 到终点后循环
viewer.clock.multiplier = 3600; // 1 秒现实 = 1 小时场景时间（24 秒播完一天）
viewer.clock.shouldAnimate = true;
```

### 3.9.2 Clock 配置

> **Clock 是 Cesium 动态场景的"心脏"**，它控制场景时间如何流动。
> `Viewer` 默认创建一个 `Clock`，通过 `viewer.clock` 访问。
> 所有 `Entity` 的时序属性（如 `SampledPositionProperty`）都由 Clock 驱动求值。

**ClockRange 三种模式对比：**

| ClockRange | 到达 stopTime 后的行为 | 适用场景 |
|------------|----------------------|---------|
| `UNBOUNDED` | 无限继续推进时间 | 实时监控（如卫星追踪），不需要固定结束时间 |
| `CLAMPED` | 停止动画，`shouldAnimate` 自动变 false | 播放一段固定时长的动画（如航班回放），播完即停 |
| `LOOP_STOP` | 回到 startTime 重新播放 | 循环演示（如 24 小时日照变化循环展示） |

**ClockStep 三种步进模式对比：**

| ClockStep | 时间推进方式 | 适用场景 |
|-----------|------------|---------|
| `SYSTEM_CLOCK` | 实时，1:1 跟随墙钟 | 实时监控场景 |
| `SYSTEM_CLOCK_MULTIPLIER`（**默认**） | 墙钟 × multiplier | 加速/减速回放，最常用 |
| `TICK_DEPENDENT` | 每帧固定步进 × multiplier | 需要帧率无关的匀速动画（如录帧渲染） |

```typescript
import { ClockRange, ClockStep, JulianDate } from "cesium";

// ========== 场景 1：航班轨迹回放（最常见） ==========
// 需求：回放一段 2 小时的航班，30 秒播完，播完停止

const flightStart = JulianDate.fromIso8601("2025-06-15T08:00:00Z");
const flightEnd   = JulianDate.fromIso8601("2025-06-15T10:00:00Z");
// 2 小时 = 7200 秒，30 秒播完 → multiplier = 7200 / 30 = 240
const multiplier = JulianDate.secondsDifference(flightEnd, flightStart) / 30;

viewer.clock.startTime = flightStart.clone();
viewer.clock.stopTime  = flightEnd.clone();
viewer.clock.currentTime = flightStart.clone();
viewer.clock.clockRange = ClockRange.CLAMPED;   // 播完停止
viewer.clock.multiplier = multiplier;            // 240x 加速
viewer.clock.clockStep = ClockStep.SYSTEM_CLOCK_MULTIPLIER;
viewer.clock.shouldAnimate = true;

// 让 Timeline 组件同步显示时间范围
viewer.timeline.zoomTo(flightStart, flightEnd);

// 监听每帧时间变化，可在 UI 上显示当前时刻
viewer.clock.onTick.addEventListener((clock) => {
  const current = JulianDate.toIso8601(clock.currentTime);
  // 更新 UI：document.getElementById('time-display').textContent = current
});

// ========== 场景 2：实时卫星追踪 ==========
// 需求：实时显示卫星位置，跟随墙钟

viewer.clock.clockRange = ClockRange.UNBOUNDED; // 无限推进
viewer.clock.clockStep = ClockStep.SYSTEM_CLOCK; // 1:1 实时
viewer.clock.multiplier = 1;
viewer.clock.shouldAnimate = true;

// ========== 场景 3：日照分析循环演示 ==========
// 需求：循环播放 24 小时日照变化，用于演示汇报

const dayStart = JulianDate.fromIso8601("2025-06-21T00:00:00Z");
const dayEnd   = JulianDate.fromIso8601("2025-06-22T00:00:00Z");

viewer.clock.startTime = dayStart.clone();
viewer.clock.stopTime  = dayEnd.clone();
viewer.clock.currentTime = dayStart.clone();
viewer.clock.clockRange = ClockRange.LOOP_STOP; // 循环
viewer.clock.multiplier = 2880; // 24h → 30s 播完 (86400/30)
viewer.clock.shouldAnimate = true;

// ========== 常用 API 补充 ==========

// 暂停 / 恢复
viewer.clock.shouldAnimate = false; // 暂停
viewer.clock.shouldAnimate = true;  // 恢复

// 跳转到指定时刻（如拖动进度条）
viewer.clock.currentTime = JulianDate.fromIso8601("2025-06-15T09:30:00Z");

// 获取当前播放进度
const totalSeconds = JulianDate.secondsDifference(
  viewer.clock.stopTime, viewer.clock.startTime
);
const elapsed = JulianDate.secondsDifference(
  viewer.clock.currentTime, viewer.clock.startTime
);
const progress = elapsed / totalSeconds; // 0~1
```

### 3.9.3 TimeInterval & Property

> **Property 是 Cesium 实现"时变数据"的核心机制。**
> 普通值（如 `color: Color.RED`）是静态的，而 Property 可以随时间变化。
> Entity 的几乎所有属性都可以接受 Property，这就是 Cesium 能做动态场景的关键。

**Property 类型一览及使用场景：**

| Property 类型 | 特点 | 典型使用场景 |
|--------------|------|-------------|
| `ConstantProperty` | 恒定值，不随时间变化 | 静态颜色、静态位置 |
| `SampledProperty` | 离散采样 + 自动插值 | 温度/速度等标量随时段变化 |
| `SampledPositionProperty` | 位置采样 + 插值 + 自动朝向 | 车辆/飞机/卫星轨迹回放 |
| `CallbackProperty` | 每帧回调求值 | 动态计算（实时距离、鼠标跟随） |
| `CompositeProperty` | 多个 Property 按时间段拼接 | 白天一种行为、夜晚另一种 |
| `TimeIntervalCollectionProperty` | 不同时间段不同值 | 分时段配置（如状态机） |
| `ReferenceProperty` | 引用另一个 Entity 的属性 | 多个实体共享同一位置 |
| `VelocityOrientationProperty` | 根据速度方向自动朝向 | 飞行器/车辆模型自动转向 |

```typescript
import {
  JulianDate, Cartesian3, SampledProperty, SampledPositionProperty,
  CallbackProperty, CompositeProperty, TimeIntervalCollectionProperty,
  ReferenceProperty, VelocityOrientationProperty, TimeInterval,
  TimeIntervalCollection, LagrangePolynomialApproximation, ExtrapolationType,
  Color, Cartographic
} from "cesium";

// ========== 1. SampledProperty：标量时变插值 ==========
// 场景：飞机飞行中高度随时间变化，给定几个关键点自动插值

const t0 = JulianDate.fromIso8601("2025-06-15T08:00:00Z");
const t1 = JulianDate.fromIso8601("2025-06-15T08:30:00Z");
const t2 = JulianDate.fromIso8601("2025-06-15T09:00:00Z");

const altitudeProp = new SampledProperty(Number);
altitudeProp.addSample(t0, 0);      // 起飞：地面
altitudeProp.addSample(t1, 10000);  // 30 分钟后：10000 米巡航高度
altitudeProp.addSample(t2, 0);      // 降落：地面

// 配置插值算法（默认线性，可改为拉格朗日多项式更平滑）
altitudeProp.setInterpolationOptions({
  interpolationDegree: 3,  // 3 次插值
  interpolationAlgorithm: LagrangePolynomialApproximation,
});

// 超出采样范围时的行为
altitudeProp.forwardExtrapolationType = ExtrapolationType.HOLD;  // 之后保持最后值
altitudeProp.backwardExtrapolationType = ExtrapolationType.NONE; // 之前无值

// 获取某时刻的高度
const altAtT1 = altitudeProp.getValue(t1); // 10000

// ========== 2. SampledPositionProperty：轨迹回放（最常用） ==========
// 场景：回放飞机从北京飞往上海的轨迹，给几个关键航路点自动插值

const beijing = Cartesian3.fromDegrees(116.4, 39.9, 0);
const midpoint = Cartesian3.fromDegrees(118.0, 35.0, 10000);  // 中间巡航点
const shanghai = Cartesian3.fromDegrees(121.5, 31.2, 0);

const positionProp = new SampledPositionProperty();
positionProp.addSample(t0, beijing);
positionProp.addSample(t1, midpoint);
positionProp.addSample(t2, shanghai);

// 批量添加（适合后端返回的轨迹数据）
// const times = [t0, t1, t2, ...];
// const positions = [beijing, midpoint, shanghai, ...];
// positionProp.addSamples(times, positions);

// 应用到 Entity
viewer.entities.add({
  name: "北京→上海航班",
  position: positionProp,
  orientation: new VelocityOrientationProperty(positionProp), // 模型自动朝向飞行方向
  point: { pixelSize: 10, color: Color.RED },
  path: {
    // 显示飞行轨迹线
    resolution: 60,  // 路径采样间隔（秒）
    material: Color.YELLOW.withAlpha(0.7),
    width: 2,
  },
  model: {
    uri: "/models/airplane.glb",
    minimumPixelSize: 64, // 缩小时仍可见
  },
});

// ========== 3. CallbackProperty：每帧动态计算 ==========
// 场景 A：实时显示两个目标之间的距离（随视角/位置变化）

const entityA = viewer.entities.add({
  position: Cartesian3.fromDegrees(116.4, 39.9),
  point: { pixelSize: 10, color: Color.RED },
});
const entityB = viewer.entities.add({
  position: Cartesian3.fromDegrees(121.5, 31.2),
  point: { pixelSize: 10, color: Color.BLUE },
});

const distanceProp = new CallbackProperty((time) => {
  const posA = entityA.position?.getValue(time);
  const posB = entityB.position?.getValue(time);
  if (!posA || !posB) return 0;
  return Cartesian3.distance(posA, posB); // 单位：米
}, false); // false = 返回值不可变（非 Cartesian3 等）

// 场景 B：让实体跟随鼠标移动
const mousePosition = new Cartesian3();
const handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas);
handler.setInputAction((movement) => {
  const cartesian = viewer.camera.pickEllipsoid(movement.endPosition);
  if (cartesian) Cartesian3.clone(cartesian, mousePosition);
}, Cesium.ScreenSpaceEventType.MOUSE_MOVE);

const followProp = new CallbackProperty((time, result) => {
  return Cartesian3.clone(mousePosition, result);
}, true); // true = 返回值是可变对象（Cartesian3），需 result 避免频繁 new

viewer.entities.add({
  position: followProp,
  point: { pixelSize: 15, color: Color.GREEN },
});

// ========== 4. TimeIntervalCollectionProperty：分时段配置 ==========
// 场景：卫星一天内不同时段状态不同（日照区/阴影区）

const statusProp = new TimeIntervalCollectionProperty();
statusProp.intervals.addInterval(TimeInterval.fromIso8601({
  iso8601: "2025-06-15T06:00:00Z/2025-06-15T18:00:00Z",  // 日照区
  data: "ILLUMINATED",
}));
statusProp.intervals.addInterval(TimeInterval.fromIso8601({
  iso8601: "2025-06-15T18:00:00Z/2025-06-16T06:00:00Z",  // 阴影区
  data: "ECLIPSED",
}));

// ========== 5. ReferenceProperty：引用其他 Entity 的属性 ==========
// 场景：编队飞行中，僚机引用长机位置 + 偏移

const leader = viewer.entities.add({
  name: "长机",
  position: positionProp, // SampledPositionProperty
  point: { pixelSize: 12, color: Color.RED },
});

// 僚机引用长机的位置（偏移需要在 CallbackProperty 中实现）
const wingmanPos = new CallbackProperty((time) => {
  const leaderPos = leader.position?.getValue(time);
  if (!leaderPos) return leaderPos;
  // 简单偏移：向右后方 100 米
  const offset = new Cartesian3(100, -100, 0);
  return Cartesian3.add(leaderPos, offset, new Cartesian3());
}, true);

viewer.entities.add({
  name: "僚机",
  position: wingmanPos,
  point: { pixelSize: 10, color: Color.BLUE },
});

// ========== 6. VelocityOrientationProperty：自动朝向飞行方向 ==========
// 场景：车辆/飞机模型需要自动朝向运动方向
// 已在上方 SampledPositionProperty 示例中展示
// 核心就一行：
new VelocityOrientationProperty(positionProp);
// 它会根据 positionProp 在相邻时刻的变化，自动计算朝向
// 让模型（如飞机、车辆）始终"面向"运动方向，无需手动计算 heading/pitch/roll
```

### 3.9.4 Spline

> **Spline（样条曲线）用于在离散点之间生成平滑曲线。**
> 虽然 `SampledPositionProperty` 自带线性插值和拉格朗日插值，
> 但当你需要**自定义曲线**（如更平滑的轨迹、相机路径、自定义动画）时，Spline 提供了更精细的控制。

**四种样条曲线对比：**

| Spline 类型 | 特点 | 适用场景 |
|------------|------|---------|
| `LinearSpline` | 线性连接，无平滑 | 简单折线路径，调试用 |
| `HermiteSpline` | 埃尔米特插值，可控制切线方向 | 需要精确控制曲线方向的路径 |
| `CatmullRomSpline` | 过所有控制点的平滑曲线 | **最常用**，轨迹/相机路径，无需手动指定切线 |
| `ConstantSpline` | 阶梯函数，不插值 | 离散状态切换（如信号灯） |

```typescript
import {
  CatmullRomSpline, HermiteSpline, LinearSpline,
  Cartesian3, JulianDate, Math as CesiumMath
} from "cesium";

// ========== 场景 1：CatmullRomSpline 生成平滑巡航路径 ==========
// 需求：给定几个航路点，生成平滑飞行路径（比 SampledPositionProperty 的线性插值更平滑）

const waypoints = [
  Cartesian3.fromDegrees(116.4, 39.9, 5000),  // 北京
  Cartesian3.fromDegrees(117.0, 37.0, 8000),  // 济南方向
  Cartesian3.fromDegrees(118.0, 35.0, 10000), // 中间点
  Cartesian3.fromDegrees(120.0, 32.0, 8000),  // 无锡方向
  Cartesian3.fromDegrees(121.5, 31.2, 5000),  // 上海
];

const catmullRom = new CatmullRomSpline({
  times: [0, 1, 2, 3, 4],    // 每个点对应的参数时间（需单调递增）
  points: waypoints,
});

// 在任意参数位置取点（0~4 之间连续，自动平滑插值）
const midPoint = catmullRom.evaluate(1.5);  // 第 1~2 个航路点之间的平滑中点

// 批量生成路径上的采样点（如用于绘制轨迹线或创建 Entity path）
const pathPoints: Cartesian3[] = [];
for (let t = 0; t <= 4; t += 0.01) {
  pathPoints.push(catmullRom.evaluate(t, new Cartesian3()));
}

// 将路径点添加为折线实体
viewer.entities.add({
  polyline: {
    positions: pathPoints,
    width: 3,
    material: Color.CYAN,
  },
});

// ========== 场景 2：HermiteSpline 控制相机漫游路径 ==========
// 需求：相机漫游时，需要精确控制每个节点的"飞入/飞出方向"

const camPos0 = Cartesian3.fromDegrees(116.4, 39.9, 2000);
const camPos1 = Cartesian3.fromDegrees(117.0, 38.0, 3000);

// 切线方向控制曲线的"弯曲方向"和"弯曲程度"
const tangent0 = Cartesian3.fromDegrees(116.5, 39.5, 2000);  // 从北京向东南飞出
const tangent1 = Cartesian3.fromDegrees(117.5, 37.5, 3000);  // 向西北飞入下一站

const hermite = HermiteSpline.createNaturalCubic({
  times: [0, 1],
  points: [camPos0, camPos1],
  // inTangents / outTangents 可选，不指定时自动计算自然三次样条
});

// 也可以手动指定切线（更精确控制）
const hermiteManual = new HermiteSpline({
  times: [0, 1],
  points: [camPos0, camPos1],
  inTangents: [tangent0],
  outTangents: [tangent1],
});

// 用 Spline 驱动相机飞行
let splineT = 0;
viewer.clock.onTick.addEventListener((clock) => {
  if (splineT > 1) return;
  splineT += 0.005; // 控制漫游速度
  const pos = hermiteManual.evaluate(splineT);
  viewer.camera.setView({
    destination: pos,
    orientation: {
      heading: CesiumMath.toRadians(0),
      pitch: CesiumMath.toRadians(-30),
      roll: 0,
    },
  });
});

// ========== 场景 3：LinearSpline 快速调试折线路径 ==========

const linear = new LinearSpline({
  times: [0, 1, 2],
  points: [
    Cartesian3.fromDegrees(116.0, 39.0),
    Cartesian3.fromDegrees(117.0, 38.0),
    Cartesian3.fromDegrees(118.0, 37.0),
  ],
});
// evaluate 只做线性插值，适合调试时确认航路点顺序是否正确

// ========== 补充：Spline 与 SampledPositionProperty 的区别 ==========
// - SampledPositionProperty：与 Clock 绑定，时间轴是 JulianDate，适合 Entity 动画
// - Spline：参数化曲线，时间轴是 0~N 的数值，适合自定义路径计算
// 如果只是简单的轨迹回放，用 SampledPositionProperty 就够了
// 如果需要自定义曲线形状、离线预计算路径、驱动相机漫游等，用 Spline 更灵活
```

## 3.10 Core Utilities（核心工具）

### Resource（HTTP 客户端）

> **Resource 是 Cesium 内置的 HTTP 客户端**，几乎所有远程数据加载（GeoJSON、3D Tiles、影像等）底层都用它。
> 相比 `fetch`，Resource 的优势在于：URL 模板替换、自动重试、请求头复用、与 Cesium 数据源无缝衔接。

**典型使用场景：**

| 场景 | 说明 |
|------|------|
| 加载自定义 GeoJSON / TopoJSON | 后端 API 返回区域数据，用 Resource 请求后交给 GeoJsonDataSource |
| 瓦片地图模板 URL | 瓦片服务 URL 含 `{z}/{x}/{y}` 占位符，Resource 自动替换 |
| 带鉴权的 API 请求 | 统一配置 Authorization header，避免每个请求重复设置 |
| 加载远程配置文件 | 启动时拉取 JSON 配置（相机初始位置、图层列表等） |
| POST 数据到后端 | 如保存标注、提交测量结果 |

```typescript
import { Resource, GeoJsonDataSource } from "cesium";

// ========== 场景 1：一次性请求（静态方法） ==========
// 适合简单的 GET 请求，无需复用配置

// 拉取 JSON 配置
const config = await Resource.fetchJson({ url: "https://api.example.com/config" });
console.log(config.mapCenter); // 使用返回的配置

// 拉取纯文本（如自定义着色器代码）
const shaderCode = await Resource.fetchText({ url: "/shaders/custom.glsl" });

// 拉取二进制数据（如自定义格式的地形数据）
const blob = await Resource.fetchBlob({ url: "/data/terrain.bin" });

// 拉取图片（如自定义图层图标）
const img = await Resource.fetchImage({ url: "/icons/marker.png" });

// ========== 场景 2：Resource 实例 + URL 模板（瓦片服务最常用） ==========
// 需求：请求高德瓦片，URL 格式为 https://wprd0x.is.autonavi.com/appmaptile?z={z}&x={x}&y={y}

const tileResource = new Resource({
  url: "https://wprd0x.is.autonavi.com/appmaptile?z={z}&x={x}&y={y}",
  // templateValues 会替换 URL 中的 {key} 占位符
});

// 为每个瓦片生成独立 URL（不修改原始 resource）
const tileUrl = tileResource.getDerivedResource({
  templateValues: { z: "10", x: "512", y: "384" },
}).url;
// "https://wprd0x.is.autonavi.com/appmaptile?z=10&x=512&y=384"

// ========== 场景 3：带鉴权的 API 实例（复用配置） ==========
// 需求：多个 API 共用同一个 base URL 和 token，避免每次都写 header

const api = new Resource({
  url: "https://api.example.com/{version}/{z}/{x}/{y}",
  templateValues: { version: "v2" },
  headers: { "Authorization": "Bearer your-token-here" },
  retryAttempts: 3,         // 失败自动重试 3 次
  retryDelay: 1000,         // 重试间隔 1 秒
});

// 查询参数
api.setQueryParameters({ key: "your-api-key" });

// 派生具体请求
const tile10 = api.getDerivedResource({
  templateValues: { z: "10", x: "512", y: "384" },
});

// GET 请求
const data = await tile10.fetchJson();

// POST 请求（如保存标注数据）
const saveResult = await api.post(
  JSON.stringify({ name: "标注点", lng: 116.4, lat: 39.9 }),
  { headers: { "Content-Type": "application/json" } },
);

// ========== 场景 4：Resource + DataSource（最常见组合） ==========
// 需求：从后端 API 加载 GeoJSON 并渲染

const geoJsonResource = new Resource({
  url: "https://api.example.com/regions/beijing",
  headers: { "Authorization": "Bearer token" },
  queryParameters: { detail: "full" },
});

const dataSource = await GeoJsonDataSource.load(geoJsonResource, {
  stroke: Cesium.Color.BLUE,
  fill: Cesium.Color.BLUE.withAlpha(0.3),
  strokeWidth: 2,
});
viewer.dataSources.add(dataSource);
viewer.zoomTo(dataSource);

// ========== 补充：Resource vs fetch ==========

// | 特性 | Resource | fetch |
// |------|----------|-------|
// | URL 模板替换 | ✅ {z}/{x}/{y} 自动替换 | ❌ 需手动拼接 |
// | 自动重试 | ✅ retryAttempts | ❌ 需自己实现 |
// | 与 DataSource 衔接 | ✅ 直接传入 load() | ❌ 需先 fetch 再解析 |
// | 请求头复用 | ✅ 实例级配置 | ❌ 每次都要写 |
// | 通用性 | Cesium 专用 | 通用标准 |
```

### Event

> **Cesium 的 Event 是自实现的发布/订阅系统**，不是 DOM 事件。
> 它贯穿 Cesium 整个架构：Clock 的 `onTick`、Entity 的 `onChange`、Scene 的 `preRender` 等都是 Event 实例。
> 理解 Event 才能正确监听和响应 Cesium 内部状态变化。

**典型使用场景：**

| 场景 | 说明 |
|------|------|
| 监听 Clock tick | 每帧执行逻辑（更新 UI 时间、计算距离） |
| 监听场景渲染 | `preRender` / `postRender` 做帧级处理 |
| 自定义事件系统 | 业务模块间解耦通信（如标注完成事件通知列表刷新） |
| 批量管理事件监听 | EventHelper 统一注册/清理，避免内存泄漏 |

```typescript
import { Event, EventHelper } from "cesium";

// ========== 基础用法：创建自定义事件 ==========

// 场景：标注完成后通知其他模块
const onAnnotationAdded = new Event();

// 注册监听（返回取消函数）
const removeListener = onAnnotationAdded.addEventListener((annotation) => {
  console.log("新增标注:", annotation.name);
  // 通知列表组件刷新、保存到后端等
});

// 触发事件
onAnnotationAdded.raiseEvent({ name: "测试点", position: [116.4, 39.9] });

// 取消监听（防止内存泄漏）
removeListener();

// ========== 监听 Cesium 内置 Event ==========

// 场景 1：监听每帧 tick（最常用）
viewer.clock.onTick.addEventListener((clock) => {
  // 每帧执行的逻辑，如：
  // - 更新 HUD 上的当前时间
  // - 检测实体间距离
  // - 同步外部 UI 状态
});

// 场景 2：监听渲染前后
viewer.scene.preRender.addEventListener((scene) => {
  // 在渲染前修改状态（如动态调整材质参数）
});

viewer.scene.postRender.addEventListener((scene) => {
  // 在渲染后读取帧状态（如截图）
});

// 场景 3：监听 Entity 属性变化
const entity = viewer.entities.add({
  position: Cartesian3.fromDegrees(116.4, 39.9),
  point: { pixelSize: 10, color: Color.RED },
});
entity.definitionChanged.addEventListener((changedEntity, propertyName, newValue, oldValue) => {
  console.log(`属性 ${propertyName} 从 ${oldValue} 变为 ${newValue}`);
});

// ========== EventHelper：批量管理事件监听 ==========
// 场景：一个模块需要监听多个事件，统一清理避免遗漏

const helper = new EventHelper();

helper.add(viewer.clock.onTick, (clock) => {
  // 处理 tick
});

helper.add(viewer.scene.postRender, (scene) => {
  // 处理渲染完成
});

helper.add(viewer.camera.changed, () => {
  // 处理相机变化
});

// 组件销毁时一次性清理所有监听（如 Vue/React 的 unmount）
helper.removeAll();

// ========== ⚠️ 常见陷阱：忘记移除监听导致内存泄漏 ==========

// 错误做法：直接 addEventListener 但不保存返回值
viewer.clock.onTick.addEventListener((clock) => {
  // 如果这个监听者在组件销毁时没有移除，会一直执行
  // 并且可能引用已销毁的组件变量，导致内存泄漏
});

// 正确做法：保存取消函数，组件销毁时调用
const tickRemove = viewer.clock.onTick.addEventListener((clock) => {
  // ...
});

// 组件销毁时
tickRemove(); // 或者用 EventHelper 统一管理
```

### Color 高级

> **Cesium 的 Color 内部使用 0~1 浮点数**（不是 0~255），支持 CSS 颜色字符串转换、HSL 创建、随机色、亮度调节等。
> 这些高级方法在动态可视化中非常实用，比如根据数值映射颜色、区分不同类别的标注点。

**典型使用场景：**

| 场景 | 用到的 API |
|------|-----------|
| 从 CSS 颜色值创建 | `Color.fromCssColorString()` |
| 根据数据值映射颜色（热力图） | `Color.fromHsl()` + 插值 |
| 批量生成不同颜色的标注 | `Color.fromRandom()` |
| 半透明效果（体积云、水波） | `.withAlpha()` |
| 高亮/暗化交互反馈 | `.brighten()` / `.darken()` |
| 字节值创建（与后端 0~255 对接） | `Color.fromBytes()` |

```typescript
import { Color, Math as CesiumMath } from "cesium";

// ========== 1. fromCssColorString：从前端颜色值创建 ==========
// 场景：用户在颜色选择器中选色，或从主题配置读取颜色

const themeColor = Color.fromCssColorString("#FF6B35");     // 十六进制
const rgba = Color.fromCssColorString("rgba(255, 107, 53, 0.8)"); // RGBA
const named = Color.fromCssColorString("steelblue");        // CSS 颜色名

// 应用到 Entity
viewer.entities.add({
  position: Cartesian3.fromDegrees(116.4, 39.9),
  point: {
    pixelSize: 12,
    color: themeColor,
  },
});

// ========== 2. fromHsl：色相映射（热力图/分级设色） ==========
// 场景：根据数据值（0~1）映射颜色，如温度热力图、风险等级

function valueToHeatColor(value: number): Color {
  // value: 0（冷/低）→ 1（热/高）
  // HSL 色相：0=红, 0.33=绿, 0.66=蓝
  // 热力图：蓝(0.66) → 绿(0.33) → 红(0)
  const hue = (1 - value) * 0.66;
  return Color.fromHsl(hue, 1.0, 0.5);
}

// 给不同温度的监测站着色
const stations = [
  { lng: 116.0, lat: 39.0, temp: 0.2 },  // 低温 → 偏蓝
  { lng: 117.0, lat: 38.0, temp: 0.5 },  // 中温 → 偏绿
  { lng: 118.0, lat: 37.0, temp: 0.9 },  // 高温 → 偏红
];

stations.forEach((s) => {
  viewer.entities.add({
    position: Cartesian3.fromDegrees(s.lng, s.lat),
    point: {
      pixelSize: 15,
      color: valueToHeatColor(s.temp),
    },
  });
});

// ========== 3. fromRandom：批量生成区分色 ==========
// 场景：多个区域/类别需要不同颜色，手动指定太麻烦

// 方式 1：完全随机
const randomColor = Color.fromRandom();

// 方式 2：限定范围（确保颜色不会太暗或太亮）
const regionColors = [1, 2, 3, 4, 5].map(() =>
  Color.fromRandom({
    minimumRed: 0.3, maximumRed: 0.9,
    minimumGreen: 0.3, maximumGreen: 0.9,
    minimumBlue: 0.3, maximumBlue: 0.9,
    alpha: 0.7,  // 半透明，避免遮挡地形
  })
);

// 为 5 个区域分配不同颜色
const regions = ["北京", "上海", "广州", "深圳", "成都"];
regions.forEach((name, i) => {
  viewer.entities.add({
    name,
    polygon: {
      hierarchy: /* ... */,
      material: regionColors[i],
    },
  });
});

// ========== 4. withAlpha：半透明效果 ==========
// 场景：区域边界半透明填充、水波纹效果、体积云

// 区域半透明填充
const fillMaterial = Color.BLUE.withAlpha(0.3);
// 边界线不透明
const outlineColor = Color.BLUE.withAlpha(1.0);

viewer.entities.add({
  polygon: {
    hierarchy: /* ... */,
    material: fillMaterial,         // 半透明填充
    outline: true,
    outlineColor: outlineColor,     // 不透明边框
  },
});

// ========== 5. brighten / darken：交互反馈 ==========
// 场景：鼠标悬停时高亮，离开时恢复

const normalColor = Color.fromCssColorString("#3498db");
const hoverColor = normalColor.brighten(0.4, new Color());  // 变亮 40%
const activeColor = normalColor.darken(0.3, new Color());   // 变暗 30%（按下状态）

let currentEntity: Cesium.Entity | null = null;

const handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas);
handler.setInputAction((movement) => {
  const picked = viewer.scene.pick(movement.endPosition);
  if (picked?.id) {
    // 悬停：变亮
    if (picked.id.point) picked.id.point.color = hoverColor;
    currentEntity = picked.id;
  } else if (currentEntity) {
    // 离开：恢复
    if (currentEntity.point) currentEntity.point.color = normalColor;
    currentEntity = null;
  }
}, Cesium.ScreenSpaceEventType.MOUSE_MOVE);

// ========== 6. fromBytes：对接后端 0~255 值 ==========
// 场景：后端返回 RGB 值是 0~255 整数（不是 0~1 浮点）

// 后端返回 { r: 255, g: 127, b: 80 }
const backendColor = Color.fromBytes(255, 127, 80); // 自动转为 0~1 内部表示

// 也可以带 alpha（0~255）
const withAlpha = Color.fromBytes(255, 127, 80, 200); // alpha = 200/255 ≈ 0.78

// ========== 补充：颜色插值（两个颜色之间过渡） ==========

// 场景：渐变色带，从蓝色过渡到红色
function lerpColor(start: Color, end: Color, t: number): Color {
  // t: 0 → start, 1 → end
  return new Color(
    CesiumMath.lerp(start.red, end.red, t),
    CesiumMath.lerp(start.green, end.green, t),
    CesiumMath.lerp(start.blue, end.blue, t),
    CesiumMath.lerp(start.alpha, end.alpha, t),
  );
}

const blue = Color.BLUE;
const red = Color.RED;
const midColor = lerpColor(blue, red, 0.5); // 紫色中间色
```

### 其他工具

> 这些工具散布在 Cesium 各处，虽然不是每天用到，但在特定场景下能大幅简化代码。

**工具一览及使用场景：**

| 工具 | 用途 | 典型场景 |
|------|------|---------|
| `defined()` | 严格 null/undefined 检查 | Cesium API 常返回 undefined，需要安全检查 |
| `Frozen` | 冻结的空对象/空数组 | 函数默认参数，避免每次 new |
| `AssociativeArray` | 高性能键值集合 | 管理大量 Entity 的快速查找 |
| `PinBuilder` | 生成地图钉图标 | 自定义标注图标 |
| `TaskProcessor` | Web Worker 调度 | 耗时计算（如大量坐标转换）移到 Worker |
| `TrustedServers` | CORS 信任域 | 混合内容场景下白名单域名 |
| `destroyObject()` | 标准销毁模式 | 自定义类实现 Cesium 的 destroy 协议 |

```typescript
import {
  defined, Frozen, AssociativeArray, PinBuilder, TaskProcessor,
  TrustedServers, destroyObject, Color, Cartesian3, BillboardGraphics
} from "cesium";

// ========== 1. defined：安全的 undefined 检查 ==========
// 场景：Cesium API 常返回 undefined（如 pick 未命中、属性未设置）

const picked = viewer.scene.pick(movement.endPosition);
if (defined(picked)) {
  // ✅ picked 不为 undefined 或 null
  console.log(picked.id);
}

// 对比 JS 原生写法：
// if (picked !== undefined && picked !== null) { ... }
// defined() 更简洁，且是 Cesium 代码风格惯例

// 检查 Entity 属性是否存在
const pos = entity.position?.getValue(viewer.clock.currentTime);
if (!defined(pos)) {
  console.warn("实体位置无效");
}

// ========== 2. Frozen：冻结的空常量 ==========
// 场景：函数默认参数、Cesium 内部 API 的默认值

// Cesium 源码中大量使用：options = options || Frozen.EMPTY_OBJECT
// 这样避免了 {} 每次创建新对象的 GC 压力

function createEntity(options = Frozen.EMPTY_OBJECT) {
  // 如果调用者不传 options，不会每次 new 一个 {}
  const color = options.color || Color.WHITE;
  const position = options.position || Cartesian3.ZERO;
}

// Frozen.EMPTY_ARRAY 同理，用于默认数组参数

// ========== 3. AssociativeArray：高性能键值集合 ==========
// 场景：管理大量 Entity，需要按 ID 快速查找/删除

const entityMap = new AssociativeArray();

// 添加
entityMap.set("sensor-001", sensorEntity1);
entityMap.set("sensor-002", sensorEntity2);

// O(1) 查找
const sensor = entityMap.get("sensor-001");

// O(1) 删除
entityMap.remove("sensor-002");

// 零分配迭代（values 是数组，直接 for-of）
for (const entity of entityMap.values) {
  entity.show = false; // 批量隐藏
}

// 获取数量
console.log(entityMap.length);

// 对比普通 Map：AssociativeArray 的 values 是真正的数组，
// 迭代时无需创建迭代器，适合每帧遍历的场景

// ========== 4. PinBuilder：生成地图钉图标 ==========
// 场景：需要为不同类型的标注点生成带颜色/文字/图标的地图钉

const pinBuilder = new PinBuilder();

// 方式 1：纯色地图钉
const redPin = viewer.entities.add({
  position: Cartesian3.fromDegrees(116.4, 39.9),
  billboard: {
    image: pinBuilder.fromColor(Color.RED, 48).toDataURL(), // 48px 红色地图钉
    verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
  },
});

// 方式 2：带文字的地图钉（如编号）
const pinA = viewer.entities.add({
  position: Cartesian3.fromDegrees(121.5, 31.2),
  billboard: {
    image: pinBuilder.fromText("A", Color.BLUE, 48).toDataURL(), // 蓝色地图钉显示 "A"
    verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
  },
});

// 方式 3：带图标的地图钉（如医院图标）
// 注意：需要传入一个已加载的 Image 对象或 Canvas
// const hospitalPin = pinBuilder.fromUrl("/icons/hospital.png", Color.GREEN, 48);

// ========== 5. TaskProcessor：Web Worker 调度 ==========
// 场景：大量坐标转换、几何计算等耗时操作，避免阻塞主线程

// 主线程：创建 Worker 并发送任务
const processor = new TaskProcessor("workers/coordinate-transform.js");

// 发送数据到 Worker 处理
const result = await processor.scheduleTask({
  type: "batch-deg2cart",
  coords: [/* 大量经纬度数组 */],
});
// Worker 返回转换后的 Cartesian3 数组

// Worker 文件 (workers/coordinate-transform.js) 需要自行实现：
// self.onmessage = function(e) {
//   const { type, coords } = e.data;
//   // 执行批量转换...
//   self.postMessage(result);
// };

// ========== 6. TrustedServers：CORS 信任域 ==========
// 场景：页面是 HTTPS，但需要加载 HTTP 的瓦片服务（混合内容）
// 或者需要绕过某些 CORS 限制

// 将内部服务加入信任列表
TrustedServers.add("internal-tiles.company.com", 80);
TrustedServers.add("secure-api.company.com", 443);

// 检查是否在信任列表中
TrustedServers.contains("internal-tiles.company.com", 80); // true

// ========== 7. destroyObject：标准销毁 ==========
// 场景：自定义类遵循 Cesium 的销毁协议，确保资源释放

class CustomLayer {
  private _handler: Cesium.ScreenSpaceEventHandler;
  private _entities: Cesium.Entity[];

  constructor(viewer: Cesium.Viewer) {
    this._handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas);
    this._entities = [];
  }

  destroy() {
    // 清理所有资源
    this._handler.destroy();
    this._entities.forEach((e) => {
      // 清理 Entity 资源
    });
    this._entities = [];

    // 标准销毁：将所有属性设为 undefined，防止后续误用
    return destroyObject(this);
  }
}

// 使用
const layer = new CustomLayer(viewer);
// 不再需要时
layer.destroy();
// 之后访问 layer 的任何属性都会抛出 "This object was destroyed" 错误
```
---
## 3.11 拓展：Scene 配置深度

以下配置直接影响渲染性能和表现，但在快速原型中容易被忽略：

```typescript
const scene = viewer.scene;

// 按需渲染：静态场景大幅降低 GPU 消耗
scene.requestRenderMode = true;
// ⚠️ 开启后，手动修改场景时需主动触发重绘：scene.requestRender()

// scene3DOnly：如果不需要 2D 和 Columbus 视图，禁用以节省 GPU 内存
// 应在 Viewer 构造时设置：scene3DOnly: true

// 抗锯齿级别（默认 4）。低端设备可改为 1
scene.msaaSamples = 4;

// 半透明排序：建议保持 true
scene.orderIndependentTranslucency = true;

// 场景模式切换
scene.morphTo2D(2.0);          // 切换到 2D
scene.morphToColumbusView(2.0); // 切换到 Columbus
scene.morphTo3D(2.0);          // 切换回 3D

// 分辨率缩放（Retina 屏降采样）
// viewer.resolutionScale = 0.75;
```

## 3.12 拓展：Viewer Mixins——隐藏的开发者工具

Viewer 提供了 5 个内置 Mixin（混合扩展），通过 `viewer.extend()` 调用。

### 1. viewerDragDropMixin——拖放加载文件

拖拽 KML/CZML/GeoJSON 文件到 Viewer 区域自动加载，适合调试或数据导入场景。

```typescript
viewer.extend(Cesium.viewerDragDropMixin);
// 之后拖拽文件到地图区域，Cesium 会自动解析并加载
```

### 2. viewerCesiumInspectorMixin——场景调试面板

功能：实时 FPS/帧耗时、线框模式、瓦片编码、暂停LOD 更新、显示包围球和坐标轴。

```typescript
viewer.extend(Cesium.viewerCesiumInspectorMixin);
```

![Inspector 面板可显示：FPS、MS、Shader Cache、Wireframe、Tile 坐标等]

### 3. viewerCesium3DTilesInspectorMixin——3D Tiles 专用调试

功能：查看 tileset 统计、性能信息、属性、屏幕空间误差、瓦片层级等。

```typescript
viewer.extend(Cesium.viewerCesium3DTilesInspectorMixin);
```

### 4. viewerPerformanceWatchdogMixin——性能监控告警

帧率跌至临界值时自动触发 UI 警告。可在低配设备或复杂场景中提示用户。

```typescript
viewer.extend(Cesium.viewerPerformanceWatchdogMixin, {
  lowFrameRateMessage: '当前帧率较低，建议使用其他浏览器或升级显卡驱动！'
});
```

### 5. viewerVoxelInspectorMixin——体素调试面板

```typescript
viewer.extend(Cesium.viewerVoxelInspectorMixin);
```

> 💡 **实践建议**：Mixin 2/3/5（Inspector 系列）主要在**开发和调试阶段**使用，生产环境建议移除或条件加载。Mixin 4（性能监控）可在用户端保留作为质量告警手段。
