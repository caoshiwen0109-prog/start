---
name: reveal.js
description: HTML 演示框架 reveal.js v6（71K stars）。嵌套 slide、Markdown、Auto-Animate、PDF 导出、演讲者模式、LaTeX、代码高亮。
metadata:
  type: skill
  version: "6.0.1"
  repo: https://github.com/hakimel/reveal.js
  local_path: D:/Claude/tools/reveal.js
  docs: https://revealjs.com
---

# reveal.js v6 — HTML 演示框架

## 触发词

"HTML PPT"、"网页 PPT"、"幻灯片"、"演示文稿"、"reveal"、"slide"、"演示"、"presentation"

## 本地路径

```
D:/Claude/tools/reveal.js/
├── dist/
│   ├── reveal.js / reveal.mjs    # 核心库（ESM / UMD）
│   ├── reveal.css                # 默认主题
│   └── theme/                    # 内置主题
├── plugin/
│   ├── markdown/                 # Markdown 写 slide
│   ├── highlight/                # 代码高亮
│   ├── math/                     # LaTeX 数学公式
│   ├── notes/                    # 演讲者备注
│   ├── zoom/                     # Alt+Click 缩放
│   └── search/                   # Ctrl+Shift+F 搜索
└── index.html / demo.html        # 示例
```

## 快速开始

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="reveal.js/dist/reveal.css">
  <link rel="stylesheet" href="reveal.js/dist/theme/black.css">
</head>
<body>
  <div class="reveal">
    <div class="slides">
      <section>Slide 1</section>
      <section>
        <section>垂直 Slide 2-1</section>
        <section>垂直 Slide 2-2</section>
      </section>
    </div>
  </div>
  <script type="module">
    import Reveal from './reveal.js/dist/reveal.mjs';
    import Markdown from './reveal.js/plugin/markdown/markdown.mjs';
    import Highlight from './reveal.js/plugin/highlight/highlight.mjs';

    let deck = new Reveal({
      plugins: [ Markdown, Highlight ]
    });
    deck.initialize();
  </script>
</body>
</html>
```

## 核心能力

| 特性 | 说明 |
|------|------|
| 嵌套 slide | 水平翻页 + 垂直深入，二维结构 |
| Auto-Animate | 同名元素在 slide 间自动过渡 |
| Markdown | `<section data-markdown>` 直接写 MD |
| PDF 导出 | URL 加 `?print-pdf` 然后浏览器打印 |
| 演讲者模式 | 按 `S` 打开，显示备注 + 计时 + 下一张预览 |
| Fragment | 逐条出现的列表项/元素 |
| Background | 颜色/图片/视频/iframe 背景，支持过渡 |
| 键盘快捷键 | 全键盘操作，详见 `?` 面板 |

## 与前端动画栈协作

reveal.js 是骨架，其他三个 skill 是血肉：

```
reveal.js              → 幻灯片结构 + 翻页
html-frontend      → 每个 slide 的配色/字体（替换主题）
anime.js               → slide 内元素的自定义动效（替代内置 fragment）
math-curve-loaders     → 章节过渡 / loading 遮罩
```

### 写作流程

1. **定风格** — 用 html-frontend 选品牌，替换 reveal.js 主题颜色
2. **写结构** — Markdown 或 HTML 写 slide 内容
3. **加动画** — reveal.js 的 Auto-Animate 处理 slide 切换，anime.js 处理元素级动效
4. **加过渡** — math-curve-loaders 做章节间的 loading 动画

### 示例：Apple 风格 PPT

参考 Apple DESIGN.md 配色 → 改 reveal.js 主题 → 用 SF Pro Display 字体 → 卡片用 anime `stagger()` 入场 → 章节切换先用 math-curve-loader 心脏线过渡

## 注意事项

- v6 默认 ESM，用 `import` 导入，不要用旧的 `<script src="reveal.js">`
- 主题 CSS 变量可以覆盖，配合 DESIGN.md 定制
- Auto-Animate 要求 slide 间有同名 `data-auto-animate` 属性
- CDN 版见 https://cdn.jsdelivr.net/npm/reveal.js@6.0.1/
