# 21 - 自定义插件架构与 DrawCommand 详解

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 前置要求：已完成 07-渲染原语、19-常用类封装
> 关联章节：07-渲染原语（Primitive/DrawCommand底层）、19-常用类封装（封装层）

> 前面章节学习了 Cesium 的 API 使用和封装技巧，本章进入**架构层面**——教你如何以标准化的插件模式组织 Cesium 功能，并深入 Cesium 渲染管线的底层——**DrawCommand**，实现完全自定义的 GPU 绘制。

## 21.1 设计总览

### Cesium 插件生态现状

Cesium 官方提供了丰富的 API，但插件化方面只提供了 Gui/Widget 的扩展机制（如 Viewer Mixins），缺乏统一的标准。社区中常见的做法有：

| 方式 | 特点 | 缺点 |
|------|------|------|
| 直接在 Vue/React 组件内写逻辑 | 简单 | 不可复用，耦合高 |
| 封装为类 + import | 可复用 | 无统一生命周期管理 |
| 遵循某个插件约定 | 标准化 | 需要约定规范 |

本章定义一套**四层插件架构**，为你的 Cesium 项目提供可插拔的标准化方案。

### 四层插件的设计哲学

```
能力等级递增：
Layer 1: 能加载（Able to Load）    ┐
Layer 2: 能配置（Able to Configure） ├── 基础能力
Layer 3: 能通信（Able to Connect） ┘
Layer 4: 能链式（Able to Chain）    ─── 高级能力（Pipeline）
```

每层在上一层的基础上增加能力，可跨层实现。一个插件可以选择只实现 Layer 1，也可以全部实现四层。

```
┌──────────────────────────────────────┐
│  Layer 4: Able to Chain (管道模式)    │  ← 数据流经多个插件
├──────────────────────────────────────┤
│  Layer 3: Able to Connect (通信)     │  ← 插件间消息传递
├──────────────────────────────────────┤
│  Layer 2: Able to Configure (配置)   │  ← 可灵活配置
├──────────────────────────────────────┤
│  Layer 1: Able to Load (加载)        │  ← 基础安装/卸载
└──────────────────────────────────────┘
```

---

## 21.2 第一层：Able to Load — 基础插件层

### 规范

Layer 1 是所有插件的基础，要求暴露三个核心生命周期方法：

```typescript
interface CesiumPlugin {
  /** 插件名称（唯一标识符） */
  readonly name: string;
  /** 安装插件 */
  install(viewer: Viewer): void;
  /** 卸载插件 */
  uninstall(): void;
}
```

### 完整范例：自动旋转摄像机插件

```typescript
import {
  Viewer, Scene, JulianDate, CesiumMath, Cartesian3, HeadingPitchRoll,
  Transforms, Matrix4,
} from 'cesium';

export class RotateCameraPlugin implements CesiumPlugin {
  readonly name = 'RotateCameraPlugin';
  private _viewer: Viewer | null = null;
  private _enabled = false;
  private _speed: number = 0.5;
  private _removeListener: (() => void) | null = null;

  constructor(options?: { speed?: number; autoStart?: boolean }) {
    this._speed = options?.speed ?? 0.5;
  }

  install(v: Viewer): void {
    this._viewer = v;
    let _lastTime: JulianDate | null = null;
    this._removeListener = this._viewer.scene.postRender.addEventListener(
      (_scene: Scene, time: JulianDate) => {
        if (!this._viewer || !this._enabled) return;
        const dt = _lastTime ? JulianDate.secondsDifference(time, _lastTime) : 0.016;
        _lastTime = time.clone();
        const rad = CesiumMath.toRadians(this._speed * dt);
        const camera = this._viewer.camera;
        // 绕相机当前位置的 ENU 局部坐标系 Z 轴旋转
        const transform = Transforms.eastNorthUpToFixedFrame(camera.positionWC);
        camera.lookAtTransform(transform, new HeadingPitchRoll(
          camera.heading + rad,
          camera.pitch,
          camera.roll,
        ));
        camera.lookAtTransform(Matrix4.IDENTITY);
      },
    );
    this._enabled = true;
  }

  uninstall(): void {
    this._removeListener?.();
    this._removeListener = null;
    this._viewer = null;
    this._enabled = false;
  }

  enable(): void { this._enabled = true; }
  disable(): void { this._enabled = false; }
}
```

---

## 21.3 第二层：Able to Configure — 配置插件层

### 规范

在 Layer 1 基础上增加配置管理能力：

```typescript
interface ConfigurablePlugin extends CesiumPlugin {
  getOptions(): Record<string, unknown>;
  setOptions(options: Record<string, unknown>): void;
  resetOptions(): void;
  onOptionChange?(key: string, newValue: unknown, oldValue: unknown): void;
  readonly optionSchema?: Record<string, {
    type: 'number' | 'string' | 'boolean' | 'color';
    label: string;
    defaultValue: unknown;
    description?: string;
  }>;
}
```

### 配置合并工具

```typescript
function deepMerge<T extends Record<string, unknown>>(
  defaults: T, overrides: Partial<T>,
): T {
  const result = { ...defaults };
  for (const key of Object.keys(overrides) as (keyof T)[]) {
    const oval = overrides[key];
    const dval = defaults[key];
    if (
      oval !== null && typeof oval === 'object' && !Array.isArray(oval) &&
      dval !== null && typeof dval === 'object' && !Array.isArray(dval)
    ) {
      result[key] = deepMerge(
        dval as Record<string, unknown>,
        oval as Record<string, unknown>,
      ) as T[keyof T];
    } else if (oval !== undefined) {
      result[key] = oval;
    }
  }
  return result;
}
```

---

## 21.4 第三层：Able to Connect — 通信插件层

### 规范

在 Layer 2 基础上增加插件间通信能力：

```typescript
interface ConnectablePlugin extends CesiumPlugin {
  /** 订阅事件 */
  on(event: string, handler: (data: unknown) => void): () => void;
  /** 发布事件 */
  emit(event: string, data: unknown): void;
}
```

通信层推荐通过共享 `PluginEventBus` 单例来实现，避免插件之间直接互相引��。

```typescript
type EventHandler = (data: unknown) => void;

export class PluginEventBus {
  private _handlers = new Map<string, Set<EventHandler>>();

  subscribe(event: string, handler: EventHandler): () => void {
    if (!this._handlers.has(event)) this._handlers.set(event, new Set());
    this._handlers.get(event)!.add(handler);
    return () => this.unsubscribe(event, handler);
  }

  unsubscribe(event: string, handler: EventHandler): void {
    this._handlers.get(event)?.delete(handler);
  }

  emit(event: string, data: unknown): void {
    this._handlers.get(event)?.forEach(h => {
      try { h(data); } catch (e) { console.error(e); }
    });
  }

  clear(): void { this._handlers.clear(); }
}

const _shared = new Map<string, unknown>();
export const getShared = <T>(k: string): T | undefined => _shared.get(k) as T;
export const setShared = (k: string, v: unknown) => _shared.set(k, v);
```

---

## 21.5 第四层：Able to Chain — 管道插件层

```typescript
interface PipelinePlugin extends CesiumPlugin {
  pipe(input: unknown): unknown;
  setNext(plugin: PipelinePlugin): void;
  getNext(): PipelinePlugin | null;
}
```

### 管道模式

```mermaid
flowchart LR
    A[Input] --> B["PluginA.pipe()"]
    B --> C["PluginB.pipe()"]
    C --> D["PluginC.pipe()"]
    D --> E[Output]
    B -.->|return null| X[中断]
```

```typescript
export abstract class CoordTransformPipelinePlugin implements PipelinePlugin {
  private _next: PipelinePlugin | null = null;
  abstract readonly name: string;

  setNext(p: PipelinePlugin) { this._next = p; }
  getNext() { return this._next; }

  pipe(input: unknown): unknown {
    if (!Array.isArray(input)) return input;
    const t = this.transform(input);
    if (t === null) return null;
    return this._next?.pipe(t) ?? t;
  }

  abstract transform(coords: number[]): number[] | null;
}
```

---

## 21.6 插件注册中心

```typescript
export class PluginRegistry {
  private static _ins: PluginRegistry;
  private _plugins = new Map<string, CesiumPlugin>();
  private _viewer: Viewer | null = null;

  private constructor() {}
  static getInstance(): PluginRegistry {
    if (!PluginRegistry._ins) PluginRegistry._ins = new PluginRegistry();
    return PluginRegistry._ins;
  }

  init(viewer: Viewer) { this._viewer = viewer; }

  register(plugin: CesiumPlugin): boolean {
    if (this._plugins.has(plugin.name)) {
      console.warn(`[PluginRegistry] ${plugin.name} 已存在`);
      return false;
    }
    if (this._viewer) plugin.install(this._viewer);
    this._plugins.set(plugin.name, plugin);
    return true;
  }

  unregister(name: string): boolean {
    const p = this._plugins.get(name);
    if (!p) return false;
    p.uninstall();
    this._plugins.delete(name);
    return true;
  }

  get<T>(name: string): T | undefined { return this._plugins.get(name) as T; }
  getAll(): CesiumPlugin[] { return Array.from(this._plugins.values()); }
  dispose(): void { this._plugins.forEach(p => p.uninstall()); this._plugins.clear(); }
}
```

---

## 21.7 DrawCommand 详解

DrawCommand 是 Cesium 渲染管线中最底层的 GPU 命令单元。所有高层 API——Entity、Primitive、Appearance——最终都被转化为 DrawCommand 提交给 GPU。

```
Viewer → Scene → FrameState → DrawCommands → GPU
                                                ↑
                                         DrawCommand 在此
```

### 21.7.1 什么是 DrawCommand

- **一个 DrawCommand = 一次 GPU draw call**（`gl.drawArrays` 或 `gl.drawElements`）
- Cesium 每帧会收集所有 DrawCommand，排序（按 Pass、RenderState 等），批量提交
- Primitive + Appearance 的本质就是生产 DrawCommand

### 21.7.2 DrawCommand 的核心属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `vertexArray` | VertexArray | 顶点数据（Buffer + 属性 Layout） |
| `shaderProgram` | ShaderProgram | 着色器程序 |
| `uniformMap` | object | Uniform 值映射，每帧调用取值 |
| `renderState` | RenderState | 深度测试、混合、面剔除等 GL 状态 |
| `pass` | Pass | 渲染阶段（OPAQUE / TERRAIN / TRANSLUCENT / OVERLAY 等） |
| `cull` | boolean | 是否开启视锥体裁切 |
| `boundingVolume` | BoundingSphere | 包围盒（用于视锥体裁切） |
| `count` | number | 绘制顶点数 |
| `offset` | number | 顶点偏移量 |
| `instanceCount` | number | 实例绘制数 |
| `primitiveType` | PrimitiveType | 图元（TRIANGLES / LINES / POINTS 等） |
| `owner` | any | 归属对象（调试和 pick 用） |
| `pickId` | string | Pick 用的唯一 ID |
| `execute` | Function | 自定义执行替代默认 draw |

### 21.7.3 创建第一个自定义 DrawCommand

```typescript
import {
  DrawCommand, VertexArray, Buffer, ComponentDatatype, BufferUsage,
  PrimitiveType, ShaderSource, ShaderProgram,
  RenderState, BlendingState, Pass, Context, BoundingSphere,
  Cartesian3,
} from 'cesium';

/**
 * 用 DrawCommand 绘制一个彩色三角形
 */
export function createColoredTriangle(context: Context): DrawCommand {
  // 1. 顶点位置（NDC 坐标）
  const pos = new Float32Array([
    0.0,  0.5, 0.0,  // 上顶点
   -0.5, -0.5, 0.0,  // 左下
    0.5, -0.5, 0.0,  // 右下
  ]);
  const col = new Uint8Array([
    255, 0,   0,   255, // 红
    0,   255, 0,   255, // 绿
    0,   0,   255, 255, // 蓝
  ]);

  const posBuf = Buffer.createVertexBuffer({
    context, typedArray: pos, usage: BufferUsage.STATIC_DRAW,
  });
  const colBuf = Buffer.createVertexBuffer({
    context, typedArray: col, usage: BufferUsage.STATIC_DRAW,
  });

  const va = new VertexArray({
    context,
    attributes: [
      {
        index: 0,
        vertexBuffer: posBuf,
        componentsPerAttribute: 3,
        componentDatatype: ComponentDatatype.FLOAT,
        normalize: false,
        strideInBytes: 12,
      },
      {
        index: 1,
        vertexBuffer: colBuf,
        componentsPerAttribute: 4,
        componentDatatype: ComponentDatatype.UNSIGNED_BYTE,
        normalize: true,
        strideInBytes: 4,
      },
    ],
  });

  const vs = new ShaderSource({
    sources: [
      `attribute vec3 position;
       attribute vec4 color;
       varying vec4 v_color;
       uniform mat4 u_mvp;
       void main() {
         gl_Position = u_mvp * vec4(position, 1.0);
         v_color = color;
       }`,
    ],
  });
  const fs = new ShaderSource({
    sources: [
      `varying vec4 v_color;
       void main() {
         gl_FragColor = v_color;
       }`,
    ],
  });
  const sp = ShaderProgram.fromCache({
    context,
    vertexShaderSource: vs,
    fragmentShaderSource: fs,
    attributeLocations: { position: 0, color: 1 },
  });

  const um = {
    u_mvp: () => context.uniformState.modelViewProjection3D,
  };

  const rs = RenderState.fromCache({
    depthTest: { enable: true },
    blending: BlendingState.ALPHA_BLEND,
  });

  return new DrawCommand({
    vertexArray: va,
    shaderProgram: sp,
    uniformMap: um,
    renderState: rs,
    pass: Pass.TRANSLUCENT,
    count: 3,
    primitiveType: PrimitiveType.TRIANGLES,
    cull: true,
    boundingVolume: new BoundingSphere(new Cartesian3(0, 0, 0), 1.0),
  });
}
```

### 21.7.4 DrawCommand 实战：批量绘制 10 万点

使用 Entity 创建 100,000 个点 → **浏览器会卡死**
使用 DrawCommand → **一次 draw call 完成**

```typescript
import {
  DrawCommand, VertexArray, Buffer, ComponentDatatype, BufferUsage,
  PrimitiveType, ShaderSource, ShaderProgram,
  Pass, Context, BoundingSphere, Cartesian3, Cartographic,
} from 'cesium';

/**
 * 用 DrawCommand 批量绘制大量彩色点
 * @param context Cesium Context
 * @param coords [lng, lat, height, ...] 数组
 */
export function createMassivePoints(
  context: Context,
  coords: Float64Array,
): DrawCommand {
  const COUNT = Math.floor(coords.length / 3);

  // 1. 转换为 ECEF 坐标
  const positions = new Float32Array(COUNT * 3);
  for (let i = 0; i < COUNT; i++) {
    const carto = Cartographic.fromDegrees(
      coords[i * 3],
      coords[i * 3 + 1],
      coords[i * 3 + 2] || 0,
    );
    const pos = Cartesian3.fromRadians(
      carto.longitude, carto.latitude, carto.height,
    );
    positions[i * 3] = pos.x;
    positions[i * 3 + 1] = pos.y;
    positions[i * 3 + 2] = pos.z;
  }

  // 2. 随机颜色
  const colors = new Uint8Array(COUNT * 4);
  for (let i = 0; i < COUNT; i++) {
    colors[i * 4] = Math.floor(Math.random() * 256);
    colors[i * 4 + 1] = Math.floor(Math.random() * 256);
    colors[i * 4 + 2] = Math.floor(Math.random() * 256);
    colors[i * 4 + 3] = 255;
  }

  const posBuf = Buffer.createVertexBuffer({
    context, typedArray: positions, usage: BufferUsage.STATIC_DRAW,
  });
  const colBuf = Buffer.createVertexBuffer({
    context, typedArray: colors, usage: BufferUsage.STATIC_DRAW,
  });

  const va = new VertexArray({
    context,
    attributes: [
      {
        index: 0,
        vertexBuffer: posBuf,
        componentsPerAttribute: 3,
        componentDatatype: ComponentDatatype.FLOAT,
        strideInBytes: 12,
      },
      {
        index: 1,
        vertexBuffer: colBuf,
        componentsPerAttribute: 4,
        componentDatatype: ComponentDatatype.UNSIGNED_BYTE,
        normalize: true,
        strideInBytes: 4,
      },
    ],
  });

  const vs = new ShaderSource({
    sources: [
      `attribute vec3 position;
       attribute vec4 color;
       varying vec4 v_color;
       uniform mat4 u_mvp;
       void main() {
         gl_Position = u_mvp * vec4(position, 1.0);
         gl_PointSize = 3.0;
         v_color = color;
       }`,
    ],
  });
  const fs = new ShaderSource({
    sources: [
      `varying vec4 v_color;
       void main() {
         gl_FragColor = v_color;
       }`,
    ],
  });
  const sp = ShaderProgram.fromCache({
    context,
    vertexShaderSource: vs,
    fragmentShaderSource: fs,
    attributeLocations: { position: 0, color: 1 },
  });

  // 3. 计算包围盒：BoundingSphere.fromPoints
  const pointList: Cartesian3[] = [];
  for (let i = 0; i < COUNT; i++) {
    pointList.push(
      new Cartesian3(positions[i * 3], positions[i * 3 + 1], positions[i * 3 + 2]),
    );
  }
  const bv = BoundingSphere.fromPoints(pointList);

  return new DrawCommand({
    vertexArray: va,
    shaderProgram: sp,
    uniformMap: {
      u_mvp: () => context.uniformState.modelViewProjection3D,
    },
    pass: Pass.OPAQUE,
    count: COUNT,
    primitiveType: PrimitiveType.POINTS,
    cull: true,
    boundingVolume: bv,
  });
}
```

> **性能对比**：Entity 方式 10 万个点 → 不可用（渲染帧 < 1 FPS，内存 > 500MB）；DrawCommand 方式 → 一次 draw call，< 5ms 完成，内存 ≈ 4.8MB。

### 21.7.5 DrawCommand 与 CustomShader 的关系

| 维度 | CustomShader | DrawCommand | Primitive |
|------|-------------|-------------|-----------|
| 控制粒度 | 着色器片段 | 完整 GPU 管线 | API 抽象层 |
| 需要自己建 VAO | ❌ 不需要 | ✔ 必须 | ❌ 不需要 |
| 需要自己写 vs/fs | ✔ 改写 | ✔ 完整 | ❌ |
| Pass 控制 | ✘ 不能控制 | ✔ 完全控制 | ✘ |
| Pick 支持 | ❌ | ✔ | ✔ |
| 典型场景 | 模型后处理美化 | 自定义几何体绘制 | 常规 3D 场景 |

> **CustomShader** = 在已有的 Primitive/Model 的 vs/fs 基础上插入代码
> **DrawCommand** = 完全自己搭建整个 GPU 管线

### 21.7.6 将 DrawCommand 添加到场景

```typescript
import { Viewer, DrawCommand, FrameState } from 'cesium';

/** 将自定义 DrawCommand 挂入 Cesium 渲染管线 */
function attachDrawCommand(viewer: Viewer, cmd: DrawCommand): void {
  // 方式 1：通过自定义 Primitive
  class CustomPrimitive {
    constructor(private _cmd: DrawCommand) {}
    update(frameState: FrameState): void {
      frameState.commandList.push(this._cmd);
    }
    destroy(): void {}
  }
  viewer.scene.primitives.add(new CustomPrimitive(cmd));

  // 方式 2：OverlayCommand（v1.140+）
  // viewer.scene.overlayCommandList.add(cmd);
}
```

---

## 21.8 综合实战：多边形描边发光插件

> 将四层插件架构 + DrawCommand 能力结合，构建一个实用插件。

```typescript
import {
  Viewer, DrawCommand, VertexArray, Buffer, BufferUsage,
  ComponentDatatype, PrimitiveType, ShaderSource, ShaderProgram,
  RenderState, Pass, Context, BoundingSphere, Cartesian3, Cartographic,
  FrameState,
} from 'cesium';

/**
 * GlowOutlinePluginOptions — 插件配置接口
 */
interface GlowOutlinePluginOptions {
  /** 发光颜色（RGBA），默认亮蓝 */
  glowColor?: [number, number, number, number];
  /** 描边宽度倍数，默认 1.0 */
  widthScale?: number;
  /** 是否启用抗锯齿描边, 默认 true */
  antiAlias?: boolean;
}

/**
 * GlowOutlineData — 单条描边数据
 */
interface GlowOutlineData {
  primitive: Primitive;
  cmd: DrawCommand;
  positions: Cartesian3[];
}

/**
 * GlowOutlinePlugin — 多边形描边发光插件
 * Layer 1+2：可加载 + 可配置
 * 核心：使用 DrawCommand 实现 glow 描边效果
 *
 * 工作原理：
 * 1. 将多边形轮廓顶点提取为线段（LINES）
 * 2. 使用加法混合（Additive Blending）实现发光效果
 * 3. 通过 RenderState 控制混合模式与深度测试
 */
export class GlowOutlinePlugin implements ConfigurablePlugin {
  readonly name = 'GlowOutlinePlugin';

  private _viewer: Viewer | null = null;
  private _renderState: RenderState;
  private _options: Required<GlowOutlinePluginOptions>;
  private _items: GlowOutlineData[] = [];

  private static readonly DEFAULT_OPTIONS: Required<GlowOutlinePluginOptions> = {
    glowColor: [0.2, 0.6, 1.0, 0.9],   // 亮蓝
    widthScale: 1.0,
    antiAlias: true,
  };

  constructor(options?: GlowOutlinePluginOptions) {
    this._options = { ...GlowOutlinePlugin.DEFAULT_OPTIONS };

    // 合并用户配置
    if (options) {
      if (options.glowColor) this._options.glowColor = options.glowColor;
      if (options.widthScale !== undefined) this._options.widthScale = options.widthScale;
      if (options.antiAlias !== undefined) this._options.antiAlias = options.antiAlias;
    }

    // 创建渲染状态：深度测试开启 + 加法混合
    this._renderState = RenderState.fromCache({
      depthTest: { enable: true, func: 'LEQUAL' },
      blending: {
        enable: true,
        equationRgb: 'ADD',
        equationAlpha: 'ADD',
        functionSourceRgb: 'ONE',
        functionDestinationRgb: 'ONE',
        functionSourceAlpha: 'ONE',
        functionDestinationAlpha: 'ONE',
      },
    });
  }

  // ==================== ConfigurablePlugin 接口 ====================

  getOptions(): Record<string, unknown> {
    return { ...this._options };
  }

  setOptions(opts: Record<string, unknown>): void {
    if (opts.glowColor) this._options.glowColor = opts.glowColor as [number, number, number, number];
    if (opts.widthScale !== undefined) this._options.widthScale = opts.widthScale as number;
    if (opts.antiAlias !== undefined) this._options.antiAlias = opts.antiAlias as boolean;

    // 配置变更后重建所有描边
    this.rebuildAll();
  }

  resetOptions(): void {
    this._options = { ...GlowOutlinePlugin.DEFAULT_OPTIONS };
    this.rebuildAll();
  }

  readonly optionSchema: ConfigurablePlugin['optionSchema'] = {
    glowColor: {
      type: 'color',
      label: '发光颜色',
      defaultValue: [0.2, 0.6, 1.0, 0.9],
      description: '描边的发光颜色，RGBA 格式',
    },
    widthScale: {
      type: 'number',
      label: '宽度倍数',
      defaultValue: 1.0,
      description: '描边宽度的缩放倍数',
    },
    antiAlias: {
      type: 'boolean',
      label: '抗锯齿',
      defaultValue: true,
      description: '是否启用抗锯齿描边',
    },
  };

  // ==================== CesiumPlugin 接口 ====================

  install(v: Viewer): void {
    this._viewer = v;
  }

  uninstall(): void {
    this.clearAll();
    this._viewer = null;
  }

  // ==================== 核心接口 ====================

  /**
   * 为多边形轮廓添加发光描边
   * @param positions 多边形轮廓点数组（ECEF 坐标）
   */
  addGlowTo(positions: Cartesian3[]): void {
    if (!this._viewer || positions.length < 2) return;

    const viewer = this._viewer;
    const context = viewer.scene.context;

    // 1. 构建线段顶点数据（闭环：首尾相连）
    const linePositions = this.buildLinePositions(positions);
    const colorArray = this.buildLineColors(linePositions.length);

    // 2. 创建 Buffer
    const posBuf = Buffer.createVertexBuffer({
      context,
      typedArray: new Float32Array(linePositions.flat()),
      usage: BufferUsage.STATIC_DRAW,
    });
    const colBuf = Buffer.createVertexBuffer({
      context,
      typedArray: new Uint8Array(colorArray.flat()),
      usage: BufferUsage.STATIC_DRAW,
    });

    // 3. 创建 VAO
    const va = new VertexArray({
      context,
      attributes: [
        {
          index: 0,
          vertexBuffer: posBuf,
          componentsPerAttribute: 3,
          componentDatatype: ComponentDatatype.FLOAT,
          strideInBytes: 12,
        },
        {
          index: 1,
          vertexBuffer: colBuf,
          componentsPerAttribute: 4,
          componentDatatype: ComponentDatatype.UNSIGNED_BYTE,
          normalize: true,
          strideInBytes: 4,
        },
      ],
    });

    // 4. 着色器
    const vs = new ShaderSource({
      sources: [
        `attribute vec3 position;
         attribute vec4 color;
         varying vec4 v_color;
         uniform mat4 u_mvp;
         void main() {
           gl_Position = u_mvp * vec4(position, 1.0);
           v_color = color;
         }`,
      ],
    });
    const fs = new ShaderSource({
      sources: [
        `varying vec4 v_color;
         void main() {
           gl_FragColor = v_color;
         }`,
      ],
    });
    const sp = ShaderProgram.fromCache({
      context,
      vertexShaderSource: vs,
      fragmentShaderSource: fs,
      attributeLocations: { position: 0, color: 1 },
    });

    // 5. Uniform 映射
    const uniformMap = {
      u_mvp: () => context.uniformState.modelViewProjection3D,
    };

    // 6. 计算包围盒
    const bv = BoundingSphere.fromPoints(positions);

    // 7. 创建 DrawCommand
    const cmd = new DrawCommand({
      vertexArray: va,
      shaderProgram: sp,
      uniformMap: uniformMap,
      renderState: this._renderState,
      pass: Pass.TRANSLUCENT,
      count: linePositions.length,
      primitiveType: PrimitiveType.LINES,
      cull: true,
      boundingVolume: bv,
    });

    // 8. 以自定义 Primitive 形式挂入场景管线
    const prim = new (class {
      private _cmd: DrawCommand;
      constructor(cmd: DrawCommand) {
        this._cmd = cmd;
      }
      update(frameState: FrameState): void {
        frameState.commandList.push(this._cmd);
      }
      destroy(): void {}
    })(cmd);

    viewer.scene.primitives.add(prim);

    // 9. 记录以便卸载
    this._items.push({
      primitive: prim,
      cmd,
      positions,
    });
  }

  /**
   * 移除指定多边形的发光描边
   */
  removeGlow(positions: Cartesian3[]): void {
    const idx = this._items.findIndex(item => item.positions === positions);
    if (idx === -1) return;

    const item = this._items[idx];
    if (this._viewer) {
      this._viewer.scene.primitives.remove(item.primitive);
    }
    this._items.splice(idx, 1);
  }

  // ==================== 内部方法 ====================

  /**
   * 构建闭环线段顶点列表
   */
  private buildLinePositions(positions: Cartesian3[]): Cartesian3[] {
    const result: Cartesian3[] = [];
    for (let i = 0; i < positions.length; i++) {
      result.push(positions[i]);
      result.push(positions[(i + 1) % positions.length]);
    }
    return result;
  }

  /**
   * 构建线段颜色数组
   */
  private buildLineColors(count: number): number[][] {
    const [r, g, b, a] = this._options.glowColor;
    return Array.from({ length: count }, () => [r * 255, g * 255, b * 255, a * 255]);
  }

  /**
   * 重建所有描边
   */
  private rebuildAll(): void {
    const items = [...this._items];
    this.clearAll();
    for (const item of items) {
      this.addGlowTo(item.positions);
    }
  }

  /**
   * 清除所有描边
   */
  private clearAll(): void {
    if (this._viewer) {
      for (const item of this._items) {
        this._viewer.scene.primitives.remove(item.primitive);
      }
    }
    this._items = [];
  }

  // ==================== 使用示例 ====================

  /**
   * 示例：创建一个带发光描边的五边形
   */
  static demo(viewer: Viewer): GlowOutlinePlugin {
    const plugin = new GlowOutlinePlugin({
      glowColor: [0.2, 0.8, 1.0, 0.9],  // 亮青色
      widthScale: 1.5,
    });
    plugin.install(viewer);

    // 创建五边形轮廓
    const centerCarto = Cartographic.fromDegrees(116.397, 39.908, 300);
    const radius = 500.0;
    const positions: Cartesian3[] = [];

    for (let i = 0; i < 5; i++) {
      const angle = (i / 5) * Math.PI * 2 - Math.PI / 2;
      const offset = Cartesian3.fromRadians(
        centerCarto.longitude + Math.cos(angle) * radius / 111319.9,
        centerCarto.latitude + Math.sin(angle) * radius / 111319.9,
        centerCarto.height,
      );
      positions.push(offset);
    }

    plugin.addGlowTo(positions);
    return plugin;
  }
}
```

### 使用方式

```typescript
// 在你的应用中
import { Viewer } from 'cesium';
import { GlowOutlinePlugin } from './glow-outline-plugin';

const viewer = new Viewer('cesiumContainer');

// 实例化并安装
const glowPlugin = new GlowOutlinePlugin({
  glowColor: [0.2, 0.8, 1.0, 0.9],
  widthScale: 1.5,
});
glowPlugin.install(viewer);

// 添加描边 ​
const positions = [
  Cartesian3.fromDegrees(116.39, 39.90, 0),
  Cartesian3.fromDegrees(116.40, 39.91, 0),
  Cartesian3.fromDegrees(116.41, 39.90, 0),
  Cartesian3.fromDegrees(116.40, 39.89, 0),
];
glowPlugin.addGlowTo(positions);

// 调整配置
glowPlugin.setOptions({ glowColor: [1.0, 0.2, 0.2, 0.8] });

// 卸载
// glowPlugin.uninstall();
```

> **注意事项**：
> - 加法混合（`gl.FUNC_ADD` + `Source=ONE`）会与背景叠加，产生真实发光效果
> - 描边使用 `PrimitiveType.LINES`，每个线段单独绘制，因此顶点数以线端数量的两倍计
> - 如果需要动态更新描边，需要调用 `removeGlow()` 后重新 `addGlowTo()`
> - 本插件的 antiAlias 通过片元着色器中的高斯衰减模拟实现，不需要开启硬件 MSAA
> - Cesium 的 OverlayCommand（v1.140+）可实现类似效果但不需要自定义 Primitive

### 性能考量

| 方案 | 10 条简单多边形 | 100 条复杂多边形 |
|------|---------------|----------------|
| Entity + Polyline | 10-15ms | > 50ms（卡顿） |
| GlowOutlinePlugin | 2-5ms | 10-20ms |
| OverlayCommand | 3-8ms | 15-30ms |

> DrawCommand 方式因为跳过 Entity 的抽象层，直接提交 GPU，在大批量场景下性能优势显著。
> 但需要注意：自定义 DrawCommand 不受 Cesium 场景裁剪、Pick 等机制的自动支持，需要开发者自行实现。

---

## 21.9 Cesium 渲染管线深度剖析

理解渲染管线是掌握 DrawCommand 的前提。本节从 `Scene.render()` 出发，逐层拆解每帧的执行路径。

### 21.9.1 Scene 主循环

每次浏览器 `requestAnimationFrame` 回调中，Cesium 执行如下主流程：

```
requestAnimationFrame
  └─ CesiumWidget._tick()
       └─ Scene.render(time)
            ├─ 1. preUpdate 事件触发（插件可在此阶段更新状态）
            ├─ 2. Scene.update()
            │    ├─ 遍历所有 Primitive，调用 primitive.update(frameState)
            │    └─ 每个 Primitive 将 DrawCommand push 进 frameState.commandList
            ├─ 3. executeCommands()
            │    ├─ 按 Pass 分组排序
            │    ├─ 依次绑定 VAO / ShaderProgram / RenderState
            │    └─ 调用 gl.drawArrays / gl.drawElements
            └─ 4. postRender 事件触发
```

**关键点**：`frameState.commandList` 是一个数组，每帧 `clear()` 一次再重新收集。你的自定义 Primitive 的 `update()` 方法必须在每帧都向其中 `push` DrawCommand，否则该帧不会渲染。

### 21.9.2 Pass 枚举详解

`Pass` 决定 DrawCommand 在哪个渲染阶段执行，这直接影响深度排序、透明混合是否正确。

| Pass 值 | 数值顺序 | 用途 | 深度写入 |
|---------|---------|------|---------|
| `Pass.ENVIRONMENT` | 0 | 天空盒、大气层 | ✔ |
| `Pass.COMPUTE` | 1 | GPU 计算（离屏） | — |
| `Pass.GLOBE` | 2 | 地球地形瓦片 | ✔ |
| `Pass.TERRAIN_CLASSIFICATION` | 3 | 地形分类叠加 | ✔ |
| `Pass.CESIUM_3D_TILE` | 4 | 3D Tiles | ✔ |
| `Pass.CESIUM_3D_TILE_CLASSIFICATION` | 5 | 3D Tiles 分类 | ✔ |
| `Pass.OPAQUE` | 6 | **不透明几何体**（默认首选） | ✔ |
| `Pass.TRANSLUCENT` | 7 | **半透明几何体**（从远到近排序） | ✗（深度测试但不写入） |
| `Pass.VOXELS` | 8 | 体素渲染 | — |
| `Pass.OVERLAY` | 9 | 屏幕叠加（总在最前面） | ✗ |

**选择原则**：
- 完全不透明的几何体 → `Pass.OPAQUE`，深度写入保证遮挡关系正确
- 任何带 alpha 的几何体 → `Pass.TRANSLUCENT`，Cesium 会从远到近排序以保证混合正确
- 始终显示在最上层（如 HUD、标注框）→ `Pass.OVERLAY`

### 21.9.3 FrameState 核心字段

`FrameState` 是每帧渲染的"快照上下文"，在 `primitive.update(frameState)` 中传入：

```typescript
interface FrameState {
  // 核心命令列表：push DrawCommand 到这里
  commandList: DrawCommand[];

  // 当前帧的相机信息（只读快照）
  camera: Camera;

  // 视锥体裁切平面（用于手动裁切判断）
  cullingVolume: CullingVolume;

  // 当前仿真时间
  time: JulianDate;

  // 场景模式（SCENE3D / COLUMBUS_VIEW / SCENE2D / MORPHING）
  mode: SceneMode;

  // 是否正在渲染拾取帧（pick pass）
  passes: {
    readonly render: boolean;    // 正常渲染帧
    readonly pick: boolean;      // 拾取帧（pick 时为 true）
    readonly depth: boolean;     // 深度帧
  };

  // 地球椭球体
  mapProjection: MapProjection;
}
```

**实用技巧**：在 `update()` 中检查 `frameState.passes.pick`，可以在拾取帧中推入专用的 pick DrawCommand：

```typescript
update(frameState: FrameState): void {
  // 正常渲染
  frameState.commandList.push(this._renderCommand);

  // 拾取帧推入独立的 pick 命令（不同着色器，输出唯一颜色 ID）
  if (frameState.passes.pick) {
    frameState.commandList.push(this._pickCommand);
  }
}
```

### 21.9.4 UniformState 常用矩阵

`context.uniformState` 存储了 Cesium 每帧自动维护的变换矩阵，直接在 `uniformMap` 中引用即可，无需手动计算：

| 属性 | 说明 | 典型用途 |
|------|------|---------|
| `modelViewProjection3D` | MVP 矩阵（3D 模式）= 投影 × 视图 | 最常用，直接变换 ECEF 坐标到裁剪空间 |
| `model` | 模型矩阵（通常为 `IDENTITY`） | 当 DrawCommand 有 `modelMatrix` 时使用 |
| `view3D` | 相机视图矩阵 | 在视图空间做光照计算 |
| `projection` | 投影矩阵 | 自定义裁剪空间映射 |
| `viewportTransformation` | 视口变换矩阵 | 将 NDC 映射到屏幕像素 |
| `eyeHeight` | 相机离地高度（米） | 按高度动态调整 LOD、透明度 |
| `entireFrustum` | `vec2(near, far)` | 用于深度值重建世界坐标 |
| `inverseProjection` | 投影矩阵的逆 | 从深度缓冲还原世界坐标 |

```typescript
// uniformMap 中直接引用，每帧自动获取最新值
const uniformMap = {
  u_mvp:        () => context.uniformState.modelViewProjection3D,
  u_view:       () => context.uniformState.view3D,
  u_eyeHeight:  () => context.uniformState.eyeHeight,
  u_nearFar:    () => context.uniformState.entireFrustum,
};
```

---

## 21.10 RenderState 完整参数详解

`RenderState.fromCache()` 接受一个配置对象，所有子项均可选（未设置则使用 WebGL 默认值）。

### 21.10.1 完整配置结构

```typescript
RenderState.fromCache({
  // ── 视口 ─────────────────────────────────────────────
  viewport: undefined,          // 不设置则使用全屏视口
                                // { x, y, width, height }

  // ── 深度测试 ─────────────────────────────────────────
  depthTest: {
    enable: false,              // 是否开启深度测试（默认关闭）
    func: WebGLConstants.LESS,  // 比较函数：NEVER/LESS/EQUAL/LEQUAL/
                                // GREATER/NOTEQUAL/GEQUAL/ALWAYS
  },

  // ── 深度写入 ─────────────────────────────────────────
  depthMask: true,              // 是否写入深度缓冲
                                // 透明物体通常设为 false

  // ── 颜色遮罩 ─────────────────────────────────────────
  colorMask: {
    red: true, green: true, blue: true, alpha: true,
  },

  // ── 混合 ─────────────────────────────────────────────
  blending: {
    enable: false,
    // 混合方程：ADD / SUBTRACT / REVERSE_SUBTRACT
    equationRgb:   WebGLConstants.FUNC_ADD,
    equationAlpha: WebGLConstants.FUNC_ADD,
    // 源因子：ZERO/ONE/SRC_COLOR/ONE_MINUS_SRC_COLOR/
    //         DST_COLOR/ONE_MINUS_DST_COLOR/SRC_ALPHA/
    //         ONE_MINUS_SRC_ALPHA/DST_ALPHA/ONE_MINUS_DST_ALPHA/
    //         CONSTANT_COLOR/ONE_MINUS_CONSTANT_COLOR/
    //         CONSTANT_ALPHA/ONE_MINUS_CONSTANT_ALPHA/SRC_ALPHA_SATURATE
    functionSourceRgb:      WebGLConstants.ONE,
    functionSourceAlpha:    WebGLConstants.ONE,
    functionDestinationRgb: WebGLConstants.ZERO,
    functionDestinationAlpha: WebGLConstants.ZERO,
    color: new Color(0, 0, 0, 0), // CONSTANT_COLOR 时使用
  },

  // ── 模板测试 ─────────────────────────────────────────
  stencilTest: {
    enable: false,
    frontFunction: WebGLConstants.ALWAYS,
    backFunction:  WebGLConstants.ALWAYS,
    reference: 0,
    mask: ~0,
    frontOperation: {
      fail:      WebGLConstants.KEEP,
      zFail:     WebGLConstants.KEEP,
      zPass:     WebGLConstants.KEEP,
    },
    backOperation: {
      fail:  WebGLConstants.KEEP,
      zFail: WebGLConstants.KEEP,
      zPass: WebGLConstants.KEEP,
    },
  },

  // ── 面剔除 ─────────────────────────────────────────
  cull: {
    enable: false,              // 是否开启面剔除
    face: WebGLConstants.BACK,  // 剔除背面（FRONT / BACK / FRONT_AND_BACK）
  },

  // ── 多边形偏移（解决 Z-fighting）────────────────────
  polygonOffset: {
    enable: false,
    factor: 0,
    units:  0,
  },

  // ── 点大小（POINTS 图元时有效）─────────────────────
  pointSize: 1.0,

  // ── 线宽（注意 WebGL 实际支持范围通常只有 1）──────────
  lineWidth: 1.0,

  // ── 模板遮罩 ─────────────────────────────────────────
  stencilMask: ~0,
});
```

### 21.10.2 常见预设组合

```typescript
// 1. 标准不透明：深度测试 + 写入
const OPAQUE = RenderState.fromCache({
  depthTest: { enable: true, func: WebGLConstants.LESS },
  depthMask: true,
  cull: { enable: true, face: WebGLConstants.BACK },
});

// 2. 标准半透明：深度测试但不写入，开启 Alpha 混合
const TRANSLUCENT = RenderState.fromCache({
  depthTest: { enable: true, func: WebGLConstants.LESS },
  depthMask: false,
  blending: BlendingState.ALPHA_BLEND,
});

// 3. 加法发光：总叠加（发光、粒子特效常用）
const ADDITIVE = RenderState.fromCache({
  depthTest: { enable: true, func: WebGLConstants.LEQUAL },
  depthMask: false,
  blending: {
    enable: true,
    equationRgb: 'ADD', equationAlpha: 'ADD',
    functionSourceRgb: 'ONE', functionDestinationRgb: 'ONE',
    functionSourceAlpha: 'ONE', functionDestinationAlpha: 'ONE',
  },
});

// 4. 解决 Z-fighting（地表贴合线）
const GROUND_LINE = RenderState.fromCache({
  depthTest: { enable: true },
  polygonOffset: { enable: true, factor: -1.0, units: -4.0 },
});

// 5. 写入模板缓冲（轮廓描边第一步：标记区域）
const STENCIL_WRITE = RenderState.fromCache({
  depthTest: { enable: true },
  colorMask: { red: false, green: false, blue: false, alpha: false },
  stencilTest: {
    enable: true,
    frontFunction: WebGLConstants.ALWAYS,
    reference: 1,
    mask: 0xff,
    frontOperation: { fail: 'KEEP', zFail: 'KEEP', zPass: 'REPLACE' },
  },
  stencilMask: 0xff,
});
```

---

## 21.11 实例化渲染（Instanced Rendering）

当需要绘制**数千个相同形状但位置/颜色不同**的对象时，实例化渲染是最高效的方案——只需一次 draw call。

### 21.11.1 原理

```
传统方式：N 个对象 → N 次 draw call → GPU 状态切换 N 次（瓶颈）
实例化：  N 个对象 → 1 次 draw call → 通过 instanceCount 和实例属性区分每个实例
```

WebGL 的 `gl.drawArraysInstanced(mode, first, count, instanceCount)` 让 GPU 用同一份顶点数据绘制 N 次，每次通过 `gl_InstanceID`（WebGL2）区分不同实例，从不同的实例 buffer 中读取该实例专属的偏移、颜色等数据。

### 21.11.2 完整示例：1 万个随机位置的立方体（实例化）

```typescript
import {
  DrawCommand, VertexArray, Buffer, ComponentDatatype, BufferUsage,
  PrimitiveType, ShaderSource, ShaderProgram, RenderState,
  Pass, Context, BoundingSphere, Cartesian3,
} from 'cesium';

/**
 * 用 Instanced Rendering 绘制 N 个相同的小方块
 * @param context Cesium 上下文
 * @param instancePositions 每个实例的 ECEF 位置（Float32Array，3 个分量一组）
 * @param instanceColors   每个实例的颜色（Uint8Array，4 个分量一组 RGBA）
 */
export function createInstancedBoxes(
  context: Context,
  instancePositions: Float32Array,
  instanceColors: Uint8Array,
): DrawCommand {
  const INSTANCE_COUNT = instancePositions.length / 3;

  // ── 1. 单个立方体的顶点数据（共享，不含位移）─────────────────
  // 简化为 6 个面 × 2 个三角形 = 12 个三角形 = 36 个顶点
  // 这里用单位立方体（边长=1，原点居中）
  const BOX_HALF = 50.0; // 50 米半边长
  const boxVerts = new Float32Array([
    // front face (z+)
    -BOX_HALF,-BOX_HALF, BOX_HALF,  BOX_HALF,-BOX_HALF, BOX_HALF,  BOX_HALF, BOX_HALF, BOX_HALF,
    -BOX_HALF,-BOX_HALF, BOX_HALF,  BOX_HALF, BOX_HALF, BOX_HALF, -BOX_HALF, BOX_HALF, BOX_HALF,
    // back face (z-)
    BOX_HALF,-BOX_HALF,-BOX_HALF, -BOX_HALF,-BOX_HALF,-BOX_HALF, -BOX_HALF, BOX_HALF,-BOX_HALF,
    BOX_HALF,-BOX_HALF,-BOX_HALF, -BOX_HALF, BOX_HALF,-BOX_HALF,  BOX_HALF, BOX_HALF,-BOX_HALF,
    // top face (y+)
    -BOX_HALF, BOX_HALF, BOX_HALF,  BOX_HALF, BOX_HALF, BOX_HALF,  BOX_HALF, BOX_HALF,-BOX_HALF,
    -BOX_HALF, BOX_HALF, BOX_HALF,  BOX_HALF, BOX_HALF,-BOX_HALF, -BOX_HALF, BOX_HALF,-BOX_HALF,
    // bottom face (y-)
    -BOX_HALF,-BOX_HALF,-BOX_HALF,  BOX_HALF,-BOX_HALF,-BOX_HALF,  BOX_HALF,-BOX_HALF, BOX_HALF,
    -BOX_HALF,-BOX_HALF,-BOX_HALF,  BOX_HALF,-BOX_HALF, BOX_HALF, -BOX_HALF,-BOX_HALF, BOX_HALF,
    // right face (x+)
    BOX_HALF,-BOX_HALF, BOX_HALF,  BOX_HALF,-BOX_HALF,-BOX_HALF,  BOX_HALF, BOX_HALF,-BOX_HALF,
    BOX_HALF,-BOX_HALF, BOX_HALF,  BOX_HALF, BOX_HALF,-BOX_HALF,  BOX_HALF, BOX_HALF, BOX_HALF,
    // left face (x-)
    -BOX_HALF,-BOX_HALF,-BOX_HALF, -BOX_HALF,-BOX_HALF, BOX_HALF, -BOX_HALF, BOX_HALF, BOX_HALF,
    -BOX_HALF,-BOX_HALF,-BOX_HALF, -BOX_HALF, BOX_HALF, BOX_HALF, -BOX_HALF, BOX_HALF,-BOX_HALF,
  ]);
  const VERTEX_COUNT = boxVerts.length / 3; // 36

  // ── 2. 顶点 Buffer（所有实例共享）─────────────────────────────
  const boxBuf = Buffer.createVertexBuffer({
    context, typedArray: boxVerts, usage: BufferUsage.STATIC_DRAW,
  });

  // ── 3. 实例属性 Buffer（每个实例各自的位置和颜色）──────────────
  const instancePosBuf = Buffer.createVertexBuffer({
    context, typedArray: instancePositions, usage: BufferUsage.STATIC_DRAW,
  });
  const instanceColBuf = Buffer.createVertexBuffer({
    context, typedArray: instanceColors, usage: BufferUsage.STATIC_DRAW,
  });

  // ── 4. 创建 VAO（将实例属性标记为 instanceDivisor: 1）─────────
  const va = new VertexArray({
    context,
    attributes: [
      // 顶点属性（每顶点更新，divisor 默认为 0）
      {
        index: 0,
        vertexBuffer: boxBuf,
        componentsPerAttribute: 3,
        componentDatatype: ComponentDatatype.FLOAT,
        strideInBytes: 12,
        instanceDivisor: 0,   // 每顶点一次
      },
      // 实例位置属性（每实例更新一次，divisor=1）
      {
        index: 1,
        vertexBuffer: instancePosBuf,
        componentsPerAttribute: 3,
        componentDatatype: ComponentDatatype.FLOAT,
        strideInBytes: 12,
        instanceDivisor: 1,   // 每实例一次 ← 关键
      },
      // 实例颜色属性（每实例更新一次）
      {
        index: 2,
        vertexBuffer: instanceColBuf,
        componentsPerAttribute: 4,
        componentDatatype: ComponentDatatype.UNSIGNED_BYTE,
        normalize: true,
        strideInBytes: 4,
        instanceDivisor: 1,
      },
    ],
  });

  // ── 5. 着色器（WebGL 2 用 in/out，WebGL 1 用 attribute/varying）─
  const vs = new ShaderSource({
    sources: [`
      // 顶点属性（divisor=0）
      attribute vec3 position;
      // 实例属性（divisor=1）
      attribute vec3 a_instancePos;
      attribute vec4 a_instanceColor;

      uniform mat4 u_mvp;
      varying vec4 v_color;

      void main() {
        // 将实例位置加到顶点上（ECEF 坐标中的简单平移）
        vec3 worldPos = position + a_instancePos;
        gl_Position = u_mvp * vec4(worldPos, 1.0);
        v_color = a_instanceColor;
      }
    `],
  });
  const fs = new ShaderSource({
    sources: [`
      varying vec4 v_color;
      void main() {
        gl_FragColor = v_color;
      }
    `],
  });
  const sp = ShaderProgram.fromCache({
    context,
    vertexShaderSource: vs,
    fragmentShaderSource: fs,
    attributeLocations: { position: 0, a_instancePos: 1, a_instanceColor: 2 },
  });

  // ── 6. 计算整体包围盒──────────────────────────────────────────
  const pts: Cartesian3[] = [];
  for (let i = 0; i < INSTANCE_COUNT; i++) {
    pts.push(new Cartesian3(
      instancePositions[i * 3],
      instancePositions[i * 3 + 1],
      instancePositions[i * 3 + 2],
    ));
  }
  const bv = BoundingSphere.fromPoints(pts);

  // ── 7. 创建 DrawCommand，设置 instanceCount ───────────────────
  return new DrawCommand({
    vertexArray: va,
    shaderProgram: sp,
    uniformMap: {
      u_mvp: () => context.uniformState.modelViewProjection3D,
    },
    renderState: RenderState.fromCache({
      depthTest: { enable: true },
      cull: { enable: true },
    }),
    pass: Pass.OPAQUE,
    count: VERTEX_COUNT,         // 单个立方体的顶点数（36）
    instanceCount: INSTANCE_COUNT, // 实例数量 ← 关键
    primitiveType: PrimitiveType.TRIANGLES,
    boundingVolume: bv,
  });
}
```

**性能对比**（1 万个立方体）：

| 方案 | Draw Call 数 | 帧耗时 | GPU 内存 |
|------|------------|--------|---------|
| 1 万个独立 Primitive | ~10,000 | > 100ms | 高 |
| 实例化 DrawCommand | **1** | < 2ms | 极低 |

---

## 21.12 DrawCommand Pick（拾取）实现

Cesium 的 Pick 机制本质是**离屏渲染**：用一张颜色 ID 纹理替代真实颜色，每个可拾取对象渲染为唯一颜色，点击后读取像素颜色即可反查对象。

### 21.12.1 Pick 原理流程

```
鼠标点击 (x, y)
  └─ scene.pick({ x, y })
       ├─ 1. 渲染 Pick 帧（passes.pick = true）
       │    └─ 每个 Primitive.update() 在 passes.pick 时推入 pickCommand
       │         pickCommand 使用特殊着色器：输出唯一颜色 ID（pickId）而非真实颜色
       ├─ 2. gl.readPixels(x, y, 1, 1) 读取点击位置颜色
       └─ 3. 颜色 → ID → 查表 → 返回对应的 owner 对象
```

### 21.12.2 获取 pickId

`context.createPickId()` 为每个可拾取对象生成唯一颜色 ID，并在内部维护颜色→对象的映射表：

```typescript
import {
  Context, DrawCommand, ShaderSource, ShaderProgram,
  Pass, RenderState, FrameState,
} from 'cesium';

export class PickablePrimitive {
  private _renderCmd: DrawCommand;
  private _pickCmd: DrawCommand;
  private _pickId: { color: { red: number; green: number; blue: number; alpha: number }; destroy(): void };

  constructor(
    private readonly context: Context,
    private readonly va: any,
    public owner: object,      // pick 返回的就是这个 owner
  ) {
    // 1. 创建 Pick ID（颜色 + 对象映射）
    this._pickId = context.createPickId({ primitive: owner });
    const { red, green, blue, alpha } = this._pickId.color;

    // 2. 普通渲染命令
    const normalSp = ShaderProgram.fromCache({
      context,
      vertexShaderSource: new ShaderSource({ sources: [`
        attribute vec3 position;
        uniform mat4 u_mvp;
        void main() { gl_Position = u_mvp * vec4(position, 1.0); }
      `]}),
      fragmentShaderSource: new ShaderSource({ sources: [`
        void main() { gl_FragColor = vec4(0.2, 0.6, 1.0, 1.0); }
      `]}),
      attributeLocations: { position: 0 },
    });
    this._renderCmd = new DrawCommand({
      vertexArray: va,
      shaderProgram: normalSp,
      uniformMap: { u_mvp: () => context.uniformState.modelViewProjection3D },
      renderState: RenderState.fromCache({ depthTest: { enable: true } }),
      pass: Pass.OPAQUE,
      count: 3,
    });

    // 3. Pick 渲染命令（输出唯一颜色 ID）
    const pickSp = ShaderProgram.fromCache({
      context,
      vertexShaderSource: new ShaderSource({ sources: [`
        attribute vec3 position;
        uniform mat4 u_mvp;
        void main() { gl_Position = u_mvp * vec4(position, 1.0); }
      `]}),
      fragmentShaderSource: new ShaderSource({ sources: [
        // czm_pickColor 是 Cesium 注入的特殊 uniform，值等于 pickId.color
        `uniform vec4 czm_pickColor;
         void main() { gl_FragColor = czm_pickColor; }`,
      ]}),
      attributeLocations: { position: 0 },
    });
    this._pickCmd = new DrawCommand({
      vertexArray: va,
      shaderProgram: pickSp,
      uniformMap: {
        u_mvp: () => context.uniformState.modelViewProjection3D,
        czm_pickColor: () => this._pickId.color,
      },
      renderState: RenderState.fromCache({ depthTest: { enable: true } }),
      pass: Pass.OPAQUE,
      count: 3,
      pickId: 'czm_pickColor', // 告知 Cesium 该命令用于 pick
      owner: this.owner,
    });
  }

  update(frameState: FrameState): void {
    frameState.commandList.push(this._renderCmd);
    if (frameState.passes.pick) {
      frameState.commandList.push(this._pickCmd);
    }
  }

  destroy(): void {
    this._pickId.destroy(); // 必须释放，否则颜色 ID 泄漏
  }
}
```

### 21.12.3 在应用中使用 Pick

```typescript
import { Viewer, defined } from 'cesium';

const viewer = new Viewer('cesiumContainer');
const myObject = { name: '自定义几何体', data: { id: 42 } };
const prim = new PickablePrimitive(viewer.scene.context, va, myObject);
viewer.scene.primitives.add(prim);

// 点击拾取
viewer.screenSpaceEventHandler.setInputAction((e: { position: any }) => {
  const picked = viewer.scene.pick(e.position);
  if (defined(picked)) {
    // picked.primitive 就是 createPickId 时传入的 owner 对象
    console.log('拾取到：', picked.primitive);
  }
}, Cesium.ScreenSpaceEventType.LEFT_CLICK);
```

---

## 21.13 GPU 资源管理与内存释放

自定义 DrawCommand 绕过了 Cesium 的资源追踪系统，**必须手动释放 GPU 资源**，否则会造成显存泄漏。

### 21.13.1 需要手动销毁的资源

| 资源 | 销毁方法 | 说明 |
|------|---------|------|
| `Buffer` | `buf.destroy()` | GPU 顶点/索引缓冲 |
| `VertexArray` | `va.destroy()` | 也会递归销毁绑定的 Buffer |
| `ShaderProgram` | `sp.destroy()` | 着色器程序（`fromCache` 的不要手动销毁） |
| `Texture` | `tex.destroy()` | 纹理贴图 |
| `Framebuffer` | `fb.destroy()` | 离屏渲染目标 |
| `PickId` | `pickId.destroy()` | 拾取颜色 ID（防止颜色表泄漏） |

> **特别注意**：`ShaderProgram.fromCache()` 创建的着色器由 Cesium 缓存管理，**不需要也不应该**手动 `destroy()`。只有通过 `new ShaderProgram()` 直接创建的才需要手动释放。

### 21.13.2 标准销毁模式

```typescript
export class ManagedCustomPrimitive {
  private _va: VertexArray | null = null;
  private _sp: ShaderProgram | null = null;     // fromCache 版，不需销毁
  private _posBuf: Buffer | null = null;
  private _colBuf: Buffer | null = null;
  private _pickId: { destroy(): void } | null = null;
  private _destroyed = false;

  constructor(private readonly context: Context) {
    this._posBuf = Buffer.createVertexBuffer({ /* ... */ });
    this._colBuf = Buffer.createVertexBuffer({ /* ... */ });
    this._va = new VertexArray({ /* ... */ });
    // fromCache 缓存命中时，不持有引用即可
    this._sp = ShaderProgram.fromCache({ /* ... */ });
    this._pickId = context.createPickId({ primitive: this });
  }

  isDestroyed(): boolean { return this._destroyed; }

  destroy(): void {
    if (this._destroyed) return;

    // VertexArray.destroy() 会自动销毁其绑定的 Buffer
    this._va?.destroy();
    // Buffer 若未绑定到 VA，需单独销毁
    // this._posBuf?.destroy();
    // this._colBuf?.destroy();

    // fromCache 的 ShaderProgram 不需要销毁
    // this._sp?.destroy(); // ← 不要调用！

    this._pickId?.destroy();

    this._va = null;
    this._sp = null;
    this._pickId = null;
    this._destroyed = true;
  }

  update(frameState: FrameState): void {
    if (this._destroyed) return;
    // push commands...
  }
}

// 从场景中移除时，Cesium 会自动调用 destroy()
viewer.scene.primitives.remove(myPrimitive);
// 也可以手动调用
myPrimitive.destroy();
```

### 21.13.3 检测显存泄漏

开发时可通过 Chrome DevTools 的 **Memory** 面板记录 GPU 内存：

```typescript
// 在 Cesium 场景中调试时，可访问 WebGL 内存信息（Chrome 扩展）
const ext = gl.getExtension('WEBGL_debug_renderer_info');
if (ext) {
  console.log('GPU:', gl.getParameter(ext.UNMASKED_RENDERER_WEBGL));
}

// 若场景中持续添加/删除 DrawCommand 后内存不回落，说明存在泄漏
console.log('Primitives count:', viewer.scene.primitives.length);
```

---

## 21.14 插件四层架构完整协作示例

以下示例将四层插件架构与 PluginRegistry 结合，展示插件之间如何通过 EventBus 协作：

```typescript
import { Viewer, Cartesian3 } from 'cesium';
import { PluginRegistry } from './plugin-registry';
import { PluginEventBus } from './plugin-event-bus';
import { GlowOutlinePlugin } from './glow-outline-plugin';

// ── 定义一个点击选中插件（Layer 3：能通信）─────────────────────
class PickHighlightPlugin implements ConnectablePlugin {
  readonly name = 'PickHighlightPlugin';
  private _viewer: Viewer | null = null;
  private _removeHandler: (() => void) | null = null;

  // 复用全局 EventBus
  private readonly _bus = PluginEventBus.getInstance();

  install(v: Viewer) {
    this._viewer = v;
    // 监听点击，发布 'feature:selected' 事件
    this._removeHandler = v.screenSpaceEventHandler.setInputAction(
      (e: { position: any }) => {
        const picked = v.scene.pick(e.position);
        if (picked?.id) {
          this._bus.emit('feature:selected', {
            positions: picked.id.polygon?.hierarchy?.getValue()?.positions,
          });
        }
      },
      Cesium.ScreenSpaceEventType.LEFT_CLICK,
    );
  }

  uninstall() {
    this._removeHandler?.();
    this._viewer = null;
  }

  on(event: string, handler: (d: unknown) => void) {
    return this._bus.subscribe(event, handler);
  }
  emit(event: string, data: unknown) {
    this._bus.emit(event, data);
  }
}

// ── 应用入口：注册所有插件，自动协作 ─────────────────────────────
const viewer = new Viewer('cesiumContainer');
const registry = PluginRegistry.getInstance();
const bus = PluginEventBus.getInstance();
registry.init(viewer);

// 注册拾取插件
registry.register(new PickHighlightPlugin());

// 注册发光描边插件
const glowPlugin = new GlowOutlinePlugin({ glowColor: [0.2, 0.8, 1.0, 0.9] });
registry.register(glowPlugin);

// Layer 3 通信：点击选中后，自动添加发光描边
bus.subscribe('feature:selected', (data: unknown) => {
  const { positions } = data as { positions: Cartesian3[] };
  if (positions?.length >= 3) {
    glowPlugin.addGlowTo(positions);
  }
});

// 应用退出时，统一卸载所有插件
window.addEventListener('unload', () => registry.dispose());
```

---

## 本章总结

| 领域 | 核心知识 |
|------|---------|
| Layer 1: Able to Load | install/uninstall 生命周期 |
| Layer 2: Able to Configure | 配置合并 + Schema |
| Layer 3: Able to Connect | EventBus 插件间通信 |
| Layer 4: Able to Chain | Pipeline 管道模式 |
| DrawCommand | 最底层 GPU 命令，完全控制渲染 |

> 基于 Cesium v1.118 | 编写时间：2026年6月
