---
name: anime
description: anime.js v4 轻量 JavaScript 动画引擎（68K stars）。CSS / SVG / DOM / JS Object 动画，含 timeline、draggable、scroll、easing 等模块。
metadata:
  type: skill
  version: "4.4.1"
  repo: https://github.com/juliangarnier/anime
  local_path: D:/Claude/tools/anime
  docs: https://animejs.com
---

# Anime.js v4 — JavaScript 动画引擎

## 触发词

"动画"、"anime"、"anime.js"、"加个动效"、"过渡动画"、"SVG 动画"、"滚动动画"、"拖拽"、"timeline"

## 本地路径

```
D:/Claude/tools/anime/
├── dist/           # 构建产物（bundles + modules）
├── src/            # 源码（19 个模块）
├── examples/       # 24 个官方示例
└── tests/          # 测试用例
```

## 快速使用

### CDN（最快）
```html
<script src="https://cdn.jsdelivr.net/npm/animejs@4.4.1/dist/bundles/anime.umd.min.js"></script>
```

### ESM（推荐）
```js
import { animate, timeline, draggable, engine, scope } from 'animejs';
```

## 核心 API

### animate() — 基础动画
```js
animate('.box', {
  x: 250,           // CSS transform
  rotate: '1turn',
  duration: 800,
  ease: 'inOutQuad',
  delay: stagger(50),  // 交错延迟
});
```

### timeline() — 时间线编排
```js
const tl = timeline({ defaults: { duration: 600 } });
tl.add('.circle', { scale: [0, 1], ease: 'outBounce' })
  .add('.circle', { x: 100 }, '-=200')  // 提前 200ms 开始
  .add('.text', { opacity: [0, 1] }, '+=100');
```

### draggable() — 拖拽
```js
draggable('.slider', {
  container: '.track',
  axis: 'x',
  snap: 10,
});
```

### scroll 驱动动画
```js
engine({ onscroll: (self) => {
  animate('.progress', { scaleX: self.progress });
}});
```

### scope() — 作用域隔离
```js
const myScope = scope();
myScope.animate('.card', { opacity: [0, 1] });
myScope.revert(); // 一键清理所有动画
```

## 关键模块

| 模块 | 导入路径 | 用途 |
|------|---------|------|
| timer | `animejs/timer` | 即时/延迟/间隔回调 |
| animation | `animejs/animation` | 单个动画实例 |
| timeline | `animejs/timeline` | 时间线编排 |
| animatable | `animejs/animatable` | CSS 过渡动画 |
| draggable | `animejs/draggable` | 拖拽交互 |
| scope | `animejs/scope` | 作用域管理 |
| engine | `animejs/engine` | requestAnimationFrame 引擎 |
| easings | `animejs/easings` | 缓动函数集 |
| svg | `animejs/svg` | SVG 属性动画 |
| text | `animejs/text` | 文字拆分动画 |
| waapi | `animejs/waapi` | Web Animations API 桥接 |

## 官方示例速查

```
D:/Claude/tools/anime/examples/
├── layered-css-transforms/      # CSS transform 分层
├── stagger/                     # 交错动画
├── svg-line-drawing/            # SVG 描边动画
├── svg-graph/                   # SVG 图表动画
├── draggable-playground/        # 拖拽游乐场
├── draggable-infinite-auto-carousel/  # 无限轮播
├── onscroll-responsive-scope/   # 滚动驱动
├── timeline-seamless-loop/      # 无缝循环时间线
├── text/                        # 文字动画
├── easings-visualizer/          # 缓动可视化
├── canvas-2d/                   # Canvas 2D 动画
├── clock-playback-controls/     # 播放控制
└── additive-creature/           # 叠加动画生物
```

## 工作流

1. 用户提出动画需求（"按钮 hover 放大"、"卡片入场交错"、"滚动视差"）
2. 查示例目录是否有相近参考
3. 写 anime.js 代码，默认 ESM 导入
4. 复杂编排用 `timeline()`，独立动画用 `animate()`
5. 需要清理时用 `scope()` 包一层

## 与 html-frontend 协作

当用户同时要求"某品牌风格 + 动画效果"时，与 [[html-frontend]] skill 协作：
1. html-frontend 负责页面结构、风格选型（71 个品牌 DESIGN.md 参考）、CSS 动画
2. 本 skill 负责需要 JS 驱动的复杂动效代码（timeline、SVG、拖拽、滚动）
3. 动画参数应呼应品牌调性：科技品牌偏快（200-400ms）、奢侈品牌偏慢且缓动柔和（600-1000ms）、SaaS 工具偏克制（无过度花哨动效）

## PPT 动效（配合 [[reveal.js]]）

用于 HTML 演示文稿时：
1. **slide 内元素动效** — anime 替代 reveal 内置的 fragment，实现更精细的入场/退场
2. **slide 切换** — 用 reveal.js 的 `slidechanged` 事件触发 anime 时间线
3. **章节过渡** — 配合 [[math-curve-loaders]] 的曲线 loader，在章节间做动画遮罩
4. **注意事项** — anime 创建的 DOM 动画需在 slide 容器内，切换 slide 时用 `scope().revert()` 清理

## 注意事项

- v4 是 ESM-first，UMD bundle 兼容旧用法
- `stagger()` 是 v4 内置的，不需要额外导入
- 文档在 https://animejs.com ，不是 README
- 本地示例用 `npm run open:examples` 在浏览器打开
