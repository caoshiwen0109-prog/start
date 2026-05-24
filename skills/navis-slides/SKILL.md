---
name: navis-slides
description: 曹释文专属 HTML 演示文稿生成器。融合 reveal.js + anime.js + math-curve-loaders + html-frontend，参考 frontend-slides 工作流与 guizang-ppt-skill 杂志排版体系。面向商业竞赛、课题展示、学术汇报场景。
metadata:
  type: skill
  version: "1.0"
  author: 曹释文
  based_on:
    - frontend-slides (zarazhangrui/frontend-slides)
    - guizang-ppt-skill (op7418/guizang-ppt-skill)
  requires:
    - reveal.js
    - anime.js
    - math-curve-loaders
    - html-frontend
---

# Navis Slides — 曹释文专属 PPT 生成器

> navis = 拉丁语"船"，契合航海专业身份。

## 设计哲学

1. **先结构后视觉** — 内容大纲不过关不动 CSS
2. **杂志级排版** — 借鉴 guizang 的 chrome/foot 元数据系统 + 亮暗页节奏
3. **数学曲线转场** — math-curve-loaders 做章节过渡动画
4. **anime.js 时间线** — 页内元素用 timeline 编排入场序列
5. **品牌色驱动** — html-frontend 提供色彩规范（71 品牌 DESIGN.md）
6. **零外部依赖** — 所有库本地化，不依赖 CDN/Google Fonts

---

## 可用资源

| 资源 | 路径 | 用途 |
|------|------|------|
| reveal.js v6 | `D:/Claude/tools/reveal.js/dist/` | 幻灯片引擎（fade/zoom 过渡） |
| anime.js v4.4.1 | `D:/Claude/tools/anime/dist/bundles/anime.umd.min.js` | 页内动效（timeline/stagger/counter） |
| math-curve-loaders | `D:/Claude/tools/math-curve-loaders/main.js` | 21 种数学曲线（转场遮罩/背景装饰） |
| html-frontend | `D:/Claude/.claude/skills/html-frontend/references/design-systems/design-md/` | 71 品牌设计规范（配色/字体/间距） |
| Stripe DESIGN.md | `D:/Claude/.claude/skills/html-frontend/references/design-systems/design-md/stripe/DESIGN.md` | 默认设计参考（卡片/按钮/间距系统） |

---

## Phase 0: 模式判断

| 模式 | 触发条件 | 流程 |
|------|---------|------|
| **A. 新建** | 从零开始 | Phase 1 → 2 → 3 → 4 |
| **B. PDF 转换** | 用户提供 PPT/PDF | 提取文本 → Phase 1 → 2 → 3 → 4 |
| **C. 增强** | 已有 HTML 需优化 | 诊断 → 修复 → Phase 3 → 4 |

---

## Phase 1: 内容架构

### 1.1 文本提取（Mode B）

用户提供 PDF 时：
```bash
python -c "
import fitz
doc = fitz.open('path/to/file.pdf')
for i, page in enumerate(doc):
    text = page.get_text()
    if text.strip():
        print(f'--- Page {i+1} ---')
        print(text)
"
```

输出到 `ppt_text.json`，每页 `{page, text}`。

### 1.2 大纲确认

基于提取的文本，输出**大纲表格**让用户确认：

```
| 页码 | 类型 | 标题 | 核心信息 | 视觉建议 |
|------|------|------|---------|---------|
| 1 | hero-dark | 封面 | 项目名+一句话定位 | 深色渐变+曲线动画 |
| 2 | light | 项目概述 | 痛点+机遇 | 双栏卡片 |
| ... | ... | ... | ... | ... |
```

每页指定类型，类型决定主题节奏：

| 类型 | 主题 | 用途 |
|------|------|------|
| `hero-dark` | 深色渐变 | 封面/章节幕布/结尾 |
| `hero-light` | 浅色渐变 | 章节过渡 |
| `light` | 白色背景 | 正文（数据/分析/方案） |
| `dark` | 深色背景 | 正文（强调/技术/创新） |
| `cream` | 暖色背景 | 社会价值/愿景 |

**节奏规则**（借鉴 guizang）：
- 禁止连续 3 页同主题
- 每 3-4 页插入一个 hero 页
- 亮暗比例约 6:4

---

## Phase 2: 风格选择

### 2.1 品牌色适配

默认使用 Stripe DESIGN.md 的 token 体系，适配海洋主题：

```css
:root {
  /* 主色 — 海洋蓝 */
  --color-primary:        #0B6CC4;
  --color-primary-deep:   #085299;
  --color-primary-soft:   #3B8FDB;

  /* 墨色 */
  --color-ink:            #0D253D;
  --color-ink-secondary:  #273951;
  --color-ink-muted:      #64748B;

  /* 表面 */
  --color-canvas:         #FFFFFF;
  --color-canvas-soft:    #F6F9FC;
  --color-canvas-cream:   #F0F7FA;
  --color-hairline:       #E3E8EE;

  /* 语义色 */
  --color-accent-green:   #0D9488;
  --color-accent-warm:    #F59E0B;
  --color-danger:         #EF4444;

  /* 渐变（海洋版） */
  --gradient-mesh: linear-gradient(160deg,
    #0A2647 0%, #0C4A6E 25%, #0B6CC4 50%,
    #0D9488 75%, #0FB5A0 100%);

  /* 间距（8px 基座） */
  --sp-xxs: 2px; --sp-xs: 4px; --sp-sm: 8px;
  --sp-md: 12px; --sp-lg: 16px; --sp-xl: 24px;
  --sp-xxl: 32px; --sp-huge: 64px;

  /* 圆角 */
  --r-xs: 4px; --r-sm: 6px; --r-md: 8px;
  --r-lg: 12px; --r-xl: 16px; --r-pill: 9999px;

  /* 字体 */
  --font: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', system-ui, -apple-system, sans-serif;
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
}
```

### 2.2 品牌可选

用户可指定 html-frontend 中的品牌替换主色：
- `apple` → 极致简约
- `stripe` → 科技金融（默认）
- `nvidia` → 硬核科技
- `spacex` → 未来感
- `tesla` → 工业科技

---

## Phase 3: 生成页面

### 3.1 HTML 骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>演示文稿标题</title>
  <link rel="stylesheet" href="./reveal-dist/reveal.css">
  <style>
    /* ===== CSS Custom Properties (Theme) ===== */
    :root { /* Phase 2 确定的颜色 */ }

    /* ===== Reveal Overrides ===== */
    .reveal { --r-background-color: var(--color-canvas); ... }

    /* ===== Typography ===== */
    .reveal h1 { font-size: 3.2rem; font-weight: 300; letter-spacing: -0.04em; }
    .reveal h2 { font-size: 2.2rem; font-weight: 300; letter-spacing: -0.03em; }
    .eyebrow { font-size: 0.65rem; font-weight: 500; letter-spacing: 0.08em;
               text-transform: uppercase; color: var(--color-primary); }
    .desc { font-size: 0.95rem; color: var(--color-ink-muted); line-height: 1.6; }

    /* ===== Magazine Chrome & Foot (guizang 体系) ===== */
    .chrome { /* 页眉元数据 */ }
    .foot { /* 页脚元数据 */ }

    /* ===== Layout: Cards, Grids, Stats, Bars ===== */
    /* 借鉴 Stripe/guizang 的组件样式 */

    /* ===== Hero ===== */
    .hero { background: var(--gradient-mesh); }

    /* ===== Chapter Transition ===== */
    #chapter-overlay { /* math-curve-loader 转场遮罩 */ }

    /* ===== Animations (anime.js driven) ===== */
    [data-anim] { opacity: 0; }
  </style>
</head>
<body>
  <!-- math-curve-loader 转场遮罩 -->
  <div id="chapter-overlay">
    <svg id="chapter-curve" viewBox="0 0 100 100"></svg>
  </div>

  <div class="reveal">
    <div class="slides">
      <!-- 按 Phase 1 大纲生成每一页 -->
    </div>
  </div>

  <script src="./reveal-dist/reveal.js"></script>
  <script src="./anime.umd.min.js"></script>
  <script>
    // ===== Reveal Init =====
    Reveal.initialize({ hash: true, transition: 'fade', ... });

    // ===== Anime.js Slide Animations =====
    function animateSlide() {
      // Fade-up stagger
      // Counter animations
      // Bar fill animations
      // Chapter curve transitions
    }
    Reveal.on('slidechanged', animateSlide);
  </script>
</body>
</html>
```

### 3.2 布局模板

借鉴 guizang 的布局库，预定义以下布局：

| 布局 | 用途 | 结构 |
|------|------|------|
| **封面 Hero** | 开场/结尾 | hero 渐变 + 大标题 + 副标题 + CTA 按钮 |
| **章节幕布** | 段落过渡 | hero 渐变 + 章节编号 + 标题 |
| **数据大字报** | 市场数据/KPI | 标题 + stat-card 网格（3×2 或 2×2） |
| **双栏对比** | 痛点/方案 | grid-2：左文字 + 右卡片/图表 |
| **三栏卡片** | 商业模式/创新 | grid-3：三张 card |
| **四栏图标** | 社会价值/优势 | grid-4：图标+文字 |
| **Pipeline** | 时间线/路线图 | 横向 step 进度条 |
| **大引用** | 愿景/金句 | 居中大号引用文字 |

### 3.3 动画系统（anime.js + math-curve-loaders）

#### 页内动效（anime.js）

每个 slide 内的元素用 `data-anim` 属性标记：

| data-anim | 效果 | 参数 |
|-----------|------|------|
| `fade-up` | 从下方淡入 | translateY: [24,0], duration: 600, stagger(60, start:200) |
| `fade-in` | 纯淡入 | opacity: [0,1], duration: 500, stagger(80, start:400) |
| `fade-left` | 从左淡入 | translateX: [-30,0], duration: 600, stagger(60) |
| `zoom-in` | 缩放淡入 | scale: [0.92,1], duration: 700 |
| `counter` | 数字滚动 | data-counter="99.8", duration: 1600, easeOutExpo |
| `bar` | 进度条填充 | data-bar="85%", duration: 1000, easeOutExpo |

```javascript
function animateSlide() {
  const slide = Reveal.getCurrentSlide();
  if (!slide) return;

  // Fade-up stagger
  anime({
    targets: slide.querySelectorAll('[data-anim="fade-up"]:not(.done)'),
    translateY: [24, 0], opacity: [0, 1],
    duration: 600, delay: anime.stagger(60, {start: 200}),
    easing: 'easeOutCubic',
    complete: () => /* mark .done */
  });

  // Counters
  slide.querySelectorAll('[data-counter]:not(.done)').forEach(el => {
    el.classList.add('done');
    const target = parseFloat(el.dataset.counter);
    const decimals = parseInt(el.dataset.decimal) || 0;
    anime({
      targets: { v: 0 }, v: target,
      duration: 1600, easing: 'easeOutExpo',
      round: decimals > 0 ? 1 / Math.pow(10, decimals) : 1,
      update: a => el.textContent = a.animations[0].currentValue.toFixed(decimals)
    });
  });

  // Bars
  slide.querySelectorAll('[data-bar]:not(.done)').forEach(el => {
    el.classList.add('done');
    anime({ targets: el, width: el.dataset.bar, duration: 1000, delay: 400, easing: 'easeOutExpo' });
  });
}
```

#### 章节转场（math-curve-loaders）

在章节切换时（hero-dark 或 hero-light 页），显示数学曲线动画作为转场遮罩。

从 math-curve-loaders 的 21 条曲线中选择：
- **Cardioid Glow** (`r = a(1-cosθ)`) — 心跳形，适合封面/结尾
- **Rose Curve** (`r = a·cos(5θ)`) — 五瓣花，适合章节幕布
- **Lissajous Drift** — 示波器编织感，适合技术页面
- **Butterfly Phase** — 蝴蝶曲线，适合愿景/未来

实现方式：在 `#chapter-overlay` 中渲染 SVG path + 粒子，翻页到 hero 页时触发：
```javascript
// 检测章节页 → 显示转场 → 动画 → 隐藏
if (slide.classList.contains('hero')) {
  showChapterTransition('cardioid', 1500);
}
```

### 3.4 内容密度限制（借鉴 frontend-slides）

| 页面类型 | 最大内容量 |
|---------|-----------|
| 封面 | 1 标题 + 1 副标题 + 可选标签 |
| 正文 | 1 标题 + 4-6 要点 或 1 标题 + 2 段落 |
| 卡片网格 | 1 标题 + 最多 6 张卡片（2×3 或 3×2） |
| 数据页 | 1 标题 + 最多 6 个 stat 数字 |
| 引用页 | 1 句引用（最多 3 行）+ 出处 |

---

## Phase 4: 质量检查

生成后逐项自检（借鉴 guizang checklist）：

### P0 — 必须修复
- [ ] 所有中文在 `<meta charset="UTF-8">` 下正常显示
- [ ] 无 CDN 依赖，所有资源本地路径正确
- [ ] `reveal.js` 和 `anime.js` 正常加载（浏览器无 404）
- [ ] ← → 键翻页、F 全屏、ESC 总览
- [ ] 每页内容不超出视口（1280×720 测试）
- [ ] 无连续 3 页同主题

### P1 — 应该修复
- [ ] 数字动画正常（counter 和 bar）
- [ ] 卡片网格在 1280×720 下不换行
- [ ] 中文无乱码，字体可读
- [ ] 链接/按钮有 hover 反馈

### P2 — 建议优化
- [ ] 章节转场动画流畅
- [ ] 配色一致性（全局用 CSS 变量）
- [ ] 手机竖屏基本可读

---

## Phase 5: 交付

1. 文件保存在 `D:/Claude/ppt/净碳智航/presentation.html`
2. 启动本地服务器预览：
   ```bash
   cd "D:/Claude/ppt/净碳智航" && python -m http.server 8080
   ```
3. 打开 `http://localhost:8080/presentation.html`
4. 告知用户：
   - 导航方式：← → 翻页，F 全屏，ESC 总览
   - 自定义：修改 `:root` CSS 变量改主题色
   - 导出 PDF：Chrome 打印 → 另存为 PDF

---

## 与已有 Skill 的协作关系

```
navis-slides (统筹)
  ├── reveal.js      → 幻灯片引擎（翻页/过渡/全屏）
  ├── anime.js       → 页内动效（入场/数字滚动/进度条）
  ├── math-curve-loaders → 章节转场（数学曲线遮罩动画）
  └── html-frontend  → 品牌色参考（可选换肤）
```

---

## 参考来源

- `frontend-slides` — 工作流架构 + 视口适配 + 风格预设体系
- `guizang-ppt-skill` — 杂志排版体系 + chrome/foot + 亮暗节奏 + 质量清单
- Skill 设计原则：体系化、可复现、防低级错误（而非依赖 AI 单次即兴发挥）
