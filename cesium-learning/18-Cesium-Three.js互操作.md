# 18 - Cesium 与 Three.js 互操作

> 基于 CesiumJS v1.118，📌 标注 v1.140+ 变更
> 前置要求：已完成 02-环境搭建、07-渲染原语
> 关联章节：07-渲染原语（Primitive渲染）、09-自定义着色器（GLSL互通）

> 目标：掌握 Cesium 与 Three.js 的多种集成方案，每个示例均包含完整可运行的代码。
> 前置：按 [02-环境搭建.md](./02-环境搭建.md) 搭建好 Cesium 基础项目。

---

## 18.1 引言：为什么要结合

| 需求 | Cesium 独自 | Three.js 独自 | 结合 |
|------|------------|---------------|------|
| 三维地球/地形 | ✅ 原生 | ❌ 需手写 | Cesium |
| 粒子特效/自定义可视化 | ❌ 能力弱 | ✅ 灵活 | Three.js |
| 大屏数据渲染 | ❌ 不擅长 | ✅ 自由 | Three.js |
| 地理坐标/投影 | ✅ 全套 | ❌ 无 | Cesium |
| 自定义着色器 | ✅ CustomShader | ✅ ShaderMaterial | 语法互通 |

**核心理念：Cesium 管「地球 + 地理坐标」，Three.js 管「特效 + 可视化 + 额外渲染」。**

---

## 18.2 方式一：Overlay 叠加——独立 Three.js 场景

**适用场景**：UI 特效、侧边 3D 展示、无需贴地的 Three.js 内容。两个 canvas 各自渲染互不干扰。

### 完整示例

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body { width: 100%; height: 100%; overflow: hidden; }
    #cesiumContainer { position: relative; width: 100vw; height: 100vh; }
    #threeOverlay {
      position: absolute; top: 0; left: 0;
      width: 100%; height: 100%;
      pointer-events: none;
    }
    #threeOverlay canvas { pointer-events: auto; }
  </style>
</head>
<body>
  <div id="cesiumContainer">
    <div id="threeOverlay"></div>
  </div>
  <script type="module" src="./src/main.ts"></script>
</body>
</html>
```

```typescript
// src/main.ts
import * as Cesium from 'cesium'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import 'cesium/Build/Cesium/Widgets/widgets.css'

// ======================== 1. Cesium ========================
const viewer = new Cesium.Viewer('cesiumContainer', {
  animation: false, timeline: false,
  geocoder: false, homeButton: false, infoBox: false,
})
viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(116.4, 39.9, 800000),
})

// ======================== 2. Three.js ========================
const overlay = document.getElementById('threeOverlay')!
const w = overlay.clientWidth
const h = overlay.clientHeight

const threeScene = new THREE.Scene()
const threeCamera = new THREE.PerspectiveCamera(60, w / h, 0.1, 1000)
const threeRenderer = new THREE.WebGLRenderer({
  alpha: true, antialias: true,
})
threeRenderer.setSize(w, h)
threeRenderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
overlay.appendChild(threeRenderer.domElement)

const controls = new OrbitControls(threeCamera, threeRenderer.domElement)

// ======================== 3. Three.js 内容 ========================
const cube = new THREE.Mesh(
  new THREE.BoxGeometry(1, 1, 1),
  new THREE.MeshStandardMaterial({ color: 0xff6600, metalness: 0.3, roughness: 0.4 })
)
threeScene.add(cube)

const grid = new THREE.GridHelper(10, 10, 0x666666, 0x333333)
grid.position.y = -0.6
threeScene.add(grid)
threeScene.add(new THREE.DirectionalLight(0xffffff, 1))
threeScene.add(new THREE.AmbientLight(0x404040))

threeCamera.position.set(3, 2, 3)
threeCamera.lookAt(0, 0, 0)

// ======================== 4. 渲染循环 ========================
function animate() {
  requestAnimationFrame(animate)
  cube.rotation.x += 0.008
  cube.rotation.y += 0.012
  controls.update()
  threeRenderer.render(threeScene, threeCamera)
}
animate()

// ======================== 5. 同步 Resize ========================
window.addEventListener('resize', () => {
  const nw = overlay.clientWidth
  const nh = overlay.clientHeight
  threeCamera.aspect = nw / nh
  threeCamera.updateProjectionMatrix()
  threeRenderer.setSize(nw, nh)
  viewer.resize?.()
})
```

---

## 18.3 方式二：经纬度 → 屏幕坐标同步（Three.js 跟随地理点）

**适用场景**：在 Cesium 地球的某些地点上，用 Three.js 做动态标记/精灵/粒子特效。

**核心**：通过 `Cesium.SceneTransforms.wgs84ToWindowCoordinates` 把经纬度转成屏幕坐标，再同步到 Three.js 物体的位置。

### 完整示例

```html
<!-- index.html — 同方式一 -->
```

```typescript
// src/main.ts
import * as Cesium from 'cesium'
import * as THREE from 'three'
import 'cesium/Build/Cesium/Widgets/widgets.css'

// ======================== Cesium ========================
const viewer = new Cesium.Viewer('cesiumContainer', {
  animation: false, timeline: false,
  geocoder: false, homeButton: false, infoBox: false,
})
viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(116.4, 39.9, 300000),
})

// ======================== Three.js Overlay（正交相机）=================
const overlay = document.getElementById('threeOverlay')!
const w = overlay.clientWidth
const h = overlay.clientHeight

const scene = new THREE.Scene()
// 正交相机：坐标系与屏幕像素对齐
const camera = new THREE.OrthographicCamera(-w / 2, w / 2, h / 2, -h / 2, 0.1, 1000)
camera.position.z = 500

const renderer = new THREE.WebGLRenderer({ alpha: true })
renderer.setSize(w, h)
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
overlay.appendChild(renderer.domElement)

// ======================== 定义几个地理标记点 ========================
interface MarkerDef {
  lon: number; lat: number; color: number; size: number
}
const markers: MarkerDef[] = [
  { lon: 116.4,  lat: 39.9,  color: 0xff3366, size: 30 },   // 北京
  { lon: 121.47, lat: 31.23, color: 0x33ff66, size: 30 },   // 上海
  { lon: 113.27, lat: 23.13, color: 0x3366ff, size: 30 },   // 广州
  { lon: 104.07, lat: 30.67, color: 0xffcc33, size: 30 },   // 成都
]

// 创建 Three.js Sprite 作为标记
const sprites: THREE.Sprite[] = markers.map(m => {
  const canvas = document.createElement('canvas')
  canvas.width = 64; canvas.height = 64
  const ctx = canvas.getContext('2d')!
  ctx.beginPath()
  ctx.arc(32, 32, m.size / 2, 0, 2 * Math.PI)
  ctx.fillStyle = `#${m.color.toString(16).padStart(6, '0')}`
  ctx.fill()
  ctx.strokeStyle = '#ffffff'
  ctx.lineWidth = 3
  ctx.stroke()

  const texture = new THREE.CanvasTexture(canvas)
  const mat = new THREE.SpriteMaterial({ map: texture, transparent: true, depthTest: false })
  const sprite = new THREE.Sprite(mat)
  sprite.scale.set(60, 60, 1)
  scene.add(sprite)
  return sprite
})

// ======================== 坐标转换工具 ========================
function geoToScreen(viewer: Cesium.Viewer, lon: number, lat: number): THREE.Vector2 | null {
  const pos = Cesium.Cartesian3.fromDegrees(lon, lat, 0)
  const screenPos = new Cesium.Cartesian2()
  const result = Cesium.SceneTransforms.wgs84ToWindowCoordinates(viewer.scene, pos, screenPos)
  if (!result) return null
  // 转换成 OrthographicCamera 坐标系：原点在中心
  return new THREE.Vector2(result.x - w / 2, -(result.y - h / 2))
}

// ======================== 渲染循环：每帧更新位置 ========================
function animate() {
  requestAnimationFrame(animate)

  markers.forEach((m, i) => {
    const screenPos = geoToScreen(viewer, m.lon, m.lat)
    if (screenPos) {
      sprites[i].position.set(screenPos.x, screenPos.y, 0)
      sprites[i].visible = true
    } else {
      sprites[i].visible = false  // 点在背面时隐藏
    }
  })

  renderer.render(scene, camera)
}
animate()

window.addEventListener('resize', () => {
  const nw = overlay.clientWidth
  const nh = overlay.clientHeight
  camera.left = -nw / 2; camera.right = nw / 2
  camera.top = nh / 2; camera.bottom = -nh / 2
  camera.updateProjectionMatrix()
  renderer.setSize(nw, nh)
})
```

---

## 18.4 方式三：Three.js 粒子云 + Cesium 3D Tiles

**适用场景**：在 3D Tiles 模型（建筑/地形）上加粒子特效，如热力图粒子、建筑发光粒子、天气特效（雨雪）。

### 完整示例：粒子标记建筑物

```typescript
// src/main.ts
import * as Cesium from 'cesium'
import * as THREE from 'three'
import 'cesium/Build/Cesium/Widgets/widgets.css'

// ======================== 1. Cesium + 3D Tiles ========================
const viewer = new Cesium.Viewer('cesiumContainer', {
  animation: false, timeline: false, geocoder: false,
  homeButton: false, infoBox: false,
})

// 加载 3D Tiles 建筑（使用 Cesium Ion 默认建筑）
Cesium.createOsmBuildingsAsync().then(tileset => {
  viewer.scene.primitives.add(tileset)
})

// 飞到巴黎
viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(2.35, 48.86, 2000),
})

// ======================== 2. Three.js Overlay ========================
const overlay = document.getElementById('threeOverlay')!
const w = overlay.clientWidth
const h = overlay.clientHeight

const scene = new THREE.Scene()
const camera = new THREE.OrthographicCamera(-w / 2, w / 2, h / 2, -h / 2, 0.1, 1000)
camera.position.z = 500

const renderer = new THREE.WebGLRenderer({ alpha: true })
renderer.setSize(w, h)
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
overlay.appendChild(renderer.domElement)

// ======================== 3. 粒子系统 ========================
const PARTICLE_COUNT = 2000
const positions = new Float32Array(PARTICLE_COUNT * 3)
const colors = new Float32Array(PARTICLE_COUNT * 3)

// 定义一些建筑坐标（巴黎附近）
const buildingPositions = [
  { lon: 2.35, lat: 48.86 }, { lon: 2.34, lat: 48.87 },
  { lon: 2.36, lat: 48.85 }, { lon: 2.33, lat: 48.86 },
  { lon: 2.35, lat: 48.85 }, { lon: 2.37, lat: 48.86 },
  { lon: 2.34, lat: 48.84 }, { lon: 2.36, lat: 48.87 },
]

// 在建筑周围随机散布粒子
for (let i = 0; i < PARTICLE_COUNT; i++) {
  const building = buildingPositions[Math.floor(Math.random() * buildingPositions.length)]
  const screenPos = Cesium.SceneTransforms.wgs84ToWindowCoordinates(
    viewer.scene,
    Cesium.Cartesian3.fromDegrees(
      building.lon + (Math.random() - 0.5) * 0.01,
      building.lat + (Math.random() - 0.5) * 0.01,
      Math.random() * 200
    )
  )
  if (screenPos) {
    positions[i * 3] = screenPos.x - w / 2
    positions[i * 3 + 1] = -(screenPos.y - h / 2)
  } else {
    positions[i * 3] = (Math.random() - 0.5) * w
    positions[i * 3 + 1] = (Math.random() - 0.5) * h
  }
  positions[i * 3 + 2] = 0

  // 随机颜色（暖色系）
  colors[i * 3] = 0.8 + Math.random() * 0.2
  colors[i * 3 + 1] = 0.2 + Math.random() * 0.3
  colors[i * 3 + 2] = 0.1 + Math.random() * 0.2
}

const geometry = new THREE.BufferGeometry()
geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3))

const points = new THREE.Points(
  geometry,
  new THREE.PointsMaterial({
    size: 4,
    vertexColors: true,
    transparent: true,
    opacity: 0.8,
    blending: THREE.AdditiveBlending,
    depthTest: false,
  })
)
scene.add(points)

// ======================== 4. 粒子动画 ========================
const velocities = Array.from({ length: PARTICLE_COUNT }, () => ({
  x: (Math.random() - 0.5) * 0.5,
  y: (Math.random() - 0.5) * 0.5,
}))

function animate() {
  requestAnimationFrame(animate)

  const pos = points.geometry.attributes.position.array as Float32Array
  for (let i = 0; i < PARTICLE_COUNT; i++) {
    pos[i * 3] += velocities[i].x
    pos[i * 3 + 1] += velocities[i].y

    // 边界回弹
    if (Math.abs(pos[i * 3]) > w / 2) velocities[i].x *= -1
    if (Math.abs(pos[i * 3 + 1]) > h / 2) velocities[i].y *= -1
  }
  points.geometry.attributes.position.needsUpdate = true

  renderer.render(scene, camera)
}
animate()

window.addEventListener('resize', () => {
  const nw = overlay.clientWidth
  const nh = overlay.clientHeight
  camera.left = -nw / 2; camera.right = nw / 2
  camera.top = nh / 2; camera.bottom = -nh / 2
  camera.updateProjectionMatrix()
  renderer.setSize(nw, nh)
})
```

---

## 18.5 方式四：Cesium CustomShader + 着色器互操作

**适用场景**：在 3D Tiles 模型上做自定义着色，Three.js 的 ShaderMaterial 代码可以迁移到 Cesium。

### 18.5.1 GLSL 语法对照表

| Three.js ShaderMaterial | Cesium CustomShader | 说明 |
|------------------------|-------------------|------|
| `uniform float uVal;` | `uniform float uVal;` | 语法完全一致 |
| `varying vec2 vUv;` | 自动注入 `fsInput.attributes.texCoord_0` | Cesium 自动传变量 |
| `gl_Position` | 不需要手动设置 | Cesium 自动计算 |
| `gl_FragColor = ...` | `material.diffuse = ...` | Cesium 用 `czm_modelMaterial` |
| `position` | `fsInput.attributes.positionMC` | 模型坐标 |
| `normal` | `fsInput.attributes.normalMC` | 法线 |
| `czm_frameNumber` | 内置 uniform | 帧计数器 |

### 18.5.2 完整示例：3D Tiles 建筑着色

```typescript
// src/main.ts
import * as Cesium from 'cesium'
import 'cesium/Build/Cesium/Widgets/widgets.css'

const viewer = new Cesium.Viewer('cesiumContainer', {
  animation: false, timeline: false,
  geocoder: false, homeButton: false, infoBox: false,
})

// 加载建筑 tileset 并应用着色
Cesium.createOsmBuildingsAsync().then(tileset => {
  tileset.customShader = new Cesium.CustomShader({
    uniforms: {
      u_rimPower: { value: 2.0, type: Cesium.UniformType.FLOAT },
      u_rimColor: { value: new Cesium.Color(1.0, 0.6, 0.2, 1.0), type: Cesium.UniformType.VEC3 },
      u_time: { value: 0.0, type: Cesium.UniformType.FLOAT },
    },
    fragmentShaderText: `
      // Three.js 风格的 RimLight 着色
      void fragmentMain(FragmentInput fsInput, inout czm_modelMaterial material) {
        // 1. 建筑高度着色（越高越亮）
        float height = fsInput.attributes.positionMC.z;
        float normalizeHeight = clamp(height / 200.0, 0.0, 1.0);
        material.diffuse = mix(vec3(0.2, 0.2, 0.8), vec3(0.8, 0.2, 0.2), normalizeHeight);

        // 2. 边缘光（Rim Light — Three.js 常用技巧）
        vec3 normalEC = normalize(fsInput.attributes.normalEC);
        vec3 positionToEye = -normalize(fsInput.attributes.positionEC);
        float rim = 1.0 - max(0.0, dot(normalEC, positionToEye));
        rim = pow(rim, u_rimPower);
        material.emissive = u_rimColor * rim * 0.3;

        // 3. 呼吸光效
        float breathe = 0.5 + 0.5 * sin(u_time * 0.5 + height * 0.1);
        material.diffuse *= (1.0 + breathe * 0.3);
      }
    `,
    vertexShaderText: `
      void vertexMain(VertexInput vsInput, inout czm_modelVertexOutput vsOutput) {
        // 可选的顶点变形
        // 示例：让建筑轻微摆动（类似 Three.js 顶点动画）
      }
    `,
  })

  viewer.scene.primitives.add(tileset)
})

// 逐帧更新 uniform——替代 Three.js 的 requestAnimationFrame
viewer.scene.postUpdate.addEventListener(() => {
  const uniforms = tileset?.customShader?.uniforms
  if (uniforms) {
    uniforms.u_time.value = (uniforms.u_time.value as number) + 0.016
  }
})

viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(116.4, 39.9, 1500),
})
```

### 18.5.3 Three.js ShaderMaterial → Cesium CustomShader 迁移示例

```typescript
// Three.js 版的 ShaderMaterial（原始 GLSL）
const threeShader = new THREE.ShaderMaterial({
  uniforms: { uColor: { value: new THREE.Color(0xff0000) } },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * position;
    }
  `,
  fragmentShader: `
    uniform vec3 uColor;
    varying vec2 vUv;
    void main() {
      gl_FragColor = vec4(uColor * vUv.y, 1.0);
    }
  `,
})
```

```glsl
// 迁移到 Cesium CustomShader.fragmentShaderText
uniform vec3 uColor;

void fragmentMain(FragmentInput fsInput, inout czm_modelMaterial material) {
  // Cesium 自动提供 texCoord_0（相当于 Three.js 的 uv varying）
  vec2 vUv = fsInput.attributes.texCoord_0;
  // three.js 中的 uColor × vUv.y
  // Cesium 中 material.diffuse = gl_FragColor.rgb
  material.diffuse = uColor * vUv.y;
}
```

**迁移要点**:
1. `gl_FragColor = vec4(r,g,b,a)` → `material.diffuse = vec3(r,g,b)` + `material.alpha = a`
2. `projectionMatrix * modelViewMatrix * position` → 不需要，Cesium 自动算
3. `varying` → 使用 `fsInput.attributes` 前缀
4. `uniforms` 不变，但在 Cesium 用 `CustomShader.uniforms`  API 定义

---

## 18.6 方式五：Three.js 天空盒/雾效补充 Cesium

**适用场景**：Cesium 的默认 skyAtmosphere 不能满足需求，用 Three.js 做自定义天空盒或远景雾。

```typescript
// 在 waypoint 同步的基础上，把 Three.js 的 fog 叠加到 Cesium

// Cesium 关闭大气（可选）
viewer.scene.skyAtmosphere.show = false

// Three.js 创建渐变天空
const skyGeo = new THREE.SphereGeometry(500, 32, 32)
const skyMat = new THREE.ShaderMaterial({
  side: THREE.BackSide,
  uniforms: {
    uTopColor: { value: new THREE.Color(0x0077ff) },
    uBottomColor: { value: new THREE.Color(0xffffff) },
    uOffset: { value: 20 },
    uExponent: { value: 0.6 },
  },
  vertexShader: `
    varying vec3 vWorldPosition;
    void main() {
      vec4 worldPos = modelMatrix * vec4(position, 1.0);
      vWorldPosition = worldPos.xyz;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform vec3 uTopColor;
    uniform vec3 uBottomColor;
    uniform float uOffset;
    uniform float uExponent;
    varying vec3 vWorldPosition;
    void main() {
      float h = normalize(vWorldPosition + uOffset).y;
      gl_FragColor = vec4(mix(uBottomColor, uTopColor, max(pow(max(h, 0.0), uExponent), 0.0)), 1.0);
    }
  `,
})
const skyMesh = new THREE.Mesh(skyGeo, skyMat)
// 添加到 Three.js scene（Overlay 方式）
```

---

## 18.7 方式六：共享 RenderLoop 的性能优化

当你的 Three.js 场景很重（大量粒子/Shader/后处理）时，不要让 Cesium 和 Three.js 各自独立 requestAnimationFrame。更好的方式是用 Cesium 的 tick 驱动：

```typescript
// ✅ 正确：只用一个事件源
// 方案 A：使用 clock.onTick（推荐，确保每帧都触发）
viewer.clock.onTick.addEventListener(() => {
  // 更新 Three.js
  particles.update()
  threeRenderer.render(threeScene, threeCamera)
})

// ⚠️ 不要同时用 scene.postRender 也渲染 Three.js
// 否则 Three.js 场景每帧渲染两次

// 方案 B：使用 scene.postRender（在 Cesium 渲染完成后执行）
// viewer.scene.postRender.addEventListener(() => {
//   threeRenderer.render(threeScene, threeCamera)
// })
```

**性能优化 checklist**:
- ✅ 限制 `devicePixelRatio`：`Math.min(window.devicePixelRatio, 2)`
- ✅ Three.js 粒子用 `BufferGeometry` + `Points`，不用 `Sprite`
- ✅ 不在 Cesium postUpdate 里做 `wgs84ToWindowCoordinates`（每帧卡），用 `requestAnimationFrame` 或降低更新频率
- ✅ 不需要更新时暂停 Three.js render：`isVisible && renderer.render()`

---

## 18.8 综合示例：大屏飞行粒子航线图

> 结合方式一 + 方式二 + 粒子 + 3D Tiles 着色，构成一个完整的大屏 demo。

```typescript
// src/main.ts
import * as Cesium from 'cesium'
import * as THREE from 'three'
import 'cesium/Build/Cesium/Widgets/widgets.css'

// Cesium Viewer
const viewer = new Cesium.Viewer('cesiumContainer', {
  animation: false, timeline: false,
  geocoder: false, homeButton: false, infoBox: false,
})
viewer.camera.flyTo({
  destination: Cesium.Cartesian3.fromDegrees(110, 35, 5000000),
})

// Three.js Overlay
const overlay = document.getElementById('threeOverlay')!
const w = overlay.clientWidth, h = overlay.clientHeight
const scene = new THREE.Scene()
const camera = new THREE.OrthographicCamera(-w/2, w/2, h/2, -h/2, 0.1, 1000)
camera.position.z = 500

const renderer = new THREE.WebGLRenderer({ alpha: true })
renderer.setSize(w, h)
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
overlay.appendChild(renderer.domElement)

// ==================== 定义城市航线 ====================
const cities = [
  { lon: 116.4, lat: 39.9, name: '北京' },
  { lon: 121.47, lat: 31.23, name: '上海' },
  { lon: 113.27, lat: 23.13, name: '广州' },
  { lon: 104.07, lat: 30.67, name: '成都' },
  { lon: 114.06, lat: 22.54, name: '深圳' },
  { lon: 120.16, lat: 30.23, name: '杭州' },
]

// 生成航线对（北京与其他所有城市的连线）
const routePairs: [typeof cities[0], typeof cities[0]][] = cities.slice(1).map(c => [cities[0], c])

// ==================== 飞行粒子 ====================
type FlyingParticle = {
  from: typeof cities[0]; to: typeof cities[0]
  progress: number; speed: number
  screenX: number; screenY: number
  mesh: THREE.Mesh
}

const flyingParticles: FlyingParticle[] = []

// 创建一个发光小点 Mesh
const dotGeo = new THREE.CircleGeometry(4, 8)
const dotMat = new THREE.MeshBasicMaterial({ color: 0x00ffcc, transparent: true, depthTest: false })

routePairs.forEach(pair => {
  // 每条航线 5 个飞行粒子
  for (let i = 0; i < 5; i++) {
    const mesh = new THREE.Mesh(dotGeo.clone(), dotMat.clone())
    mesh.visible = false
    scene.add(mesh)

    flyingParticles.push({
      from: pair[0], to: pair[1],
      progress: Math.random(),
      speed: 0.002 + Math.random() * 0.003,
      screenX: w / 2, screenY: h / 2,
      mesh,
    })
  }
})

// ==================== 城市 Sprite 标记 ====================
const citySprites: THREE.Sprite[] = cities.map(city => {
  const canvas = document.createElement('canvas')
  canvas.width = 128; canvas.height = 64
  const ctx = canvas.getContext('2d')!
  ctx.fillStyle = '#00ffcc'
  ctx.font = 'bold 24px Arial'
  ctx.textAlign = 'center'
  ctx.fillText(city.name, 64, 30)
  ctx.fillStyle = '#ffffff'
  ctx.font = '16px Arial'
  ctx.fillText('●', 64, 55)

  const tex = new THREE.CanvasTexture(canvas)
  const mat = new THREE.SpriteMaterial({ map: tex, transparent: true, depthTest: false, opacity: 0.9 })
  const sprite = new THREE.Sprite(mat)
  sprite.scale.set(100, 50, 1)
  scene.add(sprite)
  return sprite
})

// ==================== 坐标转换 ===================
function toScreen(lon: number, lat: number, h?: number): THREE.Vector2 | null {
  const pos = Cesium.Cartesian3.fromDegrees(lon, lat, h ?? 0)
  const sp = new Cesium.Cartesian2()
  const result = Cesium.SceneTransforms.wgs84ToWindowCoordinates(viewer.scene, pos, sp)
  return result ? new THREE.Vector2(sp.x - w/2, -(sp.y - h/2)) : null
}

// ==================== 更新 Sprite 位置 ====================
function updateSpritePositions() {
  cities.forEach((city, i) => {
    const s = toScreen(city.lon, city.lat)
    if (s) {
      citySprites[i].position.set(s.x, s.y, 0)
      citySprites[i].visible = true
    } else {
      citySprites[i].visible = false
    }
  })
}

// ==================== 更新飞行粒子 ====================
function updateFlyingParticles() {
  flyingParticles.forEach(p => {
    p.progress += p.speed
    if (p.progress >= 1) {
      p.progress = 0
      // 反向飞行
      ;[p.from, p.to] = [p.to, p.from]
    }

    // 线性插值经纬度
    const lon = p.from.lon + (p.to.lon - p.from.lon) * p.progress
    const lat = p.from.lat + (p.to.lat - p.from.lat) * p.progress
    // 高度抛物线
    const height = Math.sin(p.progress * Math.PI) * 300000  // 300km 最高

    const s = toScreen(lon, lat, height)
    if (s) {
      p.mesh.position.set(s.x, s.y, 0)
      p.mesh.visible = true
      p.mesh.material.opacity = 0.6 + 0.4 * Math.sin(p.progress * Math.PI)
    } else {
      p.mesh.visible = false
    }
  })
}

// ==================== 渲染循环 ====================
let lastUpdate = 0
function animate() {
  requestAnimationFrame(animate)
  updateSpritePositions()
  updateFlyingParticles()
  renderer.render(scene, camera)
}
animate()

window.addEventListener('resize', () => {
  const nw = overlay.clientWidth, nh = overlay.clientHeight
  camera.left = -nw/2; camera.right = nw/2
  camera.top = nh/2; camera.bottom = -nh/2
  camera.updateProjectionMatrix()
  renderer.setSize(nw, nh)
})
```

---

## 18.9 工程配置与注意事项

```bash
# 确保安装了 three
npm install three
# 如需使用 OrbitControls 等扩展
npm install @types/three -D
```

```typescript
// tsconfig.json 补充
{
  "compilerOptions": {
    "skipLibCheck": true,
    "moduleResolution": "bundler"
  }
}
```

| 问题 | 方案 |
|------|------|
| Three.js 覆盖了 Cesium 的点击 | `.cesium-container canvas { pointer-events: none !important; }` |
| 屏幕坐标闪烁 | 使用 `Math.round()` 对齐像素 |
| 性能卡顿 | 减少 `wgs84ToWindowCoordinates` 调用频率，改为每 N 帧更新一次 |
| 粒子太多 | 使用 `THREE.Points` + `BufferGeometry` 代替多个 Sprite |

---

## 18.10 总结

| 方式 | 复杂度 | 地理对齐 | 性能 | 推荐用途 |
|------|--------|----------|------|---------|
| 方式一：Overlay | ⭐ 低 | ❌ 无 | ✅ 高 | UI 特效、独立 3D |
| 方式二：坐标同步 | ⭐⭐ 中 | ✅ 有 | ✅ 高 | 标记跟随、动态精灵 |
| 方式三：粒子云 | ⭐⭐⭐ 中 | ✅ 有 | ⚠️ 中 | 粒子特效、热力图 |
| 方式四：CustomShader | ⭐⭐⭐ 中 | ✅ 原生 | ✅ 高 | 模型着色、Three.js GLSL 迁移 |
| 方式五：天空盒 | ⭐⭐ 中 | ❌ 视觉 | ✅ 高 | 替换天空 |
| 方式六：共享循环 | ⭐ 低 | — | 🚀 最佳 | 所有场景 |

> 💡 **生产建议**：大部分场景用「方式一 + 方式二」组合就能覆盖 80% 的需求。
> Three.js 做 UI 层特效，Cesium 做地理层渲染，各司其职。
> 需要 3D Tiles 着色时才用方式四。不要强行做 SceneFusion 级别的融合。
