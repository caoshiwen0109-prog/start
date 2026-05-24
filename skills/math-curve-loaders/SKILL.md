---
name: math-curve-loaders
description: 数学曲线驱动的 SVG 加载动画集（854 stars）。21 种曲线动画（玫瑰线/李萨如/心脏线/傅里叶等），零依赖，纯 HTML/CSS/JS。
metadata:
  type: skill
  version: "1.0"
  repo: https://github.com/Paidax01/math-curve-loaders
  local_path: D:/Claude/tools/math-curve-loaders
  demo: https://paidax01.github.io/math-curve-loaders/
---

# Math Curve Loaders — 数学曲线加载动画

## 触发词

"loading 动画"、"加载动画"、"loading spinner"、"曲线加载"、"数学动画"、"math curve"、"loader"

## 本地路径

```
D:/Claude/tools/math-curve-loaders/
├── index.html       # 画廊入口（中英双语）
├── style.css        # 布局 + 模态框样式
├── main.js          # 21 条曲线的参数方程 + 动画引擎
├── original.html    # 原始粒子拖尾 loader
├── original.css
└── original.js
```

## 21 种曲线动画

| # | 名称 | 数学基础 |
|---|------|---------|
| 1 | Original Thinking | 粒子拖尾 |
| 2 | Thinking Five | 五角星轨迹 |
| 3 | Thinking Nine | 九角星轨迹 |
| 4 | Rose Orbit | 玫瑰线轨道 |
| 5 | Rose Curve | 三瓣玫瑰线 r=cos(3θ) |
| 6 | Rose Two | 双瓣玫瑰线 |
| 7 | Rose Three | 多瓣玫瑰线 |
| 8 | Rose Four | 四瓣玫瑰线 |
| 9 | Lissajous Drift | 李萨如曲线 |
| 10 | Lemniscate Bloom | 双纽线 |
| 11 | Hypotrochoid Loop | 内旋轮线 |
| 12 | Three-Petal Spiral | 三瓣螺旋 |
| 13 | Four-Petal Spiral | 四瓣螺旋 |
| 14 | Five-Petal Spiral | 五瓣螺旋 |
| 15 | Six-Petal Spiral | 六瓣螺旋 |
| 16 | Butterfly Phase | 蝴蝶曲线 |
| 17 | Cardioid Glow | 心脏线 |
| 18 | Cardioid Heart | 心形曲线 |
| 19 | Heart Wave | 心形波 |
| 20 | Spiral Search | 螺线搜索 |
| 21 | Fourier Flow | 傅里叶级数路径 |

## 使用方式

### 预览全部
浏览器打开 `D:/Claude/tools/math-curve-loaders/index.html`，点击任意曲线查看公式 + 代码 + 全屏动画。

### 提取单个 loader
每个曲线在 `main.js` 中是一个独立对象，包含参数方程、渲染逻辑和 SVG 路径生成。可直接复制到项目中使用。

### 项目结构
- 零依赖，纯 vanilla JS + SVG
- 深色背景设计，适合暗色 UI
- 支持中英文切换

## 与 html-frontend / anime 协作

本 skill 提供数学曲线的**路径生成逻辑**（参数方程 → SVG path）。
- [[html-frontend]] → 页面主体结构和风格，本 skill 提供 loading 或过渡动画嵌入其中
- [[anime]] → 用 `anime()` 或 `timeline()` 驱动路径动画（描边绘制、对象沿路径运动等）

## PPT 过渡动效（配合 [[reveal.js]]）

用于 HTML 演示文稿时：
1. **章节过渡** — 在两个 section 之间插入 math-curve-loader 作为过渡动画
2. **loading 遮罩** — reveal.js slide 内容加载前显示曲线 loader
3. **页码指示器** — 用小尺寸曲线动画替代传统圆点进度
4. **实现方式** — 监听 reveal.js 的 `slidechanged` 事件，在章节边界触发曲线动画

## 注意事项

- 854 stars，不是 67k——如果你记混了那是 anime.js 的数据
- 这些 loader 是深色主题的，浅色背景需调整配色
- 曲线方程都在 `main.js` 中，参数化生成 SVG 路径
