# 17 - CesiumJS Skills 分析

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 前置要求：已完成 01~16 基础章节
> 关联章节：全文索引（Skills与所有章节的映射关系）

> 本分析基于 CesiumGS 官方仓库：https://github.com/CesiumGS/cesiumjs-skills

## 17.1 什么是 CesiumJS Skills

`CesiumGS/cesiumjs-skills` 是 Cesium 官方发布的 **AI Agent 技能包**，基于 [Agent Skills](https://agentskills.io/) 开放标准（Anthropic 发起，被 Claude Code、GitHub Copilot 等采用）。

它的核心目的是：**让 AI 助手能正确理解和操作 CesiumJS API**，涵盖约 550 个公开 API 符号，按 14 个领域技能细致归类。

每个领域的「技能」会**被动激活**——当开发者在 AI 助手的上下文中提出 CesiumJS 相关问题时，对应的技能文档会被自动发现并用来辅助回答。

```
仓库结构：
cesiumjs-skills/
├── skills/                    # 14 个领域技能 + 引导技能
│   ├── cesiumjs-viewer-setup/SKILL.md
│   ├── cesiumjs-camera/SKILL.md
│   ├── cesiumjs-entities/SKILL.md
│   ├── cesiumjs-3d-tiles/SKILL.md
│   ├── cesiumjs-imagery/SKILL.md
│   ├── cesiumjs-terrain-environment/SKILL.md
│   ├── cesiumjs-primitives/SKILL.md
│   ├── cesiumjs-materials-shaders/SKILL.md
│   ├── cesiumjs-custom-shader/SKILL.md
│   ├── cesiumjs-time-properties/SKILL.md
│   ├── cesiumjs-spatial-math/SKILL.md
│   ├── cesiumjs-interaction/SKILL.md
│   ├── cesiumjs-models-particles/SKILL.md
│   └── cesiumjs-core-utilities/SKILL.md
├── docs/
│   ├── DOMAINS.md             # 符号归属地图（哪个技能管哪些 API）
│   └── skills-catalog.md      # 技能目录
├── .claude-plugin/            # Claude Code 插件清单
├── .mcp.json                  # Chrome DevTools MCP 集成
└── hooks/                     # SessionStart 钩子
```

## 17.2 14 个领域技能详解

| # | 技能 | 管辖符号数 | 对应功能 | 跟你的学习路线对应章节 |
|---|------|-----------|---------|----------------------|
| ① | `cesiumjs-viewer-setup` | ~70 | Viewer / CesiumWidget / 控件 / Ion Token / Scene 配置 | → 02-环境搭建.md |
| ② | `cesiumjs-camera` | ~10 | Camera / flyTo / setView / 相机控制器 / 实体追踪 | → 03-核心API.md |
| ③ | `cesiumjs-entities` | ~60 | Entity / 数据源(GEOJSON/KML/CZML/GPX) / Graphics/Visualizer | → 04-数据加载.md |
| ④ | `cesiumjs-3d-tiles` | ~48 | 3D Tiles 加载/样式/元数据/点云/体素/I3S/裁剪 | → 04-数据加载.md |
| ⑤ | `cesiumjs-imagery` | ~30 | 影像图层 / WMS/WMTS / 底图 / 分屏对比 | → 04-数据加载.md / 06-常用生态.md |
| ⑥ | `cesiumjs-terrain-environment` | ~35 | 地形 / Globe / 大气 / 雾 / 光照 / 阴影 / 全景 | → 15-地形与环境渲染.md |
| ⑦ | `cesiumjs-primitives` | ~82 | Primitive / Geometry / Appearance / BufferPrimitive / GeoJsonPrimitive | → 07-渲染原语.md |
| ⑧ | `cesiumjs-materials-shaders` | ~20 | Fabric材质 / ImageBasedLighting / 后处理特效 / bloom / FXAA | → 08-材质与后处理.md |
| ⑨ | `cesiumjs-custom-shader` | ~7 | CustomShader GLSL / 顶点/片元着色器 / EXT_mesh_features | → 09-自定义着色器.md |
| ⑩ | `cesiumjs-time-properties` | ~57 | Clock / JulianDate / Property / 采样/Callback / 插值 | → 14-时间系统与Property.md |
| ⑪ | `cesiumjs-spatial-math` | ~55 | Cartesian3 / Matrix4 / Quaternion / 坐标转换 / 椭圆体 / 相交检测 | → 13-SpatialMath深入.md |
| ⑫ | `cesiumjs-interaction` | ~8 | 事件处理器 / Scene.pick / 拖拽 / 悬停 / 键盘组合键 | → 05-交互与事件.md |
| ⑬ | `cesiumjs-models-particles` | ~21 | glTF/GLB / 模型动画 / 粒子系统(火焰/烟雾) | → 10-模型与粒子.md |
| ⑭ | `cesiumjs-core-utilities` | ~46 | Resource HTTP / Color / Event / 错误处理 / 辅助函数 | → 16-CoreUtilities工具集.md |

### 按符号覆盖面排名

```
primitive:             82  ← 最大块（低层级渲染）
viewer-setup:          70  ← 第二（应用引导层）
entities:              60  ← 第三（高层 API）
time-properties:       57
spatial-math:          55
3d-tiles:              48
core-utilities:        46
terrain-environment:   35
imagery:               30
models-particles:      21
materials-shaders:     20
camera:                10
interaction:            8
custom-shader:          7  ← 最小块（最专门化）
```

## 17.3 对你的学习路线的映射关系

你的 9 章文档与官方的 14 个技能的映射如下：

```
你的章节              对应 Skills（权重从高到低）
─────────────────────────────────────────────
01-基础认知.md         spatial-math, core-utilities, viewer-setup（概念部分）
02-环境搭建.md         viewer-setup（全部）
03-核心API.md          camera, core-utilities
04-数据加载.md         entities, 3d-tiles, imagery
05-交互与事件.md       interaction, camera
06-常用生态.md         imagery（生态工具，无直接映射）
07-渲染原语.md         primitives
08-材质与后处理.md     materials-shaders
09-自定义着色器.md     custom-shader
10-模型与粒子.md       models-particles
11-性能优化.md         primitives, viewer-setup（性能相关）
12-工程实战.md         （工程实践，无直接映射）
13-SpatialMath深入.md  spatial-math
14-时间系统与Property.md time-properties
15-地形与环境渲染.md   terrain-environment
16-CoreUtilities工具集.md core-utilities
17-Cesium-Skills分析.md （Skills 总览，无直接映射）
18-Cesium-Three.js互操作.md （互操作，无直接映射）
19-常用类封装.md         （封装实践，无直接映射）
20-Vue3Hooks封装.md      （封装实践，无直接映射）
21-自定义插件与DrawCommand.md （架构实践，无直接映射）
22-实体与标注管理.md     （封装实践，无直接映射）
```

### 你现有文档可能缺失的技能细节

从这 14 个技能来看，以下是你现有文档中**可以补充的内容**：

1. **Primitive 体系**（`07-渲染原语.md` 已覆盖）
   - BufferPrimitive / BufferPoint / BufferPolyline / BufferPolygon 系列（v1.118+ 新增的大数据渲染方案）
   - GeoJsonPrimitive（不用 Entity 直接渲染 GeoJSON 的高性能方案）
   - ClassificationPrimitive / GroundPrimitive 的完整用法

2. **CustomShader**（当前文档基本没有）
   - `vertexShaderText` / `fragmentShaderText` 写法
   - `FeatureIds` / `Metadata` 着色器输入
   - `czm_modelMaterial` 结构

3. **Materials & PostProcess**（`08-材质与后处理.md` 已覆盖基础）
   - Fabric JSON 材质定义
   - PostProcessStageLibrary 里的 9+ 种后处理特效
   - ToneMapping 配置

4. **时间系统更完整的 API**
   - `SampledPositionProperty` + `SampledProperty` + `CallbackProperty`
   - 样条插值：`CatmullRomSpline` / `HermiteSpline` / `LinearSpline` / `ConstantSpline`

5. **Camera API 细节**
   - `ScreenSpaceCameraController` 的完整配置项
   - `CameraEventAggregator` 底层事件聚合

6. **Interaction 事件处理**
   - 多键盘组合键修饰符
   - `Scene.pick` / `Scene.drillPick` / `Scene.pickPosition` 的正确使用场景

## 17.4 如何利用这个 Skill 仓库加速你的学习

### 方式一：直接阅读 SKILL.md 文件

每个 skill 目录下的 SKILL.md 都是精简但完整的一篇教程，包含：
- Quick Start（快速上手）
- API Reference（API 参考）
- Runnable Code Examples（可运行代码示例）
- Performance Tips（性能提示）
- Cross-References（交叉引用）

你可以直接 Fork 或 clone 这个仓库在本地阅读：

```bash
git clone https://github.com/CesiumGS/cesiumjs-skills.git
cd cesiumjs-skills
# 阅读你感兴趣的 skill
cat skills/cesiumjs-spatial-math/SKILL.md
```

### 方式二：本地安装到 AI 工具体系

```bash
# Claude Code
claude plugin marketplace add CesiumGS/cesiumjs-skills

# 或手动复制到 workspace
cp -r cesiumjs-skills/skills/ your-workspace/skills/
```

### 方式三：按 DOMAINS.md 的 API 归属做"语义搜索"

DOMAINS.md 相当于 CesiumJS API 的**技能索引**。当你不确定某个 API 属于哪个领域或不知道用哪个 API 解决问题时，可以：
1. 搜索 DOMAINS.md 找到 API 归属的 skill
2. 直接跳到那个 skill 的 SKILL.md 看详细教程和示例

## 17.5 核心启示

**一句话总结这个仓库的价值**：

> 它把 CesiumJS v1.142 的约 550 个公开 API 符号，按心智模型拆成了 14 个逻辑独立的"技能模块"，让学习路径变得模块化、可追踪。

对你来说，这意味着：
- **你的文档结构有遗漏**（CustomShader、Primitive 体系、材质系统等）
- **你的文档可以按这个技能分类重新审视**，确保覆盖全面
- **这个仓库本身可以作为你日常编码时的「AI 辅助大脑」**——配置到你的 AI 助手后，一提到 CesiumJS 相关 API，AI 就能自动调出准确信息

## 17.6 AI 辅助编码实战指南

Skills 不仅是学习参考，更是**日常编码的 AI 助手增强器**。以下是三种实战用法：

### 用法一：Prompt 触发 Skill 自动加载

在 Claude Code / Cursor / GitHub Copilot 等支持 Agent Skills 的工具中，当你提到 CesiumJS 相关关键词时，对应的 SKILL.md 会自动被加载到上下文：

```markdown
<!-- 触发示例 -->
"帮我写一个 SampledPositionProperty 轨迹动画"  → 自动加载 cesiumjs-time-properties
"3D Tiles 样式怎么设？"                          → 自动加载 cesiumjs-3d-tiles
"CustomShader 怎么写 GLSL？"                     → 自动加载 cesiumjs-custom-shader
"Primitive 和 Entity 性能差异"                   → 自动加载 cesiumjs-primitives + cesiumjs-entities
```

> 💡 **技巧**：提问时尽量使用 API 类名（如 `SampledPositionProperty`）而非模糊描述（如"动画属性"），Skill 匹配更精准。

### 用法二：手动注入 Skill 作为参考

如果你的 AI 工具不支持自动发现，可以手动将 SKILL.md 内容注入对话：

```bash
# 1. clone 仓库到本地
git clone https://github.com/CesiumGS/cesiumjs-skills.git

# 2. 在提问前，将相关 skill 的内容贴入上下文
cat cesiumjs-skills/skills/cesiumjs-interaction/SKILL.md
# → 贴入 AI 对话 → 提问："基于这个 skill，帮我实现点击拾取+信息弹窗"
```

### 用法三：DOMAINS.md 做 API 语义索引

当你不确定某个 API 属于哪个领域时，用 `DOMAINS.md` 快速定位：

```bash
# 搜索 API 归属
grep "Cartesian3" cesiumjs-skills/docs/DOMAINS.md
# → 输出：cesiumjs-spatial-math: Cartesian3, Cartesian2, Matrix3, Matrix4 ...

grep "PostProcessStage" cesiumjs-skills/docs/DOMAINS.md
# → 输出：cesiumjs-materials-shaders: PostProcessStageLibrary, PostProcessStage, PostProcessStageComposite ...
```

> 🔗 定位到 skill 后 → 打开对应 `skills/cesiumjs-xxx/SKILL.md` → 找到 API 参考 + 代码示例。

### AI 辅助编码的 3 个最佳实践

| # | 实践 | 说明 |
|:--|:----|:-----|
| ① | **精确 API 名触发** | 用 `SampledPositionProperty` 而非"位置动画"，匹配率更高 |
| ② | **组合 Skill 提问** | 涉及多领域时列出所有相关 API，让助手加载多个 skill |
| ③ | **验证 AI 输出** | Skills 基于 v1.142，你的工程用 v1.118，需检查新 API 是否在 v1.118 存在 |

---

---

**参考链接：**
- 仓库主页：https://github.com/CesiumGS/cesiumjs-skills
- Agent Skills 标准：https://agentskills.io/
- DOMAINS.md（符号归属地图）：https://github.com/CesiumGS/cesiumjs-skills/blob/main/docs/DOMAINS.md
- Skills Catalog：https://github.com/CesiumGS/cesiumjs-skills/blob/main/docs/skills-catalog.md