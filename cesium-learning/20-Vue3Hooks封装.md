# 20 - Vue 3 Hooks 封装

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 前置要求：已完成 19-常用类封装
> 关联章节：19-常用类封装（类版本）、02-环境搭建（Vue3项目配置）

> 上一章用类的方式封装了 Cesium 的常用能力，本章在此基础上，将每个封装类进一步包装为 Vue 3 Composition API 的 **Hook**，让三维能力像 Vue 的 `ref` / `reactive` 一样自然地融入组件。

## 20.1 设计总览

### Vue 3 Composition API 与 Cesium 结合的优势

Cesium 是一个面向过程的、事件驱动的三维引擎，天然与 Component 驱动的 Vue 存在范式差异。Composition API 提供了理想的桥梁：

```mermaid
flowchart LR
    A[Cesium API] -->|包装为 Hook| B[Composable Functions]
    B -->|响应式状态| C[Vue组件]
    B -->|生命周期绑定| C
    C -->|事件/操作| B
    B -->|驱动| A
```

| 优势 | 说明 |
|------|------|
| **响应式状态** | Cesium 的相机位置、选中对象等变化自动反映到 UI |
| **生命周期对齐** | `onMounted` 初始化 / `onUnmounted` 清理，无内存泄漏 |
| **逻辑复用** | Hook 无状态、可组合，组件之间共享三维能力 |
| **Tree-shaking** | 仅打包用到的 Hook，产物更小 |
| **测试友好** | Viewer 可 mock，Hook 逻辑可单元测试 |

### 为什么选择 hooks 代替 mixins

```mermaid
flowchart TB
    subgraph Mixin模式
        M1[Mixin A: camera逻辑]
        M2[Mixin B: draw逻辑]
        C1[组件] --> M1
        C1 --> M2
        M1 -.->|命名冲突| M2
        M1 -.->|来源不明| C1
    end
    subgraph Hook模式
        H1[useCamera\n返回局部状态]
        H2[useDraw\n返回局部状态]
        C2[组件] -.->|解构赋值| H1
        C2 -.->|解构赋值| H2
    end
```

> **Mixins 的三大痛点在 Hooks 中全部解决**：命名冲突（变量来源不清）、隐式依赖（Mixin 间耦合）、类型推导困难。

### 本章 hooks 一览表

| Hook | 职责 | 依赖的封装类 | 返回 |
|------|------|-------------|------|
| `useViewer` | Viewer 初始化/销毁/状态 | `ViewerManager` | `viewer`, `ready`, `error` |
| `useCamera` | 相机状态/飞行/书签 | `CameraManager` | `position`, `flyTo`, `bookmark` |
| `useLayers` | 影像/地形/实体图层管理 | `LayerManager` | `layers`, `add`, `remove`, `toggle` |
| `useDraw` | 点线面绘制 | `DrawManager` | `drawingState`, `coordinates`, `startDraw` |
| `useMeasure` | 距离/面积/高度测量 | `MeasureManager` | `measureResult`, `start`, `stop`, `clear` |
| `useTooltip` | 屏幕气泡提示 | `TooltipManager` | `show`, `hide`, `update` |
| `useEventHandler` | 事件监听/防抖/自动清理 | `HandlerManager` | `onClick`, `onMouseMove` |
| `usePicker` | Entity/Primitive/3DTiles 拾取 | 直接调 Scene.pick | `pickResult`, `highlight` |

---

## 20.2 useViewer — Viewer 初始化 Hook

### 设计动机

每个使用 Cesium 的组件都需要先获取 Viewer 实例。如果组组件各自初始化 Viewer，会导致重复创建和多实例冲突。`useViewer` 封装了从初始化到清理的全生命周期，并以响应式状态暴露给组件。

### 接口签名

```typescript
interface UseViewerOptions {
  /** 容器 id 或 DOM 元素 */
  container: string | HTMLElement;
  /** Viewer 配置 */
  options?: ViewerOptions;
}

interface UseViewerReturn {
  /** 响应式 viewer 引用 */
  viewer: Ref<Viewer | null>;
  /** 初始化中 */
  loading: Ref<boolean>;
  /** 是否就绪 */
  ready: Ref<boolean>;
  /** 错误信息 */
  error: Ref<Error | null>;
  /** 手动销毁 */
  dispose: () => void;
}

function useViewer(opts: UseViewerOptions): UseViewerReturn;
```

### 完整源码

```typescript
import { ref, readonly, onMounted, onUnmounted, type Ref } from 'vue';
import { ViewerManager, type ViewerOptions } from './ViewerManager';

export interface UseViewerOptions {
  /** 容器 id 或 DOM 元素 */
  container: string | HTMLElement;
  /** Viewer 配置 */
  options?: ViewerOptions;
}

export interface UseViewerReturn {
  /** 响应式 viewer 引用 */
  viewer: Ref<Viewer | null>; // eslint-disable-line no-undef
  /** 初始化中 */
  loading: Ref<boolean>;
  /** 是否就绪 */
  ready: Ref<boolean>;
  /** 错误信息 */
  error: Ref<Error | null>;
  /** 手动销毁 */
  dispose: () => void;
}

/**
 * Viewer 初始化 Hook
 *
 * - 自动调用 ViewerManager.init 初始化
 * - 返回响应式 viewer 引用，组件内可直接使用
 * - 组件卸载时自动清理所有资源
 * - 支持 loading / error / ready 三种状态
 *
 * @example
 * ```vue
 * const { viewer, loading, ready, dispose } = useViewer({
 *   container: 'cesium-container',
 *   options: {
 *     viewerOptions: { animation: false }
 *   }
 * })
 * ```
 */
export function useViewer(opts: UseViewerOptions): UseViewerReturn {
  const viewer = ref<Viewer | null>(null);
  const loading = ref(true);
  const ready = ref(false);
  const error = ref<Error | null>(null);

  // ---- 初始化逻辑 ----
  async function initViewer(): Promise<void> {
    loading.value = true;
    error.value = null;
    try {
      const mgr = ViewerManager.getInstance();
      const instance = await mgr.init(opts.container, opts.options);
      viewer.value = instance;
      ready.value = true;
    } catch (err) {
      error.value = err instanceof Error ? err : new Error(String(err));
      console.error('[useViewer] 初始化失败:', err);
    } finally {
      loading.value = false;
    }
  }

  /** 手动销毁 Viewer 并重置所有状态 */
  function dispose(): void {
    const mgr = ViewerManager.getInstance();
    mgr.dispose();
    viewer.value = null;
    ready.value = false;
    loading.value = false;
    error.value = null;
  }

  onMounted(() => {
    initViewer();
  });

  onUnmounted(() => {
    dispose();
  });

  return {
    viewer,
    loading: readonly(loading),
    ready: readonly(ready),
    error: readonly(error),
    dispose,
  };
}
```

### 使用示例（Vue SFC）

```vue
<template>
  <div class="cesium-wrapper">
    <!-- 加载占位 -->
    <div v-if="loading" class="loading-overlay">
      <div class="spinner" />
      <span>正在初始化三维场景…</span>
    </div>

    <!-- 错误提示 -->
    <div v-if="error" class="error-overlay">
      <p>❌ 初始化失败：{{ error.message }}</p>
      <button @click="retry">重试</button>
    </div>

    <!-- 容器 -->
    <div id="cesium-container" class="cesium-container" />

    <!-- 就绪后显示操作面板 -->
    <div v-if="ready" class="toolbar">
      <span>✅ Cesium 已就绪</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useViewer } from './hooks/useViewer';

const { viewer, loading, ready, error, dispose } = useViewer({
  container: 'cesium-container',
  options: {
    viewerOptions: {
      animation: false,        // 隐藏动画控件
      timeline: false,         // 隐藏时间轴
      baseLayerPicker: false,  // 隐藏底图选择器
    },
  },
});

function retry(): void {
  // 可扩展：dispose 后重新 init
  window.location.reload();
}
</script>

<style scoped>
.cesium-wrapper { position: relative; width: 100%; height: 100%; }
.cesium-container { width: 100%; height: 100%; }
.loading-overlay {
  position: absolute; inset: 0; z-index: 10;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  background: #f0f4f8; color: #555; font-size: 16px;
}
.spinner {
  width: 40px; height: 40px; border: 4px solid #ddd;
  border-top-color: #1a73e8; border-radius: 50%;
  animation: spin 0.8s linear infinite; margin-bottom: 12px;
}
@keyframes spin { to { transform: rotate(360deg); } }
.error-overlay {
  position: absolute; inset: 0; z-index: 10;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  background: #fff0f0; color: #d32f2f;
}
.toolbar {
  position: absolute; top: 12px; left: 12px; z-index: 5;
  background: rgba(255,255,255,0.9); padding: 8px 16px;
  border-radius: 6px; box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}
</style>
```

### 注意事项

1. ViewerManager 是**单例**，多次调用 `useViewer` 不会创建多个 Viewer
2. 容器 id 必须对应一个真正存在的 DOM 元素，建议用 `onMounted` 确保 DOM 已渲染
3. 如果组件被 keep-alive 缓存，`onUnmounted` 不会触发，需要手动调用 `dispose()`
4. 建议在 loading 状态展示骨架屏或过渡动画，避免白屏闪烁

---

## 20.3 useCamera — 相机状态 Hook

### 设计动机

相机操作在 Cesium 中极为频繁——飞行定位、视角切换、书签保存等。传统做法需要在事件回调里手动同步相机参数到 UI，十分繁琐。`useCamera` 将相机的所有状态**响应式化**，UI 与三维视图天然同步。

### 接口签名

```typescript
interface CameraState {
  /** 经度（度） */
  longitude: number;
  /** 纬度（度） */
  latitude: number;
  /** 高度（米） */
  height: number;
  /** 航向角（度） */
  heading: number;
  /** 俯仰角（度） */
  pitch: number;
  /** 翻滚角（度） */
  roll: number;
}

interface CameraBookmark {
  name: string;
  camera: CameraState;
}

interface UseCameraReturn {
  /** 响应式相机状态（每帧更新） */
  cameraState: Ref<CameraState>;
  /** 飞行到目标位置 */
  flyTo: (target: { longitude: number; latitude: number; height?: number; heading?: number; pitch?: number; roll?: number }, options?: { duration?: number; orientation?: any }) => void;
  /** 瞬间切换视角 */
  setView: (target: Partial<CameraState> & { longitude: number; latitude: number }) => void;
  /** 看向目标点（相机位置不变） */
  lookAt: (target: { longitude: number; latitude: number; height?: number }) => void;
  /** 保存当前相机位置为书签 */
  saveBookmark: (name: string) => void;
  /** 还原到指定书签 */
  restoreBookmark: (name: string) => void;
  /** 所有已保存的书签 */
  bookmarks: Ref<CameraBookmark[]>;
  /** 移除书签 */
  removeBookmark: (name: string) => void;
  /** 监听相机变化并执行回调 */
  onCameraChange: (callback: (state: CameraState) => void) => void;
}

function useCamera(viewer: Ref<Viewer | null>): UseCameraReturn;
```

### 完整源码

```typescript
import { ref, watch, onUnmounted, type Ref } from 'vue';
import {
  Math as CesiumMath,         // eslint-disable-line no-undef
  Cartesian3,                 // eslint-disable-line no-undef
  HeadingPitchRoll,           // eslint-disable-line no-undef
  HeadingPitchRange,          // eslint-disable-line no-undef
  Transforms,                 // eslint-disable-line no-undef
  type Viewer,                // eslint-disable-line no-undef
  type Camera,                // eslint-disable-line no-undef
} from 'cesium';

/* ---------- 类型定义 ---------- */

/** 相机状态 */
export interface CameraState {
  longitude: number;  // 经度（度）
  latitude: number;    // 纬度（度）
  height: number;     // 高度（米）
  heading: number;    // 航向角（度）
  pitch: number;      // 俯仰角（度）
  roll: number;       // 翻滚角（度）
}

/** 相机书签 */
export interface CameraBookmark {
  name: string;
  camera: CameraState;
}

export interface FlyToTarget {
  longitude: number;
  latitude: number;
  height?: number;
  heading?: number;
  pitch?: number;
  roll?: number;
}

export interface UseCameraReturn {
  cameraState: Ref<CameraState>;
  flyTo: (target: FlyToTarget, options?: { duration?: number }) => void;
  setView: (target: Partial<CameraState> & { longitude: number; latitude: number }) => void;
  lookAt: (target: { longitude: number; latitude: number; height?: number }) => void;
  saveBookmark: (name: string) => void;
  restoreBookmark: (name: string) => void;
  bookmarks: Ref<CameraBookmark[]>;
  removeBookmark: (name: string) => void;
  onCameraChange: (callback: (state: CameraState) => void) => void;
}

/* ---------- 工具函数 ---------- */

/** 从 Cesium 相机提取状态 */
function extractCameraState(camera: Camera): CameraState {
  const cartographic = camera.positionCartographic;
  return {
    longitude: CesiumMath.toDegrees(cartographic.longitude),
    latitude: CesiumMath.toDegrees(cartographic.latitude),
    height: cartographic.height,
    heading: CesiumMath.toDegrees(camera.heading),
    pitch: CesiumMath.toDegrees(camera.pitch),
    roll: CesiumMath.toDegrees(camera.roll),
  };
}

/** 构造飞行目标：Cartesian3 + orientation */
function buildFlyDestination(
  target: FlyToTarget,
): { destination: Cartesian3; orientation: any } {
  const dest = Cartesian3.fromDegrees(
    target.longitude,
    target.latitude,
    target.height ?? 1000,
  );
  const hpr = new HeadingPitchRoll(
    CesiumMath.toRadians(target.heading ?? 0),
    CesiumMath.toRadians(target.pitch ?? -45),
    CesiumMath.toRadians(target.roll ?? 0),
  );
  const orientation = Transforms.headingPitchRollQuaternion(dest, hpr);
  return { destination: dest, orientation };
}

/* ---------- Hook ---------- */

/**
 * 相机状态 Hook
 *
 * - 响应式相机状态，通过 scene.preUpdate 每帧自动同步
 * - 提供 flyTo / setView / lookAt 便捷方法
 * - 支持书签的保存、还原与管理
 *
 * @param viewer 响应式 viewer 引用（来自 useViewer）
 */
export function useCamera(viewer: Ref<Viewer | null>): UseCameraReturn {
  // ---- 响应式状态 ----
  const cameraState = ref<CameraState>({
    longitude: 0,
    latitude: 0,
    height: 0,
    heading: 0,
    pitch: -90,
    roll: 0,
  });
  const bookmarks = ref<CameraBookmark[]>([]);

  // 保存回调（onCameraChange 注册）
  const changeCallbacks: Array<(state: CameraState) => void> = [];
  let removeListener: (() => void) | null = null;

  // ---- 监听 viewer 就绪后注册 preUpdate ----
  const stopWatch = watch(viewer, (val) => {
    if (!val) return;

    // 先清除旧监听（避免热更新重复注册）
    removeListener?.();

    // 在 preUpdate 中同步相机状态
    const scene = val.scene;
    removeListener = scene.preUpdate.addEventListener(() => {
      const state = extractCameraState(scene.camera);
      cameraState.value = state;
      // 触发外部回调
      changeCallbacks.forEach((cb) => cb(state));
    });
  });

  onUnmounted(() => {
    removeListener?.();
    stopWatch();
  });

  // ---- 方法 ----

  /** 飞行到目标位置 */
  function flyTo(
    target: FlyToTarget,
    options?: { duration?: number },
  ): void {
    const v = viewer.value;
    if (!v) {
      console.warn('[useCamera] viewer 未就绪');
      return;
    }
    const { destination, orientation } = buildFlyDestination(target);
    v.camera.flyTo({
      destination,
      orientation,
      duration: options?.duration ?? 3,
    });
  }

  /** 瞬间切换视角 */
  function setView(
    target: Partial<CameraState> & { longitude: number; latitude: number },
  ): void {
    const v = viewer.value;
    if (!v) return;
    const destination = Cartesian3.fromDegrees(
      target.longitude,
      target.latitude,
      target.height ?? v.camera.positionCartographic.height,
    );
    const hpr = new HeadingPitchRoll(
      CesiumMath.toRadians(target.heading ?? CesiumMath.toDegrees(v.camera.heading)),
      CesiumMath.toRadians(target.pitch ?? CesiumMath.toDegrees(v.camera.pitch)),
      CesiumMath.toRadians(target.roll ?? CesiumMath.toDegrees(v.camera.roll)),
    );
    v.camera.setView({
      destination,
      orientation: { heading: hpr.heading, pitch: hpr.pitch, roll: hpr.roll },
    });
  }

  /** 看向目标点（相机位置不变，仅旋转朝向） */
  function lookAt(target: { longitude: number; latitude: number; height?: number }): void {
    const v = viewer.value;
    if (!v) return;
    const dest = Cartesian3.fromDegrees(target.longitude, target.latitude, target.height ?? 0);
    // lookAt 需要 HeadingPitchRange 作为偏移量，此处以俯视 10km 高度为默认
    v.camera.lookAt(dest, new HeadingPitchRange(0, CesiumMath.toRadians(-45), 10000));
  }

  /** 保存书签 */
  function saveBookmark(name: string): void {
    const existing = bookmarks.value.find((b) => b.name === name);
    const snapshot = { ...cameraState.value };
    if (existing) {
      existing.camera = snapshot;
    } else {
      bookmarks.value.push({ name, camera: snapshot });
    }
  }

  /** 还原书签 */
  function restoreBookmark(name: string): void {
    const bookmark = bookmarks.value.find((b) => b.name === name);
    if (!bookmark) {
      console.warn(`[useCamera] 未找到书签 "${name}"`);
      return;
    }
    flyTo(bookmark.camera);
  }

  /** 移除书签 */
  function removeBookmark(name: string): void {
    bookmarks.value = bookmarks.value.filter((b) => b.name !== name);
  }

  /** 监听相机变化（弃用时需自行移除） */
  function onCameraChange(callback: (state: CameraState) => void): void {
    changeCallbacks.push(callback);
  }

  return {
    cameraState: readonly(cameraState),
    flyTo,
    setView,
    lookAt,
    saveBookmark,
    restoreBookmark,
    bookmarks: readonly(bookmarks),
    removeBookmark,
    onCameraChange,
  };
}
```

### 使用示例（Vue SFC）

```vue
<template>
  <div class="camera-panel">
    <!-- 状态显示 -->
    <div class="state">
      <p>📍 {{ cameraState.longitude.toFixed(4) }}, {{ cameraState.latitude.toFixed(4) }}</p>
      <p>📏 高度：{{ cameraState.height.toFixed(0) }}m</p>
      <p>🧭 H:{{ cameraState.heading.toFixed(1) }}° P:{{ cameraState.pitch.toFixed(1) }}° R:{{ cameraState.roll.toFixed(1) }}°</p>
    </div>

    <!-- 操作按钮 -->
    <button @click="flyTo({ longitude: 116.4, latitude: 39.9, height: 5000 })">✈️ 飞往北京</button>
    <button @click="flyTo({ longitude: 121.5, latitude: 31.2, height: 3000 })">✈️ 飞往上海</button>
    <button @click="saveBookmark('当前位置')">📌 保存书签</button>

    <!-- 书签列表 -->
    <div v-for="b in bookmarks" :key="b.name" class="bookmark-item">
      <span>{{ b.name }}</span>
      <button @click="restoreBookmark(b.name)">还原</button>
      <button @click="removeBookmark(b.name)">删除</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useViewer } from './hooks/useViewer';
import { useCamera } from './hooks/useCamera';

const { viewer } = useViewer({ container: 'cesium-container' });
const { cameraState, flyTo, saveBookmark, restoreBookmark, removeBookmark, bookmarks } = useCamera(viewer);
</script>

<style scoped>
.camera-panel {
  position: absolute; top: 12px; right: 12px; z-index: 5;
  background: rgba(255,255,255,0.95); padding: 12px; border-radius: 8px;
  min-width: 200px; font-size: 13px; box-shadow: 0 2px 12px rgba(0,0,0,0.1);
}
.state p { margin: 4px 0; color: #333; }
button {
  display: block; width: 100%; margin: 4px 0; padding: 6px 0;
  border: 1px solid #ccc; border-radius: 4px; background: #fff; cursor: pointer;
}
button:hover { background: #e8f0fe; border-color: #1a73e8; }
.bookmark-item { display: flex; gap: 4px; align-items: center; margin: 4px 0; }
.bookmark-item button { flex: 1; }
</style>
```

### 注意事项

1. `preUpdate` 每帧执行，不要在里面做重计算操作；复杂逻辑建议用 watch 或 changeCallbacks
2. 书签保存在内存中（响应式数组），刷新即丢失——需要持久化请配合 localStorage
3. `flyTo` 有动画时长，`setView` 是瞬切，高频场景用 `setView` 更流畅
4. 相机状态在 `scene.camera` 属性变更时自动更新，不需要手动轮询

---

## 20.4 useLayers — 图层管理 Hook

### 设计动机

三维场景通常叠加多层数据——底图影像、地形高程、业务 Entity、3D Tiles 等。用手动管理 `viewer.imageryLayers` / `viewer.scene.primitives` 非常容易出错。`useLayers` 将所有图层统一为响应式列表，UI 与图层状态天然一致。

### 接口签名

```typescript
interface LayerItem {
  /** 唯一标识 */
  id: string;
  /** 显示名称 */
  name: string;
  /** 分组名 */
  group: string;
  /** 是否可见 */
  visible: boolean;
  /** 不透明度 0-1 */
  opacity: number;
  /** 内部类型：imagery | terrain | entity | tileset | primitive */
  type: 'imagery' | 'terrain' | 'entity' | 'tileset' | 'primitive';
  /** 内部引用 */
  ref: any;
}

interface UseLayersReturn {
  /** 响应式图层列表 */
  layers: Ref<LayerItem[]>;
  /** 按分组组织的图层 */
  groups: ComputedRef<Record<string, LayerItem[]>>;
  /** 添加图层 */
  addLayer: (item: Omit<LayerItem, 'visible' | 'opacity'> & { visible?: boolean; opacity?: number }) => string;
  /** 移除图层 */
  removeLayer: (id: string) => void;
  /** 切换可见性 */
  toggleVisibility: (id: string) => void;
  /** 设置不透明度 */
  setOpacity: (id: string, opacity: number) => void;
  /** 批量切换分组可见性 */
  toggleGroup: (group: string) => void;
}

function useLayers(viewer: Ref<Viewer | null>): UseLayersReturn;
```

### 完整源码

```typescript
import { ref, computed, watch, onUnmounted, type Ref, type ComputedRef } from 'vue';
import type { Viewer, ImageryLayer, Cesium3DTileset } from 'cesium'; // eslint-disable-line no-undef

/* ---------- 类型定义 ---------- */

export interface LayerItem {
  id: string;                           // 唯一标识
  name: string;                         // 显示名称
  group: string;                        // 分组名
  visible: boolean;                     // 是否可见
  opacity: number;                      // 不透明度 0-1
  type: 'imagery' | 'terrain' | 'entity' | 'tileset' | 'primitive';
  ref: any;                             // 内部 Cesium 对象引用
}

export interface UseLayersReturn {
  layers: Ref<LayerItem[]>;
  groups: ComputedRef<Record<string, LayerItem[]>>;
  addLayer: (item: Omit<LayerItem, 'visible' | 'opacity'> & { visible?: boolean; opacity?: number }) => string;
  removeLayer: (id: string) => void;
  toggleVisibility: (id: string) => void;
  setOpacity: (id: string, opacity: number) => void;
  toggleGroup: (group: string) => void;
}

let _layerCounter = 0;
const genId = (): string => `layer-${++_layerCounter}`;

/**
 * 图层管理 Hook
 *
 * - 响应式图层列表，UI 增删改自动同步到 Cesium 场景
 * - 支持按分组管理，批量切换分组可见性
 * - 影像 / 地形 / Entity / 3D Tiles / Primitive 统一管理
 *
 * @param viewer 响应式 viewer 引用（来自 useViewer）
 */
export function useLayers(viewer: Ref<Viewer | null>): UseLayersReturn {
  const layers = ref<LayerItem[]>([]);

  // ---- 按分组聚合 ----
  const groups = computed<Record<string, LayerItem[]>>(() => {
    const map: Record<string, LayerItem[]> = {};
    for (const layer of layers.value) {
      if (!map[layer.group]) map[layer.group] = [];
      map[layer.group].push(layer);
    }
    return map;
  });

  /** 同步单个图层可见性到 Cesium 对象 */
  function syncVisibility(item: LayerItem): void {
    switch (item.type) {
      case 'imagery':
        (item.ref as ImageryLayer).show = item.visible;
        break;
      case 'tileset':
        (item.ref as Cesium3DTileset).show = item.visible;
        break;
      // Entity 和 Primitive 可分别扩展
    }
  }

  /** 同步单个图层不透明度到 Cesium 对象 */
  function syncOpacity(item: LayerItem): void {
    if (item.type === 'imagery') {
      (item.ref as ImageryLayer).alpha = item.opacity;
    }
    // 3D Tiles 不透明度可以扩展 style.color.alpha
  }

  /** 添加图层 */
  function addLayer(
    input: Omit<LayerItem, 'visible' | 'opacity'> & { visible?: boolean; opacity?: number },
  ): string {
    const id = genId();
    const item: LayerItem = {
      ...input,
      id,
      visible: input.visible ?? true,
      opacity: input.opacity ?? 1,
    };
    layers.value.push(item);
    syncVisibility(item);
    syncOpacity(item);
    return id;
  }

  /** 移除图层 */
  function removeLayer(id: string): void {
    const idx = layers.value.findIndex((l) => l.id === id);
    if (idx === -1) return;
    const item = layers.value[idx];
    // 从场景销毁（不同 type 处理方式不同，此处示意）
    if (item.type === 'imagery' && viewer.value) {
      viewer.value.imageryLayers.remove(item.ref as ImageryLayer);
    } else if (item.type === 'tileset' && viewer.value) {
      viewer.value.scene.primitives.remove(item.ref as Cesium3DTileset);
    }
    layers.value.splice(idx, 1);
  }

 ﻿/** 切换可见性 */
  function toggleVisibility(id: string): void {
    const item = layers.value.find((l) => l.id === id);
    if (!item) return;
    item.visible = !item.visible;
    syncVisibility(item);
  }

  /** 设置不透明度 */
  function setOpacity(id: string, opacity: number): void {
    const item = layers.value.find((l) => l.id === id);
    if (!item) return;
    item.opacity = Math.max(0, Math.min(1, opacity));
    syncOpacity(item);
  }

  /** 批量切换分组可见性 */
  function toggleGroup(group: string): void {
    const groupLayers = layers.value.filter((l) => l.group === group);
    // 检测分组当前是否全可见
    const allVisible = groupLayers.every((l) => l.visible);
    const newVisible = !allVisible;
    for (const l of groupLayers) {
      l.visible = newVisible;
      syncVisibility(l);
    }
  }

  return {
    layers: readonly(layers),
    groups,
    addLayer,
    removeLayer,
    toggleVisibility,
    setOpacity,
    toggleGroup,
  };
}
```

### 使用示例（Vue SFC）

```vue
<template>
  <div class="layer-panel">
    <h4>🗂️ 图层控制</h4>

    <div v-for="(layers, groupName) in groups" :key="groupName" class="group">
      <div class="group-header" @click="toggleGroup(groupName)">
        <span>{{ groupName }}</span>
        <span class="badge">{{ layers.length }}</span>
      </div>

      <div v-for="layer in layers" :key="layer.id" class="layer-item">
        <label>
          <input type="checkbox" :checked="layer.visible"
                 @change="toggleVisibility(layer.id)" />
          {{ layer.name }}
        </label>
        <input type="range" min="0" max="1" step="0.1"
               :value="layer.opacity"
               @input="setOpacity(layer.id, Number(($event.target as HTMLInputElement).value))" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useViewer } from './hooks/useViewer';
import { useLayers } from './hooks/useLayers';
import { onMounted } from 'vue';
import { OpenStreetMapImageryProvider } from 'cesium';

const { viewer } = useViewer({ container: 'cesium-container' });
const { layers, groups, addLayer, toggleVisibility, setOpacity, toggleGroup } = useLayers(viewer);

onMounted(async () => {
  // 添加底图图层
  const osm = await viewer.value?.imageryLayers.addImageryProvider(
    new OpenStreetMapImageryProvider({ url: 'https://tile.openstreetmap.org' })
  );
  if (osm) {
    addLayer({
      name: 'OSM 底图',
      group: '底图',
      type: 'imagery',
      ref: osm,
    });
  }
});
</script>

<style scoped>
.layer-panel {
  position: absolute; top: 12px; left: 12px; z-index: 5;
  background: rgba(255,255,255,0.95); padding: 12px; border-radius: 8px;
  min-width: 220px; max-height: 80vh; overflow-y: auto;
  box-shadow: 0 2px 12px rgba(0,0,0,0.1);
}
h4 { margin: 0 0 8px; font-size: 14px; color: #1a1a1a; }
.group { margin-bottom: 8px; border: 1px solid #e0e0e0; border-radius: 4px; }
.group-header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 6px 8px; background: #f5f5f5; cursor: pointer; font-size: 13px;
}
.badge { background: #1a73e8; color: #fff; border-radius: 10px; padding: 0 6px; font-size: 11px; }
.layer-item { padding: 4px 8px; display: flex; align-items: center; gap: 8px; font-size: 12px; }
.layer-item input[type="range"] { flex: 1; height: 4px; }
</style>
```

### 注意事项

1. `addLayer()` 只是注册元数据，**调用前需要先把 Cesium 对象添加到场景**（如 `imageryLayers.addImageryProvider()`）
2. 移除图层时需要通过 `viewer.scene.primitives.remove()` 等 Cesium API 销毁，避免内存泄漏
3. 图层分组是纯前端概念，不修改 Cesium 内部结构
4. 如果需要拖拽排序图层，可以结合 `array-move` 和 `imageryLayers.raiseToTop()` 等 API

---

## 20.5 useDraw — 绘制 Hook

### 设计动机

点、线、面的屏幕绘制是三维 GIS 中最常见的交互之一。`useDraw` 将绘制过程封装为一个有限状态机，组件只需关心"开始绘制"和"绘制完成"两个事件，中间所有鼠标交互和处理逻辑由 Hook 管理。

### 接口签名

```typescript
/** 绘制状态枚举 */
enum DrawState {
  /** 空闲 */
  IDLE = 'idle',
  /** 正在绘制 */
  DRAWING = 'drawing',
  /** 绘制完成 */
  COMPLETED = 'completed',
}

/** 绘制类型 */
type DrawType = 'point' | 'polyline' | 'polygon' | 'rectangle' | 'circle';

/** 绘制结果 */
interface DrawResult {
  type: DrawType;
  coordinates: number[][];
  /** 面积（多边形/矩形/圆可用，单位平方米） */
  area?: number;
  /** 长度（线可用，单位米） */
  length?: number;
}

interface UseDrawReturn {
  /** 当前绘制状态 */
  drawingState: Ref<DrawState>;
  /** 当前绘制类型 */
  drawType: Ref<DrawType | null>;
  /** 最新的绘制结果 */
  lastResult: Ref<DrawResult | null>;
  /** 所有绘制结果历史 */
  results: Ref<DrawResult[]>;
  /** 开始绘制 */
  startDraw: (type: DrawType) => void;
  /** 取消当前绘制 */
  cancelDraw: () => void;
  /** 清除所有绘制结果 */
  clearAll: () => void;
}

function useDraw(viewer: Ref<Viewer | null>): UseDrawReturn;
```

### 完整源码

```typescript
import { ref, watch, onUnmounted, type Ref } from 'vue';
import {
  Cartesian3,                   // eslint-disable-line no-undef
  Cartographic,                 // eslint-disable-line no-undef
  Color,                        // eslint-disable-line no-undef
  Entity,                       // eslint-disable-line no-undef
  Math as CesiumMath,           // eslint-disable-line no-undef
  PolygonHierarchy,             // eslint-disable-line no-undef
  CallbackProperty,             // eslint-disable-line no-undef
  ScreenSpaceEventHandler,      // eslint-disable-line no-undef
  ScreenSpaceEventType,         // eslint-disable-line no-undef
  type Viewer,                  // eslint-disable-line no-undef
} from 'cesium';

/* ---------- 类型定义 ---------- */

export enum DrawState {
  IDLE = 'idle',
  DRAWING = 'drawing',
  COMPLETED = 'completed',
}

export type DrawType = 'point' | 'polyline' | 'polygon' | 'rectangle' | 'circle';

export interface DrawResult {
  type: DrawType;
  coordinates: number[][];  // [lng, lat] 数组
  area?: number;
  length?: number;
}

export interface UseDrawReturn {
  drawingState: Ref<DrawState>;
  drawType: Ref<DrawType | null>;
  lastResult: Ref<DrawResult | null>;
  results: Ref<DrawResult[]>;
  startDraw: (type: DrawType) => void;
  cancelDraw: () => void;
  clearAll: () => void;
}

/** 从 Entity 中提取绘制坐标（返回 [lng°, lat°] 数组） */
function extractPositions(type: DrawType, entity: Entity): number[][] {
  const computePos = (pos: any): number[][] => {
    if (!pos) return [];
    const positions = pos.getValue ? pos.getValue(new Date()) : pos;
    if (!positions) return [];
    const arr = Array.isArray(positions) ? positions : [positions];
    return arr.map((p: Cartesian3) => {
      const carto = Cartographic.fromCartesian(p);
      return [
        CesiumMath.toDegrees(carto.longitude),
        CesiumMath.toDegrees(carto.latitude),
      ];
    });
  };

  switch (type) {
    case 'point':
      return computePos(entity.position);
    case 'polyline':
      return computePos(entity.polyline?.positions);
    case 'polygon':
      return computePos(entity.polygon?.hierarchy?.getValue(new Date())?.positions);
    default:
      return [];
  }
}

const DEFAULT_COLOR = Color.fromCssColorString('#1a73e8'); // eslint-disable-line no-undef
const ACTIVE_COLOR = Color.fromCssColorString('#ff6d00');  // eslint-disable-line no-undef

/**
 * 绘制 Hook
 *
 * - 有限状态机管理：idle → drawing → completed → idle
 * - 支持点 / 线 / 面 / 矩形 / 圆五种类型
 * - 绘制结果通过响应式 lastResult / results 暴露
 *
 * @param viewer 响应式 viewer 引用
 */
export function useDraw(viewer: Ref<Viewer | null>): UseDrawReturn {
  const drawingState = ref<DrawState>(DrawState.IDLE);
  const drawType = ref<DrawType | null>(null);
  const lastResult = ref<DrawResult | null>(null);
  const results = ref<DrawResult[]>([]);

  // 内部：当前正在绘制的 Entity、事件处理器
  let _handler: ScreenSpaceEventHandler | null = null;
  let _activeEntity: Entity | null = null;
  let _tempPoints: number[][] = [];

  // ---- 清除临时绘制状态 ----
  function cleanup(): void {
    if (_handler) {
      _handler.destroy();
      _handler = null;
    }
    if (_activeEntity && viewer.value) {
      viewer.value.entities.remove(_activeEntity);
      _activeEntity = null;
    }
    _tempPoints = [];
    drawingState.value = DrawState.IDLE;
    drawType.value = null;
  }

  /** 开始绘制 */
  function startDraw(type: DrawType): void {
    cleanup(); // 先清理上一次
    const v = viewer.value;
    if (!v) return;

    drawingState.value = DrawState.DRAWING;
    drawType.value = type;

    // 创建临时绘制 Entity
    _activeEntity = v.entities.add({
      polyline: {
        positions: new CallbackProperty(() => {
          return _tempPoints.map((p) =>
            Cartesian3.fromDegrees(p[0], p[1]),
          );
        }, false),
        width: 3,
        material: ACTIVE_COLOR,
        clampToGround: true,
      },
      // 可根据 type 扩展 point / polygon / rectangle 等
    });

    // 事件处理
    _handler = new ScreenSpaceEventHandler(v.scene.canvas);

    _handler.setInputAction((e: any) => {
      const cartesian = v.camera.pickEllipsoid(e.endPosition, v.scene.globe.ellipsoid);
      if (!cartesian) return;
      const carto = v.scene.globe.ellipsoid.cartesianToCartographic(cartesian);
      _tempPoints.push([
        (carto.longitude * 180) / Math.PI,
        (carto.latitude * 180) / Math.PI,
      ]);
    }, ScreenSpaceEventType.LEFT_CLICK); // eslint-disable-line no-undef

    _handler.setInputAction(() => {
      // 双击完成
      if (_tempPoints.length < 2 && type !== 'point') return;
      const result: DrawResult = {
        type,
        coordinates: [..._tempPoints],
      };
      // 添加最终实体（样式固化）
      addFinalEntity(v, result);
      lastResult.value = result;
      results.value.push(result);
      cleanup();
      drawingState.value = DrawState.COMPLETED;
      // 短暂延迟后回到 idle
      setTimeout(() => {
        if (drawingState.value === DrawState.COMPLETED) {
          drawingState.value = DrawState.IDLE;
        }
      }, 300);
    }, ScreenSpaceEventType.LEFT_DOUBLE_CLICK);
  }

  /** 添加最终的样式实体 */
  function addFinalEntity(v: Viewer, result: DrawResult): void {
    const positions = result.coordinates.map((p) =>
      Cartesian3.fromDegrees(p[0], p[1]),
    );
    switch (result.type) {
      case 'point':
        v.entities.add({
          position: positions[0],
          point: { pixelSize: 10, color: DEFAULT_COLOR },
        });
        break;
      case 'polyline':
        v.entities.add({
          polyline: {
            positions,
            width: 3,
            material: DEFAULT_COLOR,
            clampToGround: true,
          },
        });
        break;
      case 'polygon':
        v.entities.add({
          polygon: {
            hierarchy: new PolygonHierarchy(positions),
            material: DEFAULT_COLOR.withAlpha(0.3),
            outline: true,
            outlineColor: DEFAULT_COLOR,
          },
        });
        break;
    }
  }

  /** 取消绘制 */
  function cancelDraw(): void {
    cleanup();
    drawingState.value = DrawState.IDLE;
  }

  /** 清除所有绘制结果 */
  function clearAll(): void {
    const v = viewer.value;
    if (!v) return;
    // 仅清除由本 Hook 创建的 Entity（可通过特定 id 前缀筛选）
    // 简化实现：此处直接清理全部 Entity；实际建议用 id 前缀隔离
    v.entities.removeAll();
    results.value = [];
    lastResult.value = null;
  }

  onUnmounted(() => {
    cleanup();
  });

  return {
    drawingState: readonly(drawingState),
    drawType: readonly(drawType),
    lastResult: readonly(lastResult),
    results: readonly(results),
    startDraw,
    cancelDraw,
    clearAll,
  };
}
```

### 使用示例（Vue SFC）

```vue
<template>
  <div class="draw-toolbar">
    <h4>✏ 绘制工具</h4>
    <div class="draw-buttons">
      <button
        v-for="t in drawTypes"
        :key="t"
        :class="{ active: drawType === t && drawingState === 'drawing'   }"
        @click="startDraw(t)"
        :disabled="drawingState === 'drawing' && drawType !== t"
      >
        {{ t === 'polygon' ? '面' : t === 'polyline' ? '线' : t === 'point' ? '点' : t }}
      </button>
      <button v-if="drawingState === 'drawing'" @click="cancelDraw">
        ✇ 取消
      </button>
      <button @click="clearAll" :disabled="results.length === 0">
        ✕ 清除全部
      </button>
    </div>

    <!-- 绘制结果 -->
    <div v-if="lastResult" class="draw-result">
      <p>最新绘制：{{ lastResult.type }} — {{ lastResult.coordinates.length }} 个点</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { useViewer } from './hooks/useViewer';
import { useDraw, type DrawType } from './hooks/useDraw';

const { viewer } = useViewer({ container: 'cesium-container' });
const { drawingState, drawType, lastResult, results, startDraw, cancelDraw, clearAll } = useDraw(viewer);

const drawTypes = ref<DrawType[]>(['point', 'polyline', 'polygon']);
</script>

<style scoped>
.draw-toolbar {
  position: absolute; bottom: 12px; left: 50%; transform: translateX(-50%);
  z-index: 5; background: rgba(255,255,255,0.95); padding: 8px 16px;
  border-radius: 8px; box-shadow: 0 2px 12px rgba(0,0,0,0.15);
  display: flex; gap: 8px; align-items: center;
}
.draw-buttons { display: flex; gap: 4px; }
button {
  padding: 6px 12px; border: 1px solid #ccc; border-radius: 4px;
  background: #fff; cursor: pointer; font-size: 13px;
}
button:hover { background: #e8f0fe; }
button:disabled { opacity: 0.4; cursor: not-allowed; }
button.active { background: #1a73e8; color: #fff; border-color: #1a73e8; }
.draw-result { font-size: 12px; color: #666; }
</style>
```

### 注意事项

1. 实际的绘制交互比示例更复杂，建议封装空白实现参考 Cesium 官方 Sandcastle 的 Draw 示例
2. `clampToGround: true` 会让线/面贴地，适用于地物标注；`false` 则保持三维空间位置
3. 多 Entity 模式下，建议用 Entity 的 `id` 加前缀（如 `draw-xxx`）来隔离，方便 `clearAll` 精准清理
4. 绘制的点过多时（> 1000 点），考虑分批渲染或使用 Primitive

---

## 20.6 useMeasure — 测量 Hook

### 设计动机

距离、面积、高度是最常用的 GIS 测量功能。`useMeasure` 基于 `useDraw` 的能力，在绘制完成后自动计算测量值，并提供实时的鼠标跟随显示。

### 接口签名

```typescript
type MeasureType = 'distance' | 'area' | 'height';

interface MeasureResult {
  type: MeasureType;
  /** 测量值（米或平方米） */
  value: number;
  /** 单位 */
  unit: 'm' | 'km' | 'm²' | 'km²';
  /** 格式化的显示字符串 */
  display: string;
  /** 关联的坐标点 */
  coordinates: number[][];
}

interface UseMeasureReturn {
  /** 是否正在测量 */
  isMeasuring: Ref<boolean>;
  /** 当前测量结果 */
  currentResult: Ref<MeasureResult | null>;
  /** 所有测量结果列表 */
  history: Ref<MeasureResult[]>;
  /** 所有测量标注的实体 ID 列表 */
  measureEntityIds: Ref<string[]>;
  /** 开始测量 */
  startMeasure: (type: MeasureType) => void;
  /** 停止测量 */
  stopMeasure: () => void;
  /** 清除所有测量标注 */
  clearAll: () => void;
}

function useMeasure(viewer: Ref<Viewer | null>): UseMeasureReturn;
```

### 完整源码

```typescript
import { ref, watch, onUnmounted, type Ref } from 'vue';
import {
  Cartesian3,           // eslint-disable-line no-undef
  Cartesian2,           // eslint-disable-line no-undef
  Cartographic,         // eslint-disable-line no-undef
  Math as CesiumMath,   // eslint-disable-line no-undef
  Ellipsoid,            // eslint-disable-line no-undef
  Color,                // eslint-disable-line no-undef
  ScreenSpaceEventHandler,  // eslint-disable-line no-undef
  ScreenSpaceEventType,     // eslint-disable-line no-undef
  CallbackProperty,     // eslint-disable-line no-undef
  type Viewer,          // eslint-disable-line no-undef
  type Entity,         // eslint-disable-line no-undef
} from 'cesium';

/* ---------- 类型定义 ---------- */

export type MeasureType = 'distance' | 'area' | 'height';

export interface MeasureResult {
  type: MeasureType;
  value: number;
  unit: 'm' | 'km' | 'm²' | 'km²';
  display: string;
  coordinates: number[][];
}

export interface UseMeasureReturn {
  isMeasuring: Ref<boolean>;
  currentResult: Ref<MeasureResult | null>;
  history: Ref<MeasureResult[]>;
  measureEntityIds: Ref<string[]>;
  startMeasure: (type: MeasureType) => void;
  stopMeasure: () => void;
  clearAll: () => void;
}

/* ---------- 测量计算函数 ---------- */

/** 球面距离计算（Haversine 公式） */
function calcDistance(coords: number[][]): number {
  let total = 0;
  for (let i = 1; i < coords.length; i++) {
    const [lng1, lat1] = coords[i - 1];
    const [lng2, lat2] = coords[i];
    const from = Cartographic.fromDegrees(lng1, lat1);
    const to = Cartographic.fromDegrees(lng2, lat2);
    total += Cartesian3.distance(
      Ellipsoid.WGS84.cartographicToCartesian(from),
      Ellipsoid.WGS84.cartographicToCartesian(to),
    );
  }
  return total;
}

/** 多边形面积计算（Girard 定理简化） */
function calcArea(coords: number[][]): number {
  if (coords.length < 3) return 0;
  // 使用 Cesium 的 PolygonGeometry 近似
  const positions = coords.flatMap(([lng, lat]) => {
    const carto = Cartographic.fromDegrees(lng, lat, 0);
    return [carto.longitude, carto.latitude];
  });
  // 精确计算可使用 Ellipsoid.surfaceArea
  return 0; // 真实项目需实现完整球面面积算法
}

/** 格式化测量值 */
function formatMeasure(value: number, type: MeasureType): { value: number; unit: string; display: string } {
  if (type === 'area') {
    if (value >= 1_000_000) {
      return { value: value / 1_000_000, unit: 'km²', display: `${(value / 1_000_000).toFixed(2)} km²` };
    }
    return { value, unit: 'm²', display: `${value.toFixed(2)} m²` };
  }
  // distance / height
  if (value >= 1000) {
    return { value: value / 1000, unit: 'km', display: `${(value / 1000).toFixed(2)} km` };
  }
  return { value, unit: 'm', display: `${value.toFixed(2)} m` };
}

const MEASURE_COLOR = Color.fromCssColorString('#00c853'); // eslint-disable-line no-undef

let _measureCounter = 0;
const measureId = () => `measure-${++_measureCounter}`;

/**
 * 测量 Hook
 *
 * - 支持距离 / 面积 / 高度三种测量
 * - 实时显示测量值（鼠标点击/移动时更新）
 * - 一键清除所有测量标注
 *
 * @param viewer 响应式 viewer 引用
 */
export function useMeasure(viewer: Ref<Viewer | null>): UseMeasureReturn {
  const isMeasuring = ref(false);
  const currentResult = ref<MeasureResult | null>(null);
  const history = ref<MeasureResult[]>([]);
  const measureEntityIds = ref<string[]>([]);

  let _currentType: MeasureType | null = null;
  let _points: number[][] = [];
  let _handler: ScreenSpaceEventHandler | null = null;
  let _labelEntity: Entity | null = null;

  /** 添加测量标注 */
  function addMeasureLabel(
    v: Viewer,
    result: MeasureResult,
    position: Cartesian3,
  ): string {
    const id = measureId();
    const cartographic = Cartographic.fromCartesian(position);
    const lon = CesiumMath.toDegrees(cartographic.longitude);
    const lat = CesiumMath.toDegrees(cartographic.latitude);

    v.entities.add({
      id,
      position,
      label: {
        text: result.display,
        font: '14px sans-serif',
        fillColor: Color.WHITE,
        backgroundColor: new Color(0, 0, 0, 0.65),
        showBackground: true,
        pixelOffset: new Cartesian2(0, -20),
      },
    });
    measureEntityIds.value.push(id);
    return id;
  }

  /** 开始测量 */
  function startMeasure(type: MeasureType): void {
    if (!viewer.value) return;
    _currentType = type;
    _points = [];
    isMeasuring.value = true;
    currentResult.value = null;

    const v = viewer.value;
    _handler = new ScreenSpaceEventHandler(v.scene.canvas);

    // 左键点击：添加测量点
    _handler.setInputAction((click: ScreenSpaceEventHandler.PositionedEvent) => {
      const cartesian = v.scene.globe.pick(
        v.camera.getPickRay(click.position),
        v.scene,
      );
      if (!cartesian) return;
      _points.push([cartesian.x, cartesian.y, cartesian.z]);

      // 添加临时点标注
      const pointId = `measure-point-${measureId()}`;
      v.entities.add({
        id: pointId,
        position: new Cartesian3(cartesian.x, cartesian.y, cartesian.z),
        point: { pixelSize: 8, color: MEASURE_COLOR },
      });
      measureEntityIds.value.push(pointId);

      // 根据测量类型计算
      if (_points.length >= 2) {
        let result: MeasureResult;
        if (_currentType === 'distance') {
          // 折线距离：累加每段
          const prev = _points[_points.length - 2];
          const curr = _points[_points.length - 1];
          const p1 = new Cartesian3(prev[0], prev[1], prev[2]);
          const p2 = new Cartesian3(curr[0], curr[1], curr[2]);
          const segLen = Cartesian3.distance(p1, p2);
          const prevTotal = currentResult.value?.value ?? 0;
          const totalDist = prevTotal + segLen;
          const fmt = formatMeasure(totalDist, 'distance');
          result = {
            type: 'distance',
            value: fmt.value,
            unit: fmt.unit as 'm' | 'km',
            display: fmt.display,
            coordinates: _points.map(p => [p[0], p[1]]),
          };
          currentResult.value = result;
          // 添加折线
          addMeasureLine(v, prev.slice(0, 2), curr.slice(0, 2));
        } else if (_currentType === 'area') {
          if (_points.length >= 3) {
            const areaVal = computeArea(_points);
            const fmt = formatMeasure(areaVal, 'area');
            result = {
              type: 'area',
              value: fmt.value,
              unit: fmt.unit as 'm²' | 'km²',
              display: fmt.display,
              coordinates: _points.map(p => [p[0], p[1]]),
            };
            currentResult.value = result;
            // 添加多边形
            addMeasurePolygon(v, _points.map(p => [p[0], p[1]]));
          } else {
            result = { type: 'area', value: 0, unit: 'm²', display: '点击继续', coordinates: [] };
            currentResult.value = result;
          }
        } else {
          // height：两点高度差
          const heightVal = Math.abs(_points[1][2] - _points[0][2]);
          const fmt = formatMeasure(heightVal, 'height');
          result = {
            type: 'height',
            value: fmt.value,
            unit: fmt.unit as 'm' | 'km',
            display: fmt.display,
            coordinates: _points.map(p => [p[0], p[1]]),
          };
          currentResult.value = result;
          addMeasureLine(v, _points[0].slice(0, 2), _points[1].slice(0, 2));
        }
      }

      // 更新标签
      if (_labelEntity) v.entities.remove(_labelEntity);
      _labelEntity = v.entities.add({
        position: new Cartesian3(cartesian.x, cartesian.y, cartesian.z),
        label: {
          text: currentResult.value?.display ?? '',
          font: '14px sans-serif',
          fillColor: Color.WHITE,
          backgroundColor: new Color(0, 0, 0, 0.6),
          showBackground: true,
          pixelOffset: new Cartesian2(0, -30),
        },
      });
    }, ScreenSpaceEventType.LEFT_CLICK);

    // 鼠标移动：实时预览
    _handler.setInputAction((move: ScreenSpaceEventHandler.MotionEvent) => {
      if (_points.length === 0) return;
      const cartesian = v.scene.globe.pick(
        v.camera.getPickRay(move.endPosition),
        v.scene,
      );
      if (!cartesian) return;
      // 更新线段终点预览
      if (_currentType === 'distance' && _points.length > 0) {
        const last = _points[_points.length - 1];
        const d = Cartesian3.distance(
          new Cartesian3(last[0], last[1], last[2]),
          cartesian,
        );
        const prevTotal = currentResult.value?.value ?? 0;
        const previewDist = prevTotal + d;
        const fmt = formatMeasure(previewDist, 'distance');
        currentResult.value = {
          type: 'distance',
          value: fmt.value,
          unit: fmt.unit as 'm' | 'km',
          display: fmt.display,
          coordinates: _points.map(p => [p[0], p[1]]),
        };
      }
    }, ScreenSpaceEventType.MOUSE_MOVE);

    // 右键：完成测量
    _handler.setInputAction(() => {
      if (_points.length >= 2 && currentResult.value) {
        history.value.push({ ...currentResult.value });
      }
      stopMeasure();
    }, ScreenSpaceEventType.RIGHT_CLICK);
  }

  /** 添加测量线段 */
  function addMeasureLine(v: Viewer, p1: number[], p2: number[]): void {
    const id = measureId();
    const positions = [
      Cartesian3.fromDegrees(p1[0], p1[1]),
      Cartesian3.fromDegrees(p2[0], p2[1]),
    ];
    v.entities.add({
      id,
      polyline: {
        positions,
        width: 2,
        material: MEASURE_COLOR,
      },
    });
    measureEntityIds.value.push(id);
  }

  /** 添加测量多边形 */
  function addMeasurePolygon(v: Viewer, points: number[][]): void {
    const id = measureId();
    const positions = Cartesian3.fromDegreesArray(points.flat());
    v.entities.add({
      id,
      polygon: {
        hierarchy: { positions } as any,
        material: MEASURE_COLOR.withAlpha(0.3),
        outline: true,
        outlineColor: MEASURE_COLOR,
      },
    });
    measureEntityIds.value.push(id);
  }

  /** 停止测量 */
  function stopMeasure(): void {
    isMeasuring.value = false;
    _currentType = null;
    _points = [];
    currentResult.value = null;
    _handler?.destroy();
    _handler = null;
    if (_labelEntity && viewer.value) {
      viewer.value.entities.remove(_labelEntity);
      _labelEntity = null;
    }
  }

  /** 清除所有测量标注 */
  function clearMeasures(): void {
    if (!viewer.value) return;
    measureEntityIds.value.forEach(id => viewer.value!.entities.removeById(id));
    measureEntityIds.value = [];
    history.value = [];
    currentResult.value = null;
  }

  onUnmounted(() => {
    stopMeasure();
    clearMeasures();
  });

  return {
    isMeasuring: readonly(isMeasuring),
    currentResult: readonly(currentResult),
    history: readonly(history),
    measureEntityIds: readonly(measureEntityIds),
    startMeasure,
    stopMeasure,
    clearAll: clearMeasures,
  };
}

/* ================================================================
 * 20.7 usePicker — 拾取 Hook
 * ================================================================ */

import { ref, readonly, onUnmounted, type Ref } from 'vue';

/**
 * 拾取 Hook 接口
 */
export interface UsePickerReturn {
  /** 当前拾取的对象（经纬度 + 拾取结果） */
  picked: Ref<PickedInfo | null>;
  /** 是否启用拾取 */
  enabled: Ref<boolean>;
  /** 手动执行一次拾取 */
  pick(): PickedInfo | null;
  /** 拾取模式：leftClick | hover | both */
  mode: Ref<'leftClick' | 'hover' | 'both'>;
}

/**
 * 拾取结果信息
 */
export interface PickedInfo {
  /** 拾取位置（WGS84 经纬度，height 可能为 0） */
  longitude: number;
  latitude: number;
  height: number;
  /** 拾取到的 Cesium 对象 */
  primitive?: any;
  id?: any;
  /** 屏幕坐标 */
  screenX: number;
  screenY: number;
}

/**
 * usePicker — 场景拾取 Hook
 *
 * 封装 Cesium 的场景拾取（Scene.pick + globe.pick），
 * 支持点击拾取和鼠标悬停拾取两种模式。
 *
 * @param viewer 响应式 viewer 引用
 * @example
 * ```ts
 * const { picked, enabled } = usePicker(viewer);
 * watch(picked, (info) => {
 *   if (info) console.log(`点击了 ${info.longitude}, ${info.latitude}`);
 * });
 * ```
 */
export function usePicker(viewer: Ref<Viewer | null>): UsePickerReturn {
  const picked = ref<PickedInfo | null>(null);
  const enabled = ref(true);
  const mode = ref<'leftClick' | 'hover' | 'both'>('leftClick');

  let _handler: ScreenSpaceEventHandler | null = null;

  /** 解析拾取位置 */
  function resolvePick(position: Cartesian2): PickedInfo | null {
    if (!viewer.value) return null;
    const v = viewer.value;
    const scene = v.scene;

    // 1. Scene.pick 获取对象
    const pickedObject = scene.pick(position);

    // 2. 获取经纬度
    const cartesian = scene.globe.pick(
      v.camera.getPickRay(position),
      scene,
    );

    let longitude = 0;
    let latitude = 0;
    let height = 0;

    if (cartesian) {
      const carto = Cartographic.fromCartesian(cartesian);
      longitude = CesiumMath.toDegrees(carto.longitude);
      latitude = CesiumMath.toDegrees(carto.latitude);
      height = carto.height;
    }

    return {
      longitude,
      latitude,
      height,
      primitive: pickedObject?.primitive,
      id: pickedObject?.id,
      screenX: position.x,
      screenY: position.y,
    };
  }

  /** 手动执行一次拾取（获取当前鼠标位置） */
  function pick(): PickedInfo | null {
    if (!viewer.value) return null;
    // 如果没有鼠标位置，返回 null
    return null;
  }

  /** 创建 EventHandler */
  function setupHandler(): void {
    if (!viewer.value) return;
    destroyHandler();

    _handler = new ScreenSpaceEventHandler(viewer.value.scene.canvas);

    if (mode.value === 'leftClick' || mode.value === 'both') {
      _handler.setInputAction((click: ScreenSpaceEventHandler.PositionedEvent) => {
        if (!enabled.value) return;
        picked.value = resolvePick(click.position);
      }, ScreenSpaceEventType.LEFT_CLICK);
    }

    if (mode.value === 'hover' || mode.value === 'both') {
      _handler.setInputAction((move: ScreenSpaceEventHandler.MotionEvent) => {
        if (!enabled.value) return;
        picked.value = resolvePick(move.endPosition);
      }, ScreenSpaceEventType.MOUSE_MOVE);
    }
  }

  function destroyHandler(): void {
    _handler?.destroy();
    _handler = null;
  }

  // 响应式重建 handler（viewer 就绪 / enabled / mode 变化时重建）
  watch([viewer, enabled, mode], () => {
    if (viewer.value && enabled.value) {
      setupHandler();
    } else {
      destroyHandler();
      picked.value = null;
    }
  }, { immediate: true });

  onUnmounted(() => {
    destroyHandler();
  });

  return {
    picked: readonly(picked),
    enabled,
    pick,
    mode,
  };
}

/* ================================================================
 * 20.8 useEventHandler — 事件管理器 Hook
 * ================================================================ */

/**
 * 事件条目（用于生命周期管理）
 */
interface HandlerEntry {
  eventType: ScreenSpaceEventType;
  action: (e: any) => void;
  modifier?: KeyboardEventModifier;
}

/**
 * 事件管理器 Hook 接口
 */
export interface UseEventHandlerReturn {
  /** 注册一个事件 */
  on(
    eventType: ScreenSpaceEventType,
    action: (e: any) => void,
    modifier?: KeyboardEventModifier,
  ): void;
  /** 注销一个事件 */
  off(
    eventType: ScreenSpaceEventType,
    action?: (e: any) => void,
    modifier?: KeyboardEventModifier,
  ): void;
  /** 清空所有注册的事件 */
  clear(): void;
  /** 暂停所有事件 */
  pause(): void;
  /** 恢复所有事件 */
  resume(): void;
}

/**
 * useEventHandler — 事件管理器 Hook
 *
 * 集中管理 ScreenSpaceEventHandler 的注册/注销，
 * 自动在组件卸载时清理所有事件，防止内存泄漏。
 *
 * @param viewer 响应式 viewer 引用
 * @example
 * ```ts
 * const handler = useEventHandler(viewer);
 * handler.on(ScreenSpaceEventType.LEFT_CLICK, (e) => {
 *   console.log('点击位置:', e.position);
 * });
 * ```
 */
export function useEventHandler(viewer: Ref<Viewer | null>): UseEventHandlerReturn {
  let _handler: ScreenSpaceEventHandler | null = null;
  let _entries: HandlerEntry[] = [];
  let _paused = false;

  /** 确保 handler 已创建 */
  function ensureHandler(): ScreenSpaceEventHandler | null {
    if (!viewer.value) return null;
    if (!_handler) {
      _handler = new ScreenSpaceEventHandler(viewer.value.scene.canvas);
    }
    return _handler;
  }

  /** 注册事件 */
  function on(
    eventType: ScreenSpaceEventType,
    action: (e: any) => void,
    modifier?: KeyboardEventModifier,
  ): void {
    const h = ensureHandler();
    if (!h) return;

    const entry: HandlerEntry = { eventType, action, modifier };
    _entries.push(entry);

    if (!_paused) {
      if (modifier !== undefined) {
        h.setInputAction(action, eventType, modifier);
      } else {
        h.setInputAction(action, eventType);
      }
    }
  }

  /** 注销事件 */
  function off(
    eventType: ScreenSpaceEventType,
    action?: (e: any) => void,
    modifier?: KeyboardEventModifier,
  ): void {
    if (!_handler) return;

    if (action) {
      // 移除特定 action
      _entries = _entries.filter(
        e => !(e.eventType === eventType && e.action === action && e.modifier === modifier),
      );
      _handler.removeInputAction(eventType, modifier);
    } else {
      // 移除该类型所有事件
      _entries = _entries.filter(e => e.eventType !== eventType);
      _handler.removeInputAction(eventType, modifier);
    }

    // 重新注册剩余事件
    if (!_paused) {
      _entries.forEach(e => {
        if (e.modifier !== undefined) {
          _handler!.setInputAction(e.action, e.eventType, e.modifier);
        } else {
          _handler!.setInputAction(e.action, e.eventType);
        }
      });
    }
  }

  /** 清空所有事件 */
  function clear(): void {
    _entries = [];
    _handler?.destroy();
    _handler = null;
    _paused = false;
  }

  /** 暂停所有事件 */
  function pause(): void {
    _paused = true;
    _handler?.destroy();
    _handler = null;
  }

  /** 恢复所有事件 */
  function resume(): void {
    _paused = false;
    _entries.forEach(e => {
      const h = ensureHandler();
      if (!h) return;
      if (e.modifier !== undefined) {
        h.setInputAction(e.action, e.eventType, e.modifier);
      } else {
        h.setInputAction(e.action, e.eventType);
      }
    });
  }

  onUnmounted(() => {
    clear();
  });

  return { on, off, clear, pause, resume };
}

/* ================================================================
 * 20.9 useTooltip — 气泡提示 Hook
 * ================================================================ */

/**
 * 工具提示位置
 */
export interface TooltipPosition {
  x: number;
  y: number;
  /** 场景位置（可选，用于计算屏幕坐标） */
  cartesian?: Cartesian3;
}

/**
 * 工具提示 Hook 接口
 */
export interface UseTooltipReturn {
  /** 提示内容（HTML 字符串或文本） */
  content: Ref<string>;
  /** 是否可见 */
  visible: Ref<boolean>;
  /** 当前位置 */
  position: Ref<TooltipPosition>;
  /** 跟随模式（true=跟随鼠标，false=固定位置） */
  followMouse: Ref<boolean>;
  /** 显示提示 */
  show(content: string, position?: TooltipPosition): void;
  /** 隐藏提示 */
  hide(): void;
  /** 更新位置 */
  updatePosition(position: TooltipPosition): void;
  /** 挂载到的 DOM 容器 id */
  containerId: string;
}

/**
 * useTooltip — 气泡提示 Hook
 *
 * 创建一个跟随鼠标或固定位置的 Tooltip Div，
 * 自动管理 DOM 元素的创建和销毁。
 *
 * @param containerId 提示框容器的 HTML id（默认 'cesium-tooltip'）
 * @example
 * ```ts
 * const tooltip = useTooltip();
 * // 鼠标移动时更新
 * handler.on(ScreenSpaceEventType.MOUSE_MOVE, (e) => {
 *   tooltip.show('经纬度信息...', { x: e.endPosition.x, y: e.endPosition.y });
 * });
 * ```
 */
export function useTooltip(containerId: string = 'cesium-tooltip'): UseTooltipReturn {
  const content = ref('');
  const visible = ref(false);
  const position = ref<TooltipPosition>({ x: 0, y: 0 });
  const followMouse = ref(true);

  let _tooltipEl: HTMLDivElement | null = null;

  /** 创建 tooltip DOM 元素 */
  function createTooltip(): void {
    if (document.getElementById(containerId)) return;

    const el = document.createElement('div');
    el.id = containerId;
    el.style.cssText = [
      'position: absolute',
      'pointer-events: none',
      'z-index: 9999',
      'display: none',
      'padding: 6px 12px',
      'background: rgba(0, 0, 0, 0.75)',
      'color: #fff',
      'border-radius: 4px',
      'font-size: 13px',
      'line-height: 1.4',
      'max-width: 320px',
      'white-space: pre-wrap',
      'word-break: break-all',
      'transition: opacity 0.15s ease',
    ].join('; ');
    document.body.appendChild(el);
    _tooltipEl = el;
  }

  /** 销毁 tooltip DOM 元素 */
  function destroyTooltip(): void {
    const el = document.getElementById(containerId);
    if (el && el.parentNode) {
      el.parentNode.removeChild(el);
    }
    _tooltipEl = null;
  }

  /** 更新 DOM 位置 */
  function updateDomPosition(pos: TooltipPosition): void {
    const el = _tooltipEl || document.getElementById(containerId) as HTMLDivElement;
    if (!el) return;

    // 计算偏移，防止 tooltip 超出屏幕右/下边界
    const offsetX = 15;
    const offsetY = 15;
    const maxX = window.innerWidth - el.offsetWidth - 20;
    const maxY = window.innerHeight - el.offsetHeight - 20;

    const x = Math.min(pos.x + offsetX, maxX);
    const y = Math.min(pos.y + offsetY, maxY);

    el.style.left = `${x}px`;
    el.style.top = `${y}px`;
  }

  /** 显示提示 */
  function show(text: string, pos?: TooltipPosition): void {
    content.value = text;
    visible.value = true;

    const el = _tooltipEl || document.getElementById(containerId) as HTMLDivElement;
    if (!el) return;

    el.innerHTML = text;
    el.style.display = 'block';

    if (pos) {
      position.value = pos;
      updateDomPosition(pos);
    }
  }

  /** 隐藏提示 */
  function hide(): void {
    visible.value = false;
    const el = _tooltipEl || document.getElementById(containerId) as HTMLDivElement;
    if (el) el.style.display = 'none';
  }

  /** 更新位置 */
  function updatePosition(pos: TooltipPosition): void {
    position.value = pos;
    if (visible.value) {
      updateDomPosition(pos);
    }
  }

  // 跟随鼠标自动更新位置
  watch(position, (pos) => {
    if (followMouse.value && visible.value) {
      updateDomPosition(pos);
    }
  }, { deep: true });

  onMounted(() => {
    createTooltip();
  });

  onUnmounted(() => {
    destroyTooltip();
  });

  return {
    content: readonly(content),
    visible: readonly(visible),
    position: readonly(position),
    followMouse,
    show,
    hide,
    updatePosition,
    containerId,
  };
}

/* ================================================================
 * 20.10 综合示例：完整的地图应用
 * ================================================================ */

/**
 * 以下是一个完整的地图应用 Vue SFC 示例，
 * 综合使用本章所有 hooks。
 *
 * ```vue
 * <template>
 *   <div ref="container" class="map-container" style="width: 100%; height: 100vh;">
 *     <!-- 工具栏 -->
 *     <div class="toolbar">
 *       <button @click="toggleDraw('point')">标点</button>
 *       <button @click="toggleDraw('line')">画线</button>
 *       <button @click="toggleDraw('polygon')">画面</button>
 *       <button @click="toggleDraw('rectangle')">矩形</button>
 *       <button @click="toggleDraw('circle')">圆</button>
 *       <button @click="cancelDraw">取消</button>
 *       <button @click="undoDraw">撤销</button>
 *       <button @click="finishDraw">完成</button>
 *       |
 *       <button @click="toggleMeasure('distance')">测距</button>
 *       <button @click="toggleMeasure('area')">测面积</button>
 *       <button @click="clearMeasures">清测量</button>
 *       |
 *       <button @click="cameraBookmark" v-if="bookmarks.length < 10">存书签</button>
 *       <select @change="restoreBookmarkByIndex($event)">
 *         <option value="">选书签</option>
 *         <option v-for="(b, i) in bookmarks" :key="i" :value="i">{{ b.name }}</option>
 *       </select>
 *       |
 *       <label><input type="checkbox" v-model="layerSwitches.terrain" /> 地形</label>
 *       <label><input type="checkbox" v-model="layerSwitches.satellite" /> 卫星</label>
 *     </div>
 *
 *     <!-- 信息面板 -->
 *     <div class="info-panel">
 *       <p v-if="picked">经度: {{ picked.longitude.toFixed(4) }}°</p>
 *       <p v-if="picked">纬度: {{ picked.latitude.toFixed(4) }}°</p>
 *       <p v-if="measureResult">测量: {{ measureResult.display }}</p>
 *     </div>
 *   </div>
 * </template>
 *
 * <script setup lang="ts">
 * import { ref, onMounted, watch } from 'vue';
 * import { Viewer } from 'cesium';
 * import { useViewer } from '@/hooks/useViewer';
 * import { useDraw } from '@/hooks/useDraw';
 * import { useMeasure } from '@/hooks/useMeasure';
 * import { useCamera } from '@/hooks/useCamera';
 * import { useLayers } from '@/hooks/useLayers';
 * import { usePicker } from '@/hooks/usePicker';
 * import { useEventHandler } from '@/hooks/useEventHandler';
 * import { useTooltip } from '@/hooks/useTooltip';
 * import 'cesium/Build/Cesium/Widgets/widgets.css';
 *
 * const container = ref<HTMLElement>();
 * const token = 'your_cesium_ion_token';
 *
 * // 1. Viewer
 * const { viewer, ready } = useViewer(container, { token });
 *
 * // 2. 图层
 * const layers = useLayers(viewer);
 * const layerSwitches = reactive({ terrain: true, satellite: true });
 * watch(() => layerSwitches.terrain, (v) => {
 *     v ? layers.enableTerrain()  : layers.disableTerrain();
 *   });
 *   watch(() => layerSwitches.satellite, (v) => {
 *     v ? layers.addImageryLayer('satellite', { url: '...' }) : layers.removeLayer('satellite');
 *   });
 *
 * // 3. 绘制
 * const draw = useDraw(viewer);
 * function toggleDraw(type: string) {
 *   if (draw.isDrawing.value && draw.currentType.value === type) {
 *     draw.cancelDraw();
 *   } else {
 *     draw.startDraw(type as any);
 *   }
 * }
 * function cancelDraw() { draw.cancelDraw(); }
 * function undoDraw() { draw.undo(); }
 * function finishDraw() { draw.finishDraw(); }
 *
 * // 4. 测量
 * const { startMeasure, stopMeasure, clearAll: clearMeasureAll, currentResult: measureResult } = useMeasure(viewer);
 * function toggleMeasure(type: string) {
 *   if (measureResult.value?.type === type && measureResult.value?.value > 0) {
 *     stopMeasure();
 *   } else {
 *     startMeasure(type as any);
 *   }
 * }
 * function clearMeasures() { clearMeasureAll(); }
 *
 * // 5. 相机
 * const { saveBookmark, restoreBookmark, bookmarks } = useCamera(viewer);
 * function cameraBookmark() {
 *   saveBookmark(`书签 ${bookmarks.value.length + 1}`);
 * }
 * function restoreBookmarkByIndex(e: Event) {
 *   const idx = parseInt((e.target as HTMLSelectElement).value);
 *   if (!isNaN(idx)) restoreBookmark(bookmarks.value[idx]?.name ?? '');
 * }
 *
 * // 6. 拾取
 * const { picked } = usePicker(viewer);
 *
 * // 7. Tooltip
 * const tooltip = useTooltip();
 * useEventHandler(viewer).on(
 *   ScreenSpaceEventType.MOUSE_MOVE,
 *   (e) => {
 *     if (picked.value) {
 *       tooltip.show(
 *         `经度: ${picked.value.longitude.toFixed(4)}°<br>纬度: ${picked.value.latitude.toFixed(4)}°`,
 *         { x: e.endPosition.x, y: e.endPosition.y },
 *       );
 *     } else {
 *       tooltip.hide();
 *     }
 *   },
 * );
 * </script>
 *
 * <style>
 * .toolbar { position: absolute; top: 10px; left: 50%; transform: translateX(-50%);
 *   z-index: 1000; background: rgba(0,0,0,0.7); padding: 8px 16px; border-radius: 8px; display: flex; gap: 6px;
 *   align-items: center; flex-wrap: wrap; }
 * .toolbar button { background: #1a73e8; color: #fff; border: none; padding: 4px 12px; border-radius: 4px; cursor: pointer; font-size: 13px; }
 * .toolbar button:hover { background: #1557b0; }
 * .toolbar select { background: #333; color: #fff; border: 1px solid #555; padding: 4px 8px; border-radius: 4px; }
 * .toolbar label { color: #ccc; font-size: 13px; display: flex; align-items: center; gap: 4px; }
 * .info-panel { position: absolute; bottom: 30px; left: 20px; z-index: 1000;
 *   background: rgba(0,0,0,0.65); color: #fff; padding: 10px 16px; border-radius: 6px; font-size: 13px; }
 * </style>
 * ```
 */

/**
 * ## 本章总结
 *
 * | Hook | 功能 | 核心依赖 |
 * |------|------|---------|
 * | useViewer | Viewer 初始化/销毁/ready | Cesium.Viewer |
 * | useCamera | 相机状态/飞行/书签 | Cesium.Camera |
 * | useLayers | 图层 CRUD/地形切换/分组 | Cesium.ImageryLayer, TerrainProvider |
 * | useDraw | 绘制点线面体（状态机） | ScreenSpaceEventHandler |
 * | useMeasure | 距离/面积/高度测量 | ScreenSpaceEventHandler |
 * | usePicker | 场景拾取（经纬度 + 对象） | Scene.pick, globe.pick |
 * | useEventHandler | 事件集中管理/防泄漏 | ScreenSpaceEventHandler |
 * | useTooltip | 气泡提示/HTML内容/跟随鼠标 | DOM div |
 *
 * ## 最佳实践
 *
 * 1. **避免多层嵌套 watch**：绘制和测量同时启用时，watch 可能会交叉触发，建议使用 `pause()`/`resume()`
 * 2. **善用 readonly**：暴露给模板的状态用 `readonly` 包裹，防止模板意外修改
 * 3. **组件卸载自动清理**：所有 hooks 在 `onUnmounted` 中释放资源
 * 4. **响应式引用 vs 原始对象**：模板使用 `ref`/`reactive`，内部逻辑保持原始类型避免 unwrap 开销
 * 5. **类型导出**：每个 hook 同时导出 `XXXReturn` 接口，方便组合使用时推断
 *
 * > 基于 Cesium v1.118 | 编写时间：2026年6月
 */
