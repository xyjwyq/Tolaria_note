### 1、纹理图集 + UV 偏移选取的实现

我们做一个完整的 Three.js 示例：用 Canvas 生成一张包含 4 个小图标的大纹理，然后创建 4 个平面，每个平面通过修改 UV 偏移来显示不同图标，并最终合并为一个 Draw Call。

#### 步骤 1：用 Canvas 生成图集纹理

```javascript
function createAtlasTexture() {
  const canvas = document.createElement('canvas');
  canvas.width = 512;
  canvas.height = 512;
  const ctx = canvas.getContext('2d');

  // 填充背景色（便于区分）
  ctx.fillStyle = '#ffffff';
  ctx.fillRect(0, 0, 512, 512);

  const icons = [
    { text: 'A', color: 'red', x: 0, y: 0 },
    { text: 'B', color: 'green', x: 256, y: 0 },
    { text: 'C', color: 'blue', x: 0, y: 256 },
    { text: 'D', color: 'orange', x: 256, y: 256 }
  ];

  icons.forEach(icon => {
    ctx.fillStyle = icon.color;
    ctx.fillRect(icon.x, icon.y, 256, 256);
    ctx.fillStyle = '#000';
    ctx.font = '60px Arial';
    ctx.textAlign = 'center';
    ctx.fillText(icon.text, icon.x + 128, icon.y + 148);
  });

  const texture = new THREE.CanvasTexture(canvas);
  texture.needsUpdate = true;
  return texture;
}
```

#### 步骤 2：创建材质，共用此纹理

```javascript
const atlasTexture = createAtlasTexture();
const material = new THREE.MeshBasicMaterial({ map: atlasTexture });
```

#### 步骤 3：创建多个平面，每个平面设定自己的 UV 区域

图集中的 4 个图标，每个占据 256×256 的矩形，整图 512×512。UV 范围计算如下（注意 Three.js 的纹理 UV 原点在左下角，Canvas 原点在左上，因此 V 需要翻转）：

- 图标 A（左上）：U: 0.0 ~ 0.5， V: 0.5 ~ 1.0
- 图标 B（右上）：U: 0.5 ~ 1.0， V: 0.5 ~ 1.0
- 图标 C（左下）：U: 0.0 ~ 0.5， V: 0.0 ~ 0.5
- 图标 D（右下）：U: 0.5 ~ 1.0， V: 0.0 ~ 0.5

```javascript
function createIconPlane(u1, v1, u2, v2) {
  const geometry = new THREE.PlaneGeometry(1, 1);
  const uvAttribute = geometry.attributes.uv;

  // 四个顶点默认 UV：(0,0) (1,0) (0,1) (1,1)  顺序是左下、右下、左上、右上
  // 我们要把它们替换为对应子区域
  uvAttribute.setXY(0, u1, v1); // 左下
  uvAttribute.setXY(1, u2, v1); // 右下
  uvAttribute.setXY(2, u1, v2); // 左上
  uvAttribute.setXY(3, u2, v2); // 右上

  const mesh = new THREE.Mesh(geometry, material);
  return mesh;
}

// 生成四个平面，摆在不同位置
const planeA = createIconPlane(0.0, 0.5, 0.5, 1.0);
planeA.position.set(-1, 1, 0);
const planeB = createIconPlane(0.5, 0.5, 1.0, 1.0);
planeB.position.set(1, 1, 0);
const planeC = createIconPlane(0.0, 0.0, 0.5, 0.5);
planeC.position.set(-1, -1, 0);
const planeD = createIconPlane(0.5, 0.0, 1.0, 0.5);
planeD.position.set(1, -1, 0);

// 添加到场景
scene.add(planeA);
scene.add(planeB);
scene.add(planeC);
scene.add(planeD);
```

此时，场景中有 4 个 Mesh，4 次 Draw Call，但**纹理始终绑定同一张图集**，没有纹理切换，Draw Call 中断更少。

#### 步骤 4（可选）：合并几何体，实现真正的单次 Draw Call

如果想进一步把这 4 个平面合并成一次 Draw Call，可以这样做：

```javascript
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';

const geometries = [
  planeA.geometry.clone().applyMatrix4(planeA.matrixWorld),
  planeB.geometry.clone().applyMatrix4(planeB.matrixWorld),
  planeC.geometry.clone().applyMatrix4(planeC.matrixWorld),
  planeD.geometry.clone().applyMatrix4(planeD.matrixWorld)
];
const mergedGeometry = mergeGeometries(geometries, false);
const mergedMesh = new THREE.Mesh(mergedGeometry, material);
scene.add(mergedMesh);
// 移除原先的4个独立平面
scene.remove(planeA, planeB, planeC, planeD);
```

现在，**一个 Draw Call 画出了四个不同图标**，彻底消灭了 Draw Call 中断。

这个实现完整展示了纹理图集与 UV 偏移选取的核心技术。

### 2、`needsUpdate` 的默认状态与工作机制

**默认值是 `false`，并且它不是一个“自动检测变化”的开关，而是需要你手动设为 `true` 来触发重新编译的请求标志。**

具体机制：

- Three.js 的材质系统为了性能，**不会持续监视属性变化**。你修改了 `material.map`、`material.emissiveMap` 或添加了 `alphaMap` 等会影响着色器组合的属性后，**Three.js 内部并不知道变化了**。
- 你必须显式设置 `material.needsUpdate = true`。
- 在下一帧渲染时，`WebGLRenderer` 会检查该标志。若为 `true`，则根据当前材质所有激活的特性，**重新生成着色器代码、编译并链接程序**，然后将 `needsUpdate` 自动重置为 `false`。

**典型需要设置 `needsUpdate = true` 的场景：**

- 动态修改了 `material.map` 或启用了某个贴图（如 `material.alphaMap = texture`）。
- 改变了 `material.transparent`、`material.depthWrite`、`material.side` 等可能影响管线状态的属性。
- 某些属性改变后，Three.js 内部可能会自动设置（例如较新版本里修改 `map` 可能会通过 setter 自动标记），但安全且通用的做法依然是手动 `needsUpdate = true`。

**为什么默认是 `false`？**
因为大多数情况下，材质在初始化后就不需要更改了。如果默认是 `true`，渲染器会在每帧都认为“可能需要重新编译”，造成巨大的编译开销。所以这是一个按需手动激活的“脏标志”。















