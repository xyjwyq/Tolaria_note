# CesiumJS 从零到精通学习路线（基于 v1.118）

> 本系列文档基于 **CesiumJS 1.118**（2024年6月），📌 标注 v1.140+ / v1.142+ 等新特性。
> 框架参照 [cesiumjs-skills](https://github.com/CesiumGS/cesiumjs-skills) 14 领域划分（~550 符号）。
> 参考系列：公众号「GIS探索发现」《CesiumJS Skills中不可错过的知识点》系列（作者 gisfunr）。

## 📋 学习总览

| 阶段 | 文档 | 目标 | 建议时间 | 前置要求 |
|:----:|------|------|:--------:|---------|
| 一、基础认知 | 01-03 | Cesium 架构、坐标系、核心入口 | 1-2天 | 基础 HTML/CSS/JS |
| 二、数据与交互 | 04-06 | 数据加载 + 交互控制 + 生态工具 | 3-5天 | 阶段一 |
| 三、渲染体系 | 07-10 | Primitive、材质后处理、着色器、模型粒子 | 5-8天 | 阶段一~二 |
| 四、工程实战 | 11-12 | 性能优化、项目架构 | 3-5天 | 全部前置 |
| 五、进阶专题 | 13-17 | 空间数学、时间系统、地形环境渲染、Core工具、Skills矩阵 | 4-6天 | 全部前置 |
| 六、互操作 | 18 | Cesium-Three.js 集成 | 2-3天 | 阶段一~三 |
| 七、封装与架构 | 19-22 | 类封装、Vue3 Hooks、插件DrawCommand、实体标注 | 5-8天 | 全部前置 |

## 📚 文档列表

| # | 文档 | 内容 | 对应 Skills 领域 |
|:-:|------|------|:---------------:|
| 01 | [01-基础认知.md](./01-基础认知.md) | Cesium 定位、坐标系体系（WGS84/WebMercator/屏幕）、核心概念、性能哲学 | viewer-setup / spatial-math |
| 02 | [02-环境搭建.md](./02-环境搭建.md) | Vite + TypeScript + Cesium 1.118、多框架接入、Scene 配置、Ion Token / Google 3D Tiles / iTwin / CesiumWidget | viewer-setup |
| 03 | [03-核心API.md](./03-核心API.md) | Viewer / Scene / Camera / Entity / DataSource / Primitive / Scene 配置深度 / Viewer Mixins | viewer-setup / camera / core-utilities |
| 04 | [04-数据加载.md](./04-数据加载.md) | 影像图层、地形、3D Tiles / I3S、glTF/GLB、GeoJSON / KML / CZML、3D Tiles styling/metadata、EntityCollection 管理、splitDirection 卷帘 | imagery / 3d-tiles / entities |
| 05 | [05-交互与事件.md](./05-交互与事件.md) | 鼠标/键盘事件、拾取、相机飞行/EntityView/frustum/zoom 约束、绘制/测量 | interaction / camera |
| 06 | [06-常用生态.md](./06-常用生态.md) | Cesium ion、geoserver、第三方地图服务、ImageryLayer 大图管理、ImageryProvider 对比 | imagery |
| 07 | [07-渲染原语.md](./07-渲染原语.md) | Primitive = GeometryInstance + Appearance、vertexFormat 匹配表、Ground/ClassificationPrimitive、集合类、BufferPrimitive（📌v1.140+） | primitives |
| 08 | [08-材质与后处理.md](./08-材质与后处理.md) | Fabric 材质、PBR/IBL、后处理管线、czm_selected 高亮、tonemapping/BlendingState | materials-shaders |
| 09 | [09-自定义着色器.md](./09-自定义着色器.md) | CustomShader、Uniform/Varying、FeatureIds、Metadata 着色器 | custom-shader |
| 10 | [10-模型与粒子.md](./10-模型与粒子.md) | glTF/GLB、动画、节点控制、粒子发射器（ParticleEmitter 各子类） | models-particles |
| 11 | [11-性能优化.md](./11-性能优化.md) | 渲染优化、内存管理、加载策略、调试工具、移动端性能 | — |
| 12 | [12-工程实战.md](./12-工程实战.md) | 项目架构、状态管理、组件化封装、CI/CD、编码规范 | — |
| 13 | [13-SpatialMath深入.md](./13-SpatialMath深入.md) | Matrix4/Quaternion/Transforms/Ellipsoid/包围盒/相交测试/投影 | spatial-math |
| 14 | [14-时间系统与Property.md](./14-时间系统与Property.md) | Clock/JulianDate/TimeInterval/Property 全体系（7种）/ 插值（3算法）/ 样条线 / CZML / 实战 | time-properties |
| 15 | [15-地形与环境渲染.md](./15-地形与环境渲染.md) | Globe/Atmosphere/Sky/Fog/Shadow/Panorama/采样优化 | terrain-environment |
| 16 | [16-CoreUtilities工具集.md](./16-CoreUtilities工具集.md) | Resource/Color/Event/Request/Helper 函数 | core-utilities |
| 17 | [17-Cesium-Skills分析.md](./17-Cesium-Skills分析.md) | cesiumjs-skills 14 领域映射、6 大能力域 L1-L3 评估、编码指导速查 | — |
| 18 | [18-Cesium-Three.js互操作.md](./18-Cesium-Three.js互操作.md) | Cesium 与 Three.js 集成（Overlay/坐标同步/粒子/CustomShader 着色器互转/大屏航线） | 互操作 |
| 19 | [19-常用类封装.md](./19-常用类封装.md) | ViewerManager/CameraManager/LayerManager/DrawManager/MeasureManager/TooltipManager/HandlerManager | — |
| 20 | [20-Vue3Hooks封装.md](./20-Vue3Hooks封装.md) | useViewer/useCamera/useLayers/useDraw/useMeasure 等 Vue 3 Composition API Hooks | — |
| 21 | [21-自定义插件与DrawCommand.md](./21-自定义插件与DrawCommand.md) | 四层插件架构 + DrawCommand 详解 + 渲染管线剖析 + GPU 资源管理 | — |
| 22 | [22-实体与标注管理.md](./22-实体与标注管理.md) | EntityManager/MarkerManager/PopupManager/ClusterManager/AnimationManager/PickManager/DynamicLabelManager | — |

## 🚀 推荐学习路径

```
第 1 步：通读 01 → 坐标系是地基
     ↓
第 2 步：按 02+03 搭一个能跑的 HelloWorld，搞懂 Viewer/Scene/Mixins
     ↓
第 3 步：学 04+06，加载真实数据源 + 影像图层优化
     ↓
第 4 步：学 05，做交互效果 + 相机控制
     ↓
第 5 步：学 07→08→09→10，全面掌握渲染体系
     ↓
第 6 步：学 11+12，对已有项目做优化 + 组织工程架构
     ↓
第 7 步（进阶）：学 13 空间数学 → 14 时间系统 → 15 地形环境渲染 → 16 Core Utilities → 17 Skills矩阵
     ↓
第 8 步（扩展）：学 18 Cesium-Three.js 互操作
     ↓
第 9 步（实战）：学 19→20→21→22，从封装到架构到完整项目
```

## 🔧 配套资源

- **官方文档**: https://cesium.com/learn/cesiumjs/ref-doc/
- **Sandcastle**: https://sandcastle.cesium.com/（官方在线 Demo）
- **Skills 仓库**: https://github.com/CesiumGS/cesiumjs-skills
- **参考系列公众号**: GIS探索发现《CesiumJS Skills中不可错过的知识点》
- **GitHub**: https://github.com/CesiumGS/cesium
- **Cesium ion**: https://ion.cesium.com/