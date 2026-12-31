# Corn · 玉米果穗三维在线考种系统

基于 **Three.js** 的网页端三维展示与简易测量工具：在浏览器里加载玉米果穗的 OBJ/MTL 模型，支持轨道控制、多视角切换、明暗主题切换，并基于包围盒粗略估算果穗的长、宽、高（单位 mm）。纯静态前端，无需后端。

## ✨ 功能

- **三维模型加载**：`OBJLoader + MTLLoader` 加载 `clipped1.obj` 及其材质 `clipped1.mtl`，带加载进度百分比提示。
- **自动取景**：按模型包围盒计算相机距离与裁剪面，打开即可看到完整模型。
- **尺寸估算**：读取包围盒三个方向尺寸，按系数 `× 20` 换算为毫米，在页面显示「长 / 宽 / 高」。
- **自由观察**：鼠标拖拽旋转、滚轮缩放、右键平移（`OrbitControls`）。
- **视角预设**：左侧面板提供 `Reset`（复位）、`Back / Front`、`Left / Right`、`Top / Down` 六个方向切换。
- **辅助功能**：
  - `Start Rotation` / `Stop Rotation`：自动旋转开关
  - `Add Coordinate` / `Del Coordinate`：显示 / 隐藏坐标轴
  - 右上角按钮：全屏切换
  - 顶部下拉框：`Light mode` / `Dark mode` 背景切换

## 📁 项目结构

```
Corn/
├── index.html            # 页面入口，按顺序引入 three.js、控制器、加载器与 main.js
├── css/style.css         # 布局与按钮样式（#three 固定 1000×800）
├── js/
│   ├── main.js           # 全部业务逻辑：场景、相机、模型加载、交互与尺寸计算
│   ├── three.js          # Three.js 库（旧版本）
│   ├── OrbitControls.js
│   ├── OBJLoader.js
│   ├── OBJMTLLoader.js
│   ├── dat.gui.min.js
│   ├── jquery-2.0.3.min.js
│   └── stats.min.js
├── clipped1.obj          # 玉米果穗三维模型
├── clipped1.mtl          # 模型材质
├── Model_0.jpg           # 模型贴图
├── img/                  # 全屏按钮图标（amplification.png / narrow.png）
└── .vscode/launch.json   # 作者本地 Edge 调试配置（含本机绝对路径）
```

## 🚀 运行

由于 `OBJLoader` 通过 XHR 请求模型与材质文件，**不能直接双击 `index.html`（file://）打开**，需要起一个静态服务器：

```bash
# 在仓库根目录执行
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

或者用 VS Code 的 Live Server 插件打开 `index.html`。

### 更换模型

1. 将新的 `.obj` / `.mtl` 放到仓库根目录（材质贴图路径需与 `.mtl` 中的引用一致）。
2. 修改 `js/main.js` 顶部的 `var mtlURL = 'clipped1.mtl';`（`objURL` 会由 `mtlURL.replace(/mtl/, "obj")` 自动推导，因此文件名主体要保持一致，如 `foo.mtl` ↔ `foo.obj`）。
3. 若新模型比例不同，需要重新标定尺寸换算系数（当前为 `× 20`）以及 `cameraArea()` 中的取景参数。

## ⚠️ 已知问题与局限

1. **考种指标尚未真正实现**：源码顶部 TODO 列出了「果穗直径、籽粒面积、体积测量」等目标，目前只实现了**包围盒长宽高估算**，没有籽粒分割、穗粗/秃尖等真正考种需要的测量功能。
2. **换算系数写死**：`× 20 mm` 是针对当前示例模型标定的经验系数，更换模型或缩放后结果不再准确。
3. **Three.js 版本较旧**：使用了已废弃的 `THREE.AxisHelper` 等旧 API，升级新版 Three.js 需要改写加载器与辅助对象。
4. **界面与布局硬编码**：`#three` 固定 1000×800、按钮位置绝对定位、文字为英文，未做响应式适配。
5. **零散配置**：`.vscode/launch.json` 指向作者本机路径 `f:\Code\threejs\index.html`，需要自行修改或删除。

## 🧭 可以继续做的

- [ ] 实现交互式测量：鼠标拾取两点/多点，测量直径、周长、籽粒面积与体积
- [ ] 升级 Three.js 并使用 `GLTFLoader`（体积更小、加载更快）
- [ ] 支持上传本地模型文件（OBJ/PLY/GLTF）与多模型对比
- [ ] 界面响应式与中文化，导出测量结果（JSON/CSV）
- [ ] 接入真实考种数据与批量处理流程
