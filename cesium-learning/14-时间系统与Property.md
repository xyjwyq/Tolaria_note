# 14 - 时间系统与动态属性 Property

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 对应 cesiumjs-skills：`cesiumjs-time-properties`（~57 个公开符号）
> 参考：公众号「GIS探索发现」《CesiumJS Skills中不可错过的知识点-08：时间系统与动态属性Property详解》
> 前置要求：已完成 03-核心API，了解 Entity 基本使用
> 关联章节：03-核心API（Clock/Entity）、10-模型与粒子（模型动画）、13-SpatialMath深入

**时间动态性是 Cesium 区别于所有其他 Web 地图引擎的核心卖点。** 它内置了一套完整的时间系统与属性机制，使得我们可以用声明式的方式描述"某个物体在什么时间在哪、长什么样"，而无需自己写帧循环来更新状态。

---

## 14.1 时间的基石：JulianDate（儒略日）

Cesium 内部不使用 JavaScript 原生 `Date`，而是使用 `JulianDate`。

### 为什么不用 Date？

- `Date` 是基于 UNIX 时间戳（毫秒），不支持闰秒
- 在卫星轨道计算、天文仿真等场景，毫秒级精度+闰秒支持至关重要
- `JulianDate` 分为 `dayNumber`（儒略日整数部分）+ `secondsOfDay`（当天秒数），数值稳定性更好
- Cesium 内部采用国际原子时（TAI），维护闰秒表处理 UTC↔TAI

### 常用操作

```typescript
import { JulianDate } from "cesium";

// 创建
const date = JulianDate.fromIso8601("2025-06-15T12:00:00Z");
const jd = JulianDate.fromDate(new Date("2025-06-15T12:00:00Z"));
const now = JulianDate.now(); // 当前时间

// 格式转换
const iso = JulianDate.toIso8601(date);     // → "2025-06-15T12:00:00Z"
const greg = JulianDate.toGregorianDate(date); // → { year, month, day, hour, minute, second }

// 时间算术（注意：复用 result 对象，避免 GC）
const r = new JulianDate();
JulianDate.addSeconds(date, 3600, r);   // +3600 秒
JulianDate.addMinutes(date, 60, r);     // +60 分
JulianDate.addHours(date, 24, r);       // +24 小时
JulianDate.addDays(date, 7, r);         // +7 天

// 时间差
const diff = JulianDate.secondsDifference(stop, start); // 秒差
JulianDate.daysDifference(stop, start);                  // 天差

// 比较
JulianDate.lessThan(date, stop);      // true/false
JulianDate.lessThanOrEquals(date, stop);
JulianDate.greaterThan(date, stop);
JulianDate.compare(date, stop);       // -1, 0, 1
```

### 🔴 性能陷阱：不要在循环中 new JulianDate()

```typescript
// ❌ 不好：每次循环创建一个新对象
for (let i = 0; i < 1000; i++) {
  const t = JulianDate.addSeconds(start, i, new JulianDate());
}

// ✅ 好：复用 result 对象
const tmp = new JulianDate();
for (let i = 0; i < 1000; i++) {
  const t = JulianDate.addSeconds(start, i, tmp);
}
```

---

## 14.2 Clock：仿真时钟控制器

`Viewer` 自动初始化一个 `Clock`（`viewer.clock`），它扮演节拍器的角色。

```typescript
import { ClockRange, ClockStep, JulianDate } from "cesium";

// 配置时钟
const start = JulianDate.fromIso8601("2025-06-15T00:00:00Z");
const stop = JulianDate.addHours(start, 24, new JulianDate());

viewer.clock.startTime = start.clone();
viewer.clock.stopTime = stop.clone();
viewer.clock.currentTime = start.clone();
viewer.clock.clockRange = ClockRange.LOOP_STOP;  // 循环
viewer.clock.multiplier = 60;                     // 60 倍速
viewer.clock.shouldAnimate = true;                // 开始流逝
viewer.timeline.zoomTo(start, stop);              // 时间轴定位

// 每帧回调
viewer.clock.onTick.addEventListener(clock => {
  console.log(JulianDate.toIso8601(clock.currentTime));
});
```

### ClockRange（时间边界行为）

| 枚举值 | 行为 |
|:------|:----|
| `ClockRange.UNBOUNDED` | 越过边界后无限继续 |
| `ClockRange.CLAMPED` | 到边界时停住 |
| `ClockRange.LOOP_STOP` | 到终点跳回起点循环 |

### ClockStep（推进方式）

| 枚举值 | 行为 |
|:------|:----|
| `ClockStep.TICK_DEPENDENT` | 每帧前进 `multiplier` 秒（掉帧会变慢）。**适合确定性回放** |
| `ClockStep.SYSTEM_CLOCK_MULTIPLIER` | **默认**。依据实际流逝时间×`multiplier`，掉帧不影响时间流速 |
| `ClockStep.SYSTEM_CLOCK` | 强制对齐系统时间，忽略 multiplier |

---

## 14.3 TimeInterval 与 TimeIntervalCollection

离散时间段表达。例如：某架无人机只在 10:00~12:00 之间存在。

```typescript
import { TimeInterval, TimeIntervalCollection, JulianDate } from "cesium";

// 单个时间段
const interval = TimeInterval.fromIso8601({
  iso8601: "2025-06-15T00:00:00Z/2025-06-16T00:00:00Z",
  data: { phase: "daylight" } // 可附加业务数据
});

// 检查时间是否在时间段内
const query = JulianDate.fromIso8601("2025-06-15T12:00:00Z");
const inside = TimeInterval.contains(interval, query);

// 实体可用性：只在时间区间内渲染
entity.availability = new TimeIntervalCollection([
  new TimeInterval({
    start: JulianDate.fromIso8601("2025-06-15T00:00:00Z"),
    stop: JulianDate.fromIso8601("2025-06-16T00:00:00Z"),
  })
]);
```

---

## 14.4 Property 体系

Entity 的所有表现属性（位置、颜色、大小等）底层都是 `Property`。Cesium 在每帧执行 `property.getValue(time)`，传入当前时间获取该时刻的值。

### Property 接口协议

所有 Property 类型都遵循统一的接口契约，理解它对自定义扩展至关重要：

```typescript
interface Property<T = any> {
  readonly isConstant: boolean;           // 值是否不随时间变化（Cesium 据此优化缓存策略）
  readonly definitionChanged: Event;      // 值变化时触发的事件
  getValue(time: JulianDate, result?: T): T | undefined;  // 核心方法：按时间取值
  equals(other: Property): boolean;       // 深比较
}
```

> **isConstant 的重要性**：Cesium 内部会检查 `isConstant` 来决定是否每帧重新求值。如果 `CallbackProperty` 的 `isConstant` 设为 `true` 但值实际在变化，Cesium 会使用脏缓存，导致显示不更新。反之，如果设为 `false` 但值恒定，则每帧无谓地执行回调。**务必如实声明。**

### ① ConstantProperty——常量

```typescript
import { ConstantProperty, Color } from "cesium";

const prop = new ConstantProperty(Color.RED);
prop.setValue(Color.BLUE); // 会触发 definitionChanged 事件

// 写法上：entity.position = Cartesian3.fromDegrees(...) 
// Cesium 内部会自动包装为 ConstantProperty
```

### ② SampledProperty——采样插值（核心）

离散采样点 → Cesium 自动插值：

```typescript
import { SampledProperty, JulianDate, LagrangePolynomialApproximation, ExtrapolationType } from "cesium";

const prop = new SampledProperty(Number);
const t0 = JulianDate.fromIso8601("2025-06-15T00:00:00Z");

prop.addSample(t0, 1.0);
prop.addSample(JulianDate.addSeconds(t0, 60, new JulianDate()), 2.5);
prop.addSample(JulianDate.addSeconds(t0, 120, new JulianDate()), 1.0);

// 获取 30s 处的值（自动插值）
const v = prop.getValue(JulianDate.addSeconds(t0, 30, new JulianDate())); // ≈ 1.75

// 自定义插值
prop.setInterpolationOptions({
  interpolationDegree: 5,
  interpolationAlgorithm: LagrangePolynomialApproximation,
});

// 外推策略（超出采样范围时的行为——前后方向独立控制）
prop.forwardExtrapolationType = ExtrapolationType.HOLD;       // 超出终点：保持最后一个值
prop.forwardExtrapolationType = ExtrapolationType.EXTRAPOLATE; // 超出终点：按趋势推算
prop.forwardExtrapolationType = ExtrapolationType.NONE;       // 超出终点：返回 undefined
prop.backwardExtrapolationType = ExtrapolationType.HOLD;      // 超出起点：保持第一个值

```

### ③ SampledPositionProperty——位置插值专用

针对 `Cartesian3` 优化的 SampledProperty。支持参考系设定和外推策略：

```typescript
import { SampledPositionProperty, ReferenceFrame, LagrangePolynomialApproximation, ExtrapolationType, JulianDate, Cartesian3 } from "cesium";

const position = new SampledPositionProperty(ReferenceFrame.FIXED);
// 或 ReferenceFrame.INERTIAL（惯性系，地球自转影响位置——卫星轨道常用）

const start = JulianDate.fromIso8601("2025-06-15T00:00:00Z");
position.addSample(start, Cartesian3.fromDegrees(-75, 40, 1000));
position.addSample(JulianDate.addSeconds(start, 60, new JulianDate()), Cartesian3.fromDegrees(-75.1, 40.1, 1200));
position.addSample(JulianDate.addSeconds(start, 120, new JulianDate()), Cartesian3.fromDegrees(-75.2, 40.2, 1000));

// 插值设置（与 SampledProperty 完全相同的接口）
position.setInterpolationOptions({
  interpolationDegree: 5,
  interpolationAlgorithm: LagrangePolynomialApproximation
});

// 外推策略
position.forwardExtrapolationType = ExtrapolationType.HOLD;  // 超出终点保持最后值
position.backwardExtrapolationType = ExtrapolationType.HOLD; // 超出起点保持第一个值

// 获取任意时刻位置
const midPos = position.getValue(JulianDate.addSeconds(start, 30, new JulianDate()));
```

#### 实操：SampledPositionProperty + 轨迹可视化

```typescript
import { Viewer, JulianDate, SampledPositionProperty, LagrangePolynomialApproximation, Cartesian3, Color, ClockRange } from "cesium";

const viewer = new Viewer("cesiumContainer", { shouldAnimate: true });
const start = JulianDate.fromIso8601("2025-06-15T00:00:00Z");
const stop  = JulianDate.addHours(start, 2, new JulianDate());

viewer.clock.startTime = start.clone();
viewer.clock.stopTime  = stop.clone();
viewer.clock.currentTime = start.clone();
viewer.clock.clockRange = ClockRange.LOOP_STOP;
viewer.clock.multiplier = 30; // 30倍速回放
viewer.timeline.zoomTo(start, stop);

// 每隔5分钟采样一个 GPS 点
const pos = new SampledPositionProperty();
const tmpDate = new JulianDate();
for (let i = 0; i <= 24; i++) {
  JulianDate.addMinutes(start, i * 5, tmpDate);
  pos.addSample(tmpDate, Cartesian3.fromDegrees(-112 + i * 0.01, 36, 1000 + Math.sin(i) * 200));
}
pos.setInterpolationOptions({ interpolationDegree: 5, interpolationAlgorithm: LagrangePolynomialApproximation });
pos.forwardExtrapolationType = ExtrapolationType.HOLD; // 超出终点保持末位

// 轨迹实体
viewer.entities.add({
  position: pos,
  point: { pixelSize: 8, color: Color.YELLOW },
  path: { width: 3, leadTime: 0, trailTime: 600, material: Color.CYAN }
});
```

### 三种插值算法对比

| 算法 | 类名 | 阶数 | 特点 |
|:----|:----|:----:|:-----|
| **线性插值** | `LinearApproximation` | 固定1阶 | 最快，折线衔接 |
| **拉格朗日插值** | `LagrangePolynomialApproximation` | 1~9 阶 | 稀疏采样下平滑。**建议 ≤5 阶**，否则龙格现象 |
| **埃尔米特插值** | `HermitePolynomialApproximation` | 1~9 阶 | 有速度导数时最贴近物理真实的轨迹 |

```typescript
// 拉格朗日插值设置
position.setInterpolationOptions({
  interpolationDegree: 5,
  interpolationAlgorithm: LagrangePolynomialApproximation
});
```

### ④ CallbackProperty——每帧计算

```typescript
import { CallbackProperty, Color, JulianDate } from "cesium";

const startTime = JulianDate.now();

const pulse = new CallbackProperty((time, result) => {
  const s = JulianDate.secondsDifference(time, startTime);
  return Color.RED.withAlpha(0.5 + 0.5 * Math.sin(s * 2), result ?? new Color());
}, false); // isConstant = false：告诉 Cesium 这是动态的

// ⚠️ 性能：每个 CallbackProperty 每帧执行 JS 回调
// ⚠️ 不要在回调中 new 对象，返回传入的 result
// ⚠️ 能用 SampledProperty 就不要用 CallbackProperty
```

#### 实操：CallbackProperty 脉冲圆 + 距离标注

```typescript
import { Viewer, CallbackProperty, Color, Cartesian3, JulianDate } from "cesium";

const viewer = new Viewer("cesiumContainer", { shouldAnimate: true });
const startTime = JulianDate.now();

// ① 脉冲圆：半径随时间呼吸
const pulseRadius = new CallbackProperty((time, result) => {
  const elapsed = JulianDate.secondsDifference(time, startTime);
  const r = 5000 + 3000 * Math.sin(elapsed * 0.5); // 5km ± 3km
  return (result ?? 0) as number; // 复用 result
}, false);

viewer.entities.add({
  position: Cartesian3.fromDegrees(-112, 36),
  ellipse: {
    semiMajorAxis: pulseRadius,
    semiMinorAxis: pulseRadius,
    material: Color.RED.withAlpha(0.4),
  }
});

// ② 颜色渐变：alpha 随时间脉冲
const pulseAlpha = new CallbackProperty((time, result) => {
  const elapsed = JulianDate.secondsDifference(time, startTime);
  return Color.RED.withAlpha(0.3 + 0.4 * Math.abs(Math.sin(elapsed * 0.8)), result ?? new Color());
}, false);

viewer.entities.add({
  position: Cartesian3.fromDegrees(-112.05, 36),
  ellipse: {
    semiMajorAxis: 4000,
    semiMinorAxis: 4000,
    material: pulseAlpha, // 颜色 Property 直接作为材质
  }
});
```

### ⑤ CompositeProperty——时间段组合

```typescript
import { CompositeProperty, ConstantProperty, SampledProperty, TimeInterval, JulianDate } from "cesium";

const composite = new CompositeProperty();

// 上半天：恒定为 1.0
composite.intervals.addInterval(TimeInterval.fromIso8601({
  iso8601: "2025-06-15T00:00:00Z/2025-06-15T12:00:00Z",
  data: new ConstantProperty(1.0)
}));

// 下半天：平滑变化
const sampled = new SampledProperty(Number);
sampled.addSample(JulianDate.fromIso8601("2025-06-15T12:00:00Z"), 1.0);
sampled.addSample(JulianDate.fromIso8601("2025-06-16T00:00:00Z"), 5.0);

composite.intervals.addInterval(TimeInterval.fromIso8601({
  iso8601: "2025-06-15T12:00:00Z/2025-06-16T00:00:00Z",
  isStartIncluded: false, // 防止时间交点冲突
  data: sampled
}));
```

### ⑥ VelocityOrientationProperty——自动朝向

车辆/飞机沿轨迹运动时，需让模型始终"看向"前进方向：

```typescript
import { VelocityOrientationProperty, SampledPositionProperty } from "cesium";

const position = new SampledPositionProperty();
// ... position.addSample(...) 添加位置点 ...

viewer.entities.add({
  position,
  orientation: new VelocityOrientationProperty(position), // ← 自动算朝向！
  model: { uri: "aircraft.glb", minimumPixelSize: 64 },
});
```

### ⑦ ReferenceProperty——跨实体关联

```typescript
import { ReferenceProperty } from "cesium";

// 领队
viewer.entities.add({ id: "leader", position: Cartesian3.fromDegrees(-75, 40, 1000) });

// 追随者：位置绑定 leader#position
viewer.entities.add({
  id: "follower",
  position: ReferenceProperty.fromString(viewer.entities, "leader#position"),
  point: { pixelSize: 10 }
});
```

---

## 14.5 Material Properties：时间动态材质

Material Properties 控制 Entity 表面外观，所有选项均可接受 Property 实例实现时间动态。这是 Property 体系最直观的应用场景之一。

### 材质类型总览

| 类型 | 适用对象 | 用途 |
|:----|:--------|:----|
| `ColorMaterialProperty` | 面/Polyline | 纯色填充 |
| `ImageMaterialProperty` | 面 | 贴图填充 |
| `GridMaterialProperty` | 面 | 网格线填充 |
| `StripeMaterialProperty` | 面 | 条纹填充 |
| `CheckerboardMaterialProperty` | 面 | 棋盘格填充 |
| `PolylineArrowMaterialProperty` | Polyline | 箭头尾迹 |
| `PolylineDashMaterialProperty` | Polyline | 虚线 |
| `PolylineGlowMaterialProperty` | Polyline | 发光线 |
| `PolylineOutlineMaterialProperty` | Polyline | 带轮廓线 |

### 时间动态材质示例

```typescript
import { ColorMaterialProperty, SampledProperty, Color, JulianDate } from "cesium";

// 静态颜色材质
const solid = new ColorMaterialProperty(Color.RED);

// 动态颜色：随时间渐变蓝→红
const colorProp = new SampledProperty(Color);
const t0 = JulianDate.fromIso8601("2025-06-15T00:00:00Z");
colorProp.addSample(t0, Color.BLUE);
colorProp.addSample(JulianDate.addHours(t0, 6, new JulianDate()), Color.RED);
const animated = new ColorMaterialProperty(colorProp);

// 在 Entity 中使用
viewer.entities.add({
  rectangle: {
    coordinates: /* ... */,
    material: animated, // 颜色随时间自动渐变
  }
});
```

> Material Properties 的属性（如颜色、透明度、重复次数等）都可以是任意 `Property` 实例——`ConstantProperty`、`SampledProperty`、`CallbackProperty` 均可，时间动态能力天然具备。

---

## 14.6 样条线 Splines（纯数学曲线）

与基于 JulianDate 的采样插值不同，Splines 使用**无单位参数** `t` 来控制曲线位置，常用于**相机漫游路线**：

```typescript
import { HermiteSpline, CatmullRomSpline, LinearSpline, QuaternionSpline, Cartesian3 } from "cesium";

// 自然三次 Hermite（C2 连续，自动算端点切线）
const spline = HermiteSpline.createNaturalCubic({
  times: [0, 1.5, 3, 4.5, 6],
  points: [p0, p1, p2, p3, p4],
});
const point = spline.evaluate(2.5); // t=2.5 处的三维位置

// CatmullRom（C1 连续，完全穿过控制点）
const catmull = new CatmullRomSpline({
  times: [0, 1, 2, 3],
  points: [p0, p1, p2, p3],
});
```

### HermiteSpline 的三种构造方式

```typescript
// ① createNaturalCubic：自动计算端点切线，C2 连续（最常用）
HermiteSpline.createNaturalCubic({ times, points });

// ② createClampedCubic：指定首尾切线方向
HermiteSpline.createClampedCubic({ times, points, firstTangent, lastTangent });

// ③ createC1：为每个控制点显式提供切线
HermiteSpline.createC1({ times, points, tangents });
```

### 7 种样条线对比

| 类型 | 连续性 | 用途 |
|:----|:-----:|:----|
| `LinearSpline` | C0 | 简单折线 |
| `HermiteSpline` | C2+ | 相机漫游（主推，三种构造方式） |
| `CatmullRomSpline` | C1 | 散点自动平滑 |
| `QuaternionSpline` | C1 SLERP | 旋转姿态平滑 |
| `ConstantSpline` | — | 占位 |
| `SteppedSpline` | 阶跃 | 离散状态 |
| `MorphWeightSpline` | — | glTF morph target |

---

## 14.7 EasingFunction：相机飞行曲线

`EasingFunction` 控制 `camera.flyTo` 的时序曲线（不属于 Property 插值体系，但属于时间系统的重要组成）：

```typescript
import { EasingFunction, Cartesian3 } from "cesium";

viewer.camera.flyTo({
  destination: Cartesian3.fromDegrees(-75, 40, 50000),
  duration: 3.0,
  easingFunction: EasingFunction.CUBIC_IN_OUT, // 缓入缓出
});
```

### 常用缓动函数

| 类别 | 常量示例 | 曲线特征 |
|:----|:--------|:--------|
| 线性 | `LINEAR_NONE` | 匀速 |
| 二次/三次 | `QUADRATIC_IN_OUT`、`CUBIC_IN_OUT` | 平滑起停 |
| 四次/五次 | `QUARTIC_IN_OUT`、`QUINTIC_IN_OUT` | 更强的缓入缓出 |
| 正弦 | `SINUSOIDAL_IN_OUT` | 柔和过渡 |
| 指数 | `EXPONENTIAL_IN_OUT` | 陡峭过渡 |
| 圆形 | `CIRCULAR_IN_OUT` | 圆弧缓动 |
| 弹性 | `ELASTIC_OUT` | 弹簧效果 |
| 回弹 | `BACK_IN_OUT` | 超调回弹 |
| 弹跳 | `BOUNCE_OUT` | 弹球效果 |

> 每个类别都有 `_IN`（缓入）、`_OUT`（缓出）、`_IN_OUT`（缓入缓出）三种变体。

---

## 14.8 CZML 时序数据

CZML 是基于 JSON 的时态场景描述格式，适合组织**海量时序轨迹和动态属性**：

```typescript
import { Viewer, CzmlDataSource } from "cesium";

const czml = [
  {
    id: "document",
    version: "1.0",
    clock: {
      interval: "2025-06-15T00:00:00Z/2025-06-15T06:00:00Z",
      currentTime: "2025-06-15T00:00:00Z",
      multiplier: 60,
      range: "LOOP_STOP",
      step: "SYSTEM_CLOCK_MULTIPLIER" // 时钟推进方式，与 ClockStep 对应
    }
  },
  {
    id: "aircraft",
    availability: "2025-06-15T00:00:00Z/2025-06-15T06:00:00Z",
    position: {
      epoch: "2025-06-15T00:00:00Z",
      // 时间偏移: [sec, lng, lat, h, ...]
      cartographicDegrees: [
        0, -75, 40, 10000,
        10800, -88, 42, 11000,
        21600, -118, 34, 9000
      ],
      interpolationAlgorithm: "LAGRANGE",
      interpolationDegree: 5
    },
    point: { pixelSize: 10, color: { rgba: [255, 255, 0, 255] } } // 可视化
  },
];

const ds = await CzmlDataSource.load(czml);
viewer.zoomTo(ds);
```

> CZML 中 epoch + 时间偏移数组的数据格式是**最推荐的时序数据组织形式**，Cesium 内部做了专门的批量构建优化。

---

## 14.9 综合实战：飞机轨迹动画

将 Clock + SampledPosition + VelocityOrientation + Path + availability 串联：

```typescript
import {
  Viewer, JulianDate, ClockRange, SampledPositionProperty, VelocityOrientationProperty,
  TimeIntervalCollection, TimeInterval, Cartesian3, LagrangePolynomialApproximation,
} from "cesium";

const viewer = new Viewer("cesiumContainer", { shouldAnimate: true });

// 1. 时钟
const start = JulianDate.fromIso8601("2025-06-15T16:00:00Z");
const stop = JulianDate.addSeconds(start, 360, new JulianDate());
viewer.clock.startTime = start.clone();
viewer.clock.stopTime = stop.clone();
viewer.clock.currentTime = start.clone();
viewer.clock.clockRange = ClockRange.LOOP_STOP;
viewer.clock.multiplier = 10;
viewer.timeline.zoomTo(start, stop);

// 2. 位置采样
const position = new SampledPositionProperty();
const tmpDate = new JulianDate(); // 复用 result 对象，避免循环中 GC
// 圆形航线，每 45° 一个采样
for (let i = 0; i <= 360; i += 45) {
  const r = (i * Math.PI) / 180;
  position.addSample(
    JulianDate.addSeconds(start, i, tmpDate),
    Cartesian3.fromDegrees(-112 + 0.045 * Math.cos(r), 36 + 0.03 * Math.sin(r), 2000)
  );
}
position.setInterpolationOptions({
  interpolationDegree: 5,
  interpolationAlgorithm: LagrangePolynomialApproximation
});

// 3. 实体
viewer.trackedEntity = viewer.entities.add({
  availability: new TimeIntervalCollection([new TimeInterval({ start, stop })]),
  position,
  orientation: new VelocityOrientationProperty(position),
  model: { uri: "aircraft.glb", minimumPixelSize: 64 },
  path: { resolution: 1, width: 10, leadTime: 0, trailTime: 60 }
});
```

---

## 14.10 性能避坑指南

1. ✅ **优先 SampledProperty**：按时间查找+插值的效率远高于每帧执行 JS 回调
2. ✅ **interpolationDegree ≤ 5**：高阶插值在稀疏采样下会产生龙格振荡
3. ✅ **复用 result 对象**：Cesium 大量 API 支持 `result` 参数，循环中复用避免 GC
4. ✅ **设 availability**：超出时间范围的实体不会被更新和渲染
5. ✅ **CallbackProperty 中如实声明 isConstant**：如果返回 `true` 但值在变化，Cesium 将使用脏缓存；返回 `false` 但值恒定则每帧无谓执行
6. ✅ **不要每帧 new 对象**：在 CallbackProperty 中修改并返回 `result`
7. ✅ **海量时序数据用 CZML**：Cesium 对 CZML 的批量样本插入做了专门优化
8. ✅ **ExtrapolationType.HOLD 代替重复采样**：轨迹结束后停在最后位置
9. ✅ **回放用 TICK_DEPENDENT / 实况用 SYSTEM_CLOCK_MULTIPLIER**
10. ✅ **尽量减少 CallbackProperty 数量**：每个函数每帧执行
11. ✅ **批量添加采样点用 addSampleMany**：比逐个 `addSample` 更高效，减少内部排序开销

```typescript
// addSampleMany 批量添加
const times = [t0, t1, t2, t3];
const values = [1.0, 2.5, 1.0, 3.0];
position.addSampleMany(times, values);
```

---

## 14.11 关键枚举速查

| 枚举 | 值 | 说明 |
|:-----|:--|:-----|
| `ClockRange` | `UNBOUNDED` / `CLAMPED` / `LOOP_STOP` | 时钟到达边界的行为 |
| `ClockStep` | `TICK_DEPENDENT` / `SYSTEM_CLOCK_MULTIPLIER` / `SYSTEM_CLOCK` | 时钟推进方式 |
| `ExtrapolationType` | `NONE` / `HOLD` / `EXTRAPOLATE` | 超出采样范围时的插值策略（前后独立设置） |
| `TimeStandard` | `UTC` / `TAI` | 时间标准：UTC 含闰秒、TAI 原子时（Cesium 内部使用 TAI） |
| `ReferenceFrame` | `FIXED` / `INERTIAL` | 参考系：FIXED 固定在地球上、INERTIAL 惯性系（地球自转不影响位置） |
| `TrackingReferenceFrame` | `AUTODETECT` / `ECI` / `ECEF` / `INERTIAL` / `ENU` | v1.124+ 实体跟踪参考系 |

> `TimeStandard.UTC` 和 `TimeStandard.TAI` 的区别：Cesium 内部始终使用 TAI 存储 JulianDate，`JulianDate.fromIso8601` 自动将 UTC 转换为 TAI（减去闰秒偏移）。输出时 `toIso8601` 默认转回 UTC。

---

## 知识点对照

| 本节内容 | cesiumjs-skills 对应 | 公众号参考 |
|:--------|:-------------------:|:---------:|
| JulianDate | time-properties | 🔹 第08篇 |
| Clock | time-properties | 🔹 第08篇 |
| TimeInterval/Collection | time-properties | 🔹 第08篇 |
| Property 接口协议 | time-properties | — |
| ConstantProperty | time-properties | — |
| SampledProperty | time-properties | 🔹 第08篇 |
| SampledPositionProperty | time-properties | 🔹 第08篇 |
| CallbackProperty | time-properties | 🔹 第08篇 |
| CompositeProperty | time-properties | 🔹 第08篇 |
| VelocityOrientationProperty | time-properties | 🔹 第08篇 |
| ReferenceProperty | time-properties | 🔹 第08篇 |
| Material Properties | time-properties / materials-shaders | 🔹 第08篇 |
| Splines 体系 | time-properties | 🔹 第08篇 |
| EasingFunction | time-properties | — |
| CZML | entities | 🔹 第08篇 |
| 关键枚举速查 | time-properties | — |