# Corn · 玉米果穗三维在线考种系统

基于 **Three.js** 的网页端三维展示与测量工具：在浏览器里加载玉米果穗的 OBJ/MTL 模型，支持轨道控制、多视角切换、明暗主题切换，并基于包围盒计算果穗的长、宽、高（单位 mm）。纯静态前端，无需后端。

## ✨ 功能

- **三维模型加载**：`OBJLoader + MTLLoader` 加载 `clipped1.obj` 及其材质 `clipped1.mtl`，带加载进度百分比提示。
- **自动取景**：按模型包围盒计算相机距离与裁剪面，打开即可看到完整模型。
- **尺寸计算**：读取包围盒三个方向尺寸，按系数 `× 20` 换算为毫米，在页面显示「长 / 宽 / 高」。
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
│   ├── three.js          # Three.js 库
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
└── .vscode/launch.json   # Edge 调试配置
```

## 🚀 运行

`OBJLoader` 通过 XHR 请求模型与材质文件，需要通过 HTTP 访问页面（不要直接用 `file://` 打开）：

```bash
# 在仓库根目录执行
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

也可以用 VS Code 的 Live Server 插件打开 `index.html`。

### 更换模型

1. 将新的 `.obj` / `.mtl` 放到仓库根目录（材质贴图路径需与 `.mtl` 中的引用一致）。
2. 修改 `js/main.js` 顶部的 `var mtlURL = 'clipped1.mtl';`（`objURL` 由 `mtlURL.replace(/mtl/, "obj")` 自动推导，因此文件名主体要保持一致，如 `foo.mtl` ↔ `foo.obj`）。
3. 新模型比例不同时，按需调整尺寸换算系数（当前为 `× 20`）以及 `cameraArea()` 中的取景参数。
