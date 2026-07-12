# 13 - Spatial Math 深入：矩阵、四元数、包围盒与投影

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 对应 cesiumjs-skills：`cesiumjs-spatial-math`（~55 个公开符号）
> 前置要求：已完成 01-基础认知（坐标系基础概念见01）
> 关联章节：01-基础认知（坐标系概念）、14-时间系统与Property

Cesium 的所有三维计算都在笛卡尔空间完成。除了基础的经纬度↔笛卡尔转换外，日常开发中高频使用的还包括**矩阵变换**、**四元数旋转**、**包围盒计算**、**相交测试**和**投影**。本篇系统梳理这些进阶空间数学工具。

---

## 13.0 坐标系基础回顾

> 本节为快速回顾，详细内容见 01-基础认知。

Cesium 使用**地心地固坐标系（ECEF）**——右手系，原点在地心：

| 坐标类型 | 分量 | 说明 |
|:--------|:----|:-----|
| `Cartesian3` | (x, y, z) | ECEF 笛卡尔坐标，单位米，Cesium 内部所有 3D 位置的表达形式 |
| `Cartographic` | (lon, lat, h) | 经度、纬度（弧度）、椭球高（米），人类可读的地理坐标 |
| `Cartesian2` | (x, y) | 2D 坐标，屏幕像素或投影平面坐标 |

### Cartesian3 高频运算速查

| 类别 | 方法 | 说明 |
|:-----|:-----|:-----|
| 算术 | `add/subtract/multiplyByScalar/negate` | 向量加减、标量乘、取反 |
| 几何 | `cross/dot/normalize/magnitude/distance/angleBetween` | 叉积、点积、单位化、模、距离、夹角 |
| 插值 | `lerp/midpoint` | 线性插值、中点 |
| 比较 | `equalsEpsilon` | 浮点容差比较（不要用 `===`） |
| 转换 | `Cartesian3.fromDegrees/fromRadians` | 经纬度→笛卡尔（⚠️ v1.139+ 不要加 `new`） |
| 互转 | `Cartographic.fromCartesian/toCartesian` | Cartesian3↔Cartographic |
| 椭球 | `Ellipsoid.WGS84.cartesianToCartographic` | 通过椭球体转换 |

---

## 13.1 矩阵：Matrix3 / Matrix4

### Matrix4--4×4 变换矩阵

在 Cesium 中，`Matrix4` 是最常用的矩阵类型，用途包括：模型变换、相机变换、坐标系统转换、实例化位置控制。

```typescript
import { Matrix4, Matrix3, Cartesian3, Quaternion } from "cesium";

// 创建变换矩阵
const translation = Matrix4.fromTranslation(
  new Cartesian3(100, 200, 300) // xyz 平移量
);

// 从旋转 + 平移构建完整的变换矩阵
const rotation = Matrix4.fromRotationTranslation(
  Matrix3.fromQuaternion(someQuaternion),
  new Cartesian3(100, 0, 0)
);

// 从平移 + 四元数旋转 + 缩放构建
const trs = Matrix4.fromTranslationQuaternionRotationScale(
  Cartesian3.ZERO,      // 平移
  Quaternion.IDENTITY,  // 旋转
  new Cartesian3(2, 2, 2) // 缩放
);

// 均匀缩放
const scale = Matrix4.fromUniformScale(5.0);

// 矩阵乘法（复合变换）
const combined = Matrix4.multiply(a, b, new Matrix4());

// 矩阵求逆（通用）
const inverse = Matrix4.inverse(transform, new Matrix4());
// 刚体变换求逆（更快更稳定，推荐用于仅有旋转+平移的矩阵）
const inverseRigid = Matrix4.inverseTransformation(transform, new Matrix4());

// 矩阵×向量
const result = Matrix4.multiplyByPoint(transform, point, new Cartesian3());

// 矩阵分解
Matrix4.getTranslation(transform, new Cartesian3()); // 提取平移
Matrix4.getMatrix3(transform, new Matrix3());        // 提取旋转
Matrix4.getScale(transform, new Cartesian3());       // 提取缩放

// 单位矩阵
Matrix4.IDENTITY;         // 无变换的恒等矩阵
Matrix4.clone(identity);  // 克隆
```

### Matrix3--3×3 旋转矩阵

`Matrix3` 专用于旋转，存储 3x3 值：

```typescript
import { Matrix3, Quaternion, Math as CesiumMath } from "cesium";

// 绕 X 轴旋转 45°
const rotX = Matrix3.fromRotationX(CesiumMath.toRadians(45));

// 绕 Y、Z 轴旋转
const rotY = Matrix3.fromRotationY(CesiumMath.toRadians(30));
const rotZ = Matrix3.fromRotationZ(CesiumMath.toRadians(60));

// 矩阵转四元数
const quat = Quaternion.fromRotationMatrix(rotX);

// 矩阵乘法
const combined3 = Matrix3.multiply(rotX, rotY, new Matrix3());
```

**实战意义**：`viewer.camera.lookAtTransform(transform)` 接受的正是 Matrix4；`Primitive` 的 `modelMatrix` 也是 Matrix4。

---

## 13.2 四元数：Quaternion

四元数是表示**3D 旋转**的最佳方式--避免了欧拉角的万向锁问题，且比矩阵更紧凑。

```typescript
import { Quaternion, Math as CesiumMath, Cartesian3, Matrix3, HeadingPitchRoll } from "cesium";

// 方式一：从轴角创建（绕某条轴旋转某角度）
const quat = Quaternion.fromAxisAngle(
  Cartesian3.UNIT_Z,               // 绕 Z 轴
  CesiumMath.toRadians(45)         // 旋转 45°
);

// 方式二：从 HeadingPitchRoll 创建（更直观）
const hpr = new HeadingPitchRoll(
  CesiumMath.toRadians(45),   // 航向（Heading），绕 -Z 轴，顺时针
  CesiumMath.toRadians(-30),  // 俯仰（Pitch），绕 -Y 轴
  0                           // 翻滚（Roll），绕 +X 轴
);
const quatFromHpr = Quaternion.fromHeadingPitchRoll(hpr);

// 方式三：从旋转矩阵
const quatFromMat = Quaternion.fromRotationMatrix(matrix3);

// 四元数乘法（复合旋转）
const combined = Quaternion.multiply(q1, q2, new Quaternion());

// 球面线性插值（平滑旋转过渡）
Quaternion.slerp(q1, q2, 0.5, new Quaternion());

// 四元数取逆 / 共轭（单位四元数的共轭 = 逆，即反向旋转）
Quaternion.inverse(q, new Quaternion());
```

**实战场景**：`entity.orientation` 接受的就是 Quaternion；`VelocityOrientationProperty` 底层计算返回的也是四元数。

---

## 13.3 Transforms：矩阵工厂工具

`Transforms` 提供了大量矩阵工厂方法，是日常开发中**使用频率极高的工具类**：

```typescript
import { Transforms, Cartesian3, Matrix4, JulianDate } from "cesium";

// 最常用：从经纬度计算变换矩阵（将模型放置在特定位置）
const position = Cartesian3.fromDegrees(116.39, 39.91, 100);
const modelMatrix = Transforms.eastNorthUpToFixedFrame(position);
// 返回一个 Matrix4，将本地 ENU 坐标系变换到地心固定坐标系

// 从位置 + 姿态直接生成模型矩阵（最常用的定位方法）
const hpr = new HeadingPitchRoll(
  CesiumMath.toRadians(90),  // 航向 90°（朝东）
  0,                          // 俯仰 0°
  0                           // 翻滚 0°
);
const modelMatrix2 = Transforms.headingPitchRollToFixedFrame(
  position,                    // 位置
  hpr,                         // 姿态
  Ellipsoid.WGS84              // 椭球体（默认 WGS84，可省略）
);

// 如果只需要四元数方向（如 entity.orientation）
const orientation = Transforms.headingPitchRollQuaternion(position, hpr);

// 从已有模型矩阵反解 HPR
const recoveredHpr = Transforms.fixedFrameToHeadingPitchRoll(modelMatrix2);

// 从固定坐标系到本地坐标系的逆矩阵
const inverse = Matrix4.inverse(modelMatrix, new Matrix4());
```

### Transforms 常用方法一览

| 方法 | 输入 | 输出 | 用途 |
|:----|:----|:----|:----|
| `eastNorthUpToFixedFrame` | 笛卡尔坐标 | Matrix4 | 将模型放在地球表面的标准方法 |
| `headingPitchRollToFixedFrame` | 位置+姿态 | Matrix4 | 从位置和朝向直接生成模型矩阵 |
| `headingPitchRollQuaternion` | 位置+姿态 | Quaternion | 生成 entity.orientation 所需四元数 |
| `fixedFrameToHeadingPitchRoll` | Matrix4 | HeadingPitchRoll | 从已有矩阵反解朝向 |
| `northEastDownToFixedFrame` | 笛卡尔坐标 | Matrix4 | NED 框架（航空常用） |
| `localFrameToFixedFrameGenerator` | 轴方向组合 | 函数 | 自定义本地坐标系框架 |
| `inertialToFixedFrame` | 时间 | Matrix4 | 惯性系→地固系 |
| `fixedFrameToInertial` | 时间 | Matrix4 | 地固系→惯性系 |

> **HeadingPitchRoll 轴定义**：Heading =绕 **-Z**（顺时针航向），Pitch =绕 **-Y**（俯仰），Roll =绕 **+X**（翻滚）。角度均为弧度。

---

## 13.4 Ellipsoid / EllipsoidGeodesic / EllipsoidRhumbLine

```typescript
import { Ellipsoid, Cartographic, EllipsoidGeodesic, EllipsoidRhumbLine, Cartesian3 } from "cesium";

// 默认椭球体
const ellipsoid = Ellipsoid.WGS84;

// 从笛卡尔解算经纬高
const cartesian = Cartesian3.fromDegrees(116, 39, 10);
const carto = ellipsoid.cartesianToCartographic(cartesian);

// 计算某位置的地表法线（贴地方向）
const normal = ellipsoid.geodeticSurfaceNormal(cartesian, new Cartesian3());

// 将点投影到椭球面（去掉高度）
const onSurface = ellipsoid.scaleToGeodeticSurface(cartesian, new Cartesian3());

// 大地测量学：测地线（两点的最短弧路径）
const geodetic = new EllipsoidGeodesic(
  Cartographic.fromDegrees(116, 30),
  Cartographic.fromDegrees(121, 31)
);
const start = geodetic.start(); // 起点
const end = geodetic.end();     // 终点
const geodesicDist = geodetic.surfaceDistance; // 测地线表面距离（米）

// 计算两点距和沿线中点
const midPoint = geodetic.interpolateUsingFraction(
  0.5, // 0~1 的插值位置
  new Cartographic()
);

// 等角航向 Rhumb Line：恒定方位角的路径
const rhumb = new EllipsoidRhumbLine(
  Cartographic.fromDegrees(116, 30),
  Cartographic.fromDegrees(121, 31)
);
const rhumbDistance = rhumb.surfaceDistance; // 表面距离
```

---

## 13.5 包围盒与相交测试

### 包围体类型

| 类 | 形状 | 适用场景 |
|:--|:----|:--------|
| `BoundingSphere` | 球体 | 最简单，常用做视锥剔除和距离判断 |
| `OrientedBoundingBox` | 有向包围盒 | 更紧贴物体形状，适合非均匀几何 |
| `BoundingRectangle` | 2D 矩形 | 屏幕空间包围盒、2D 范围判断 |
| `Interval` | 一维区间 | 射线相交的时间/距离范围 |

```typescript
import { BoundingSphere, OrientedBoundingBox, Cartesian3, Matrix4 } from "cesium";

// 从点集计算最小包围球
const boundSph = BoundingSphere.fromPoints([p1, p2, p3, p4]);

// 有向包围盒（从变换矩阵构造）
const obb = OrientedBoundingBox.fromTransform(
  Matrix4.fromTranslation(new Cartesian3(0, 0, 0))
);
```

### 相交测试

```typescript
import { IntersectionTests, BoundingSphere, Cartesian3, Ray, Plane, Ellipsoid } from "cesium";

// 球与球是否相交
const hit = IntersectionTests.sphereSphere(sphereA, sphereB);

// 射线与椭球体相交（鼠标拾取地球表面的底层计算）
const ray = viewer.camera.getPickRay(mousePosition);
const hitInterval = IntersectionTests.rayEllipsoid(ray, Ellipsoid.WGS84);
// 返回 Interval { start, stop } 或 undefined
if (hitInterval) {
  const hitPoint = Ray.getPoint(ray, hitInterval.start, new Cartesian3());
}

// 射线与三角形相交（参数化距离 t 或 undefined）
const t = IntersectionTests.rayTriangleParametric(ray, v0, v1, v2, true);

// 射线与平面相交
const plane = Plane.fromPointNormal(Cartesian3.ZERO, Cartesian3.UNIT_Z);
const planeHit = IntersectionTests.rayPlane(ray, plane); // Cartesian3 或 undefined
```

---

## 13.6 投影系统

Cesium 内置了地图投影的完整实现：

```typescript
import { WebMercatorProjection, GeographicProjection, Math as CesiumMath, Rectangle, Cartographic, Cartesian2 } from "cesium";

// 1. Web Mercator（EPSG:3857）--最常见的瓦片投影
const mercator = new WebMercatorProjection();

// 经纬度 → 投影坐标（米）
const projected = mercator.project(Cartographic.fromDegrees(116, 39)); // { x: ..., y: ... }

// 投影坐标（米）← 经纬度
const geo = mercator.unproject(projected);

// 2. Geographic（等距圆柱投影）
const geoProj = new GeographicProjection();
const geoP = geoProj.project(Cartographic.fromDegrees(116, 39));
```

### 两者对比

| 投影 | 类名 | Cesium 中用途 |
|:----|:----|:-------------|
| Web Mercator | `WebMercatorProjection` | 大部分 2D 瓦片服务的投影（TMS/WMTS） |
| Geographic | `GeographicProjection` | 经纬度直接映射，Cesium 3D 模式默认 |

---

## 13.6b Ray 与 Plane

射线和平面是相交测试的基础构建块：

```typescript
import { Ray, Plane, Cartesian3, IntersectionTests } from "cesium";

// 射线：起点 + 方向（方向自动归一化）
const ray = new Ray(
  new Cartesian3(0, 0, 6378137),  // 起点
  new Cartesian3(0, 0, -1)        // 方向
);

// 沿射线取点
const ptOnRay = Ray.getPoint(ray, 1000.0, new Cartesian3()); // 距起点 1000m 处

// 平面：从点和法线构建
const plane = Plane.fromPointNormal(
  Cartesian3.ZERO,     // 平面上一点
  Cartesian3.UNIT_Z    // 法线方向
);

// 射线与平面相交
const hitPt = IntersectionTests.rayPlane(ray, plane); // Cartesian3 或 undefined
```

---

## 13.6c SceneTransforms：世界坐标 ↔ 屏幕坐标

`SceneTransforms` 是连接三维世界和二维屏幕的桥梁，在日常交互开发中极为常用：

```typescript
import { SceneTransforms, Cartesian3, Cartesian2 } from "cesium";

// 世界坐标 → 屏幕像素坐标（Cartesian2 或 undefined）
const winPos: Cartesian2 | undefined = SceneTransforms.worldToWindowCoordinates(
  viewer.scene,
  Cartesian3.fromDegrees(116.39, 39.91)
);

// 世界坐标 → 绘图缓冲区坐标（高 DPI 感知）
const bufPos = SceneTransforms.worldToDrawingBufferCoordinates(
  viewer.scene,
  worldPos
);

// 判断点是否在屏幕可见范围内
if (!winPos) {
  console.log("该位置不在当前视野内");
}
```

---

## 13.7 实用数学函数

`CesiumMath`（导入时需用 `Math as CesiumMath`）是 Cesium 的数学工具箱，覆盖角度转换、数值钳制、浮点比较等日常需求：

```typescript
import { Math as CesiumMath } from "cesium";

// 角度转换
CesiumMath.toRadians(180);     // → π
CesiumMath.toDegrees(Math.PI); // → 180

// 数值夹紧
CesiumMath.clamp(value, 0, 1); // 限制在 0~1 之间

// 线性插值
CesiumMath.lerp(a, b, t);      // = a + (b - a) * t

// 标准化角度
CesiumMath.convertLongitudeRange(200);  // → -160（经度归一化到 [-π, π)）
CesiumMath.negativePiToPi(4.5);         // → 4.5 - 2π（归到 [-π, π]）
CesiumMath.zeroToTwoPi(-1);             // → 2π - 1（归到 [0, 2π]）

// 符号函数
CesiumMath.sign(-5);   // → -1
CesiumMath.sign(0);    // → 0
CesiumMath.sign(3);    // → 1

// ⭐ 浮点数比较（极其重要！3D 计算中不要用 === 比较浮点数）
CesiumMath.equalsEpsilon(0.1 + 0.2, 0.3, CesiumMath.EPSILON7); // true
// EPSILON1(0.1) ~ EPSILON21(1e-21)，常用 EPSILON7(1e-7) 作为默认精度

// 常用常量
CesiumMath.PI;           // π
CesiumMath.TWO_PI;       // 2π
CesiumMath.PI_OVER_TWO;  // π/2
CesiumMath.PI_OVER_FOUR; // π/4
CesiumMath.RADIANS_PER_DEGREE; // π/180
```

---

## 13.8 综合实战示例

### 将模型放置在地球表面的指定位置并设朝向

```typescript
import {
  Cartesian3, Transforms, HeadingPitchRoll, Math as CesiumMath
} from "cesium";

// 模型放置位置：天安门广场
const position = Cartesian3.fromDegrees(116.397, 39.907, 0);

// ✅ 最简方法：直接用 headingPitchRollToFixedFrame（一行搞定）
const hpr = new HeadingPitchRoll(
  CesiumMath.toRadians(45), // 航向 45°
  0,                         // 俯仰 0°
  0                          // 翻滚 0°
);
const modelMatrix = Transforms.headingPitchRollToFixedFrame(position, hpr);
primitive.modelMatrix = modelMatrix;

// 如果是 Entity，用 headingPitchRollQuaternion
entity.orientation = Transforms.headingPitchRollQuaternion(position, hpr);
entity.position = position;
```

> **对比**：旧方法需要手动组合 `ENU矩阵 × 旋转矩阵`（4 步），新方法一步搞定。除非需要更细粒度控制（如局部偏移），否则优先使用 `headingPitchRollToFixedFrame`。

### 在本地 ENU 坐标系中偏移位置

```typescript
import { Cartesian3, Transforms, Matrix4 } from "cesium";

const origin = Cartesian3.fromDegrees(116.39, 39.91, 0);
const enuMatrix = Transforms.eastNorthUpToFixedFrame(origin);

// 在本地坐标系中偏移：东 500m，北 200m，上 100m
const offsetPos = Matrix4.multiplyByPoint(
  enuMatrix,
  new Cartesian3(500, 200, 100),
  new Cartesian3()
);
```

### 判断点击位置是否在包围球内

```typescript
import { BoundingSphere, Cartesian3 } from "cesium";

viewer.screenSpaceEventHandler.setInputAction(movement => {
  const cartesian = viewer.scene.pickPosition(movement.position);
  if (!cartesian) return;

  // 检查是否在某个 Building 的包围球内
  const contains = BoundingSphere.contains(buildingBoundingSphere, cartesian);
  if (contains) {
    console.log("点击了建筑区域");
  }
}, Cesium.ScreenSpaceEventType.LEFT_CLICK);
```

---

## 13.9 性能优化建议

空间数学运算是 Cesium 应用的性能热点，以下建议可显著减少 GC 压力和计算开销：

1. **复用 result 对象**。Cesium 的数学类型采用"静态方法 + result 参数"模式，在循环外预分配可避免大量临时对象：
   ```typescript
   const scratch = new Cartesian3(); // 循环外
   for (const p of points) {
     Cartesian3.add(p, offset, scratch); // 复用
   }
   ```

2. **用 `distanceSquared` 替代 `distance`**。仅做大小比较时省去 `Math.sqrt`：
   ```typescript
   Cartesian3.distanceSquared(a, b) < 100 * 100; // 比 distance < 100 更快
   ```

3. **用 `Matrix4.inverseTransformation` 替代 `Matrix4.inverse`**。刚体变换（旋转+平移，无缩放）的逆运算更快更稳定。

4. **批量创建坐标**。优先使用 `fromDegreesArray` / `fromDegreesArrayHeights`，而非循环调用 `fromDegrees`。

5. **缓存模型矩阵**。静态位置的 `Transforms.eastNorthUpToFixedFrame` 只需调用一次。

6. **防范零向量归一化**。`Cartesian3.normalize` 对零向量会抛异常，先检查：
   ```typescript
   if (Cartesian3.magnitude(v) > CesiumMath.EPSILON7) {
     Cartesian3.normalize(v, result);
   }
   ```

7. **选对距离计算方式**。`Cartesian3.distance` 是弦长（穿过地球），`EllipsoidGeodesic.surfaceDistance` 是大圆弧长（沿地表）。

8. **浮点比较用 `equalsEpsilon`**。永远不要用 `===` 比较浮点数，`CesiumMath.EPSILON7` 是良好的默认精度。

---

## 知识点对照

| 本节内容 | cesiumjs-skills 对应 | 公众号参考 |
|:--------|:-------------------:|:---------:|
| Cartesian3 向量运算 | spatial-math | - |
| Cartographic 互转 | spatial-math | - |
| Matrix3/Matrix4 | spatial-math | - |
| Quaternion | spatial-math | - |
| Transforms 工厂方法 | spatial-math | - |
| HeadingPitchRoll | spatial-math | - |
| Ellipsoid / Geodesic / RhumbLine | spatial-math | - |
| BoundingSphere / OBB | spatial-math | - |
| Ray / Plane / IntersectionTests | spatial-math | - |
| SceneTransforms 坐标转换 | spatial-math | - |
| WebMercator / Geographic 投影 | spatial-math | - |
| CesiumMath 函数 | spatial-math | - |