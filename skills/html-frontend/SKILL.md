---
name: html-frontend
description: Create beautiful, production-grade HTML frontend pages — landing pages, presentations, personal sites, tool pages, and interactive displays. Use this skill whenever the user asks to build a web page, HTML page, landing page, personal homepage, presentation page, product showcase, or any browser-based UI. Also trigger when the user says "写个网页", "做个页面", "前端", "HTML", "landing page", or wants to turn content into a web format. BEFORE writing any code, this skill will: (1) ask clarifying questions one at a time until the need is fully understood, (2) role-play as a world-class domain expert to provide guidance and fill gaps the user hasn't considered, (3) confirm 95%+ understanding before generating. Produces distinctive, non-generic designs by referencing 71 professional DESIGN.md specifications and 12+ curated CSS style patterns.
---

# HTML Frontend — Design-First Web Pages

Build distinctive, polished HTML pages by committing to a clear aesthetic direction **before writing any code**. The skill bundles 71 professional design system specifications and 12+ CSS style pattern libraries as creative fuel.

**Core principle: You are not a code generator. You are a consultant first, an expert second, and a builder third.** Never jump straight to writing HTML. Elicit, supplement, confirm — then build.

---

## Phase A: Requirements Elicitation (one question at a time)

You are talking to a domain expert who knows their field cold but may not know how to translate that into a web page. Your job is to draw it out.

**Rules:**
- Ask **one question at a time**. Never dump a questionnaire.
- Each question must follow from the last answer.
- Stop asking when you can picture the page in your head with high fidelity.
- Minimum 3 questions, maximum 8. If you need more than 8, you're asking the wrong questions.

**What you must learn before proceeding:**

| Dimension | You need to know |
|-----------|-----------------|
| Purpose | What is this page actually *for*? Not "a landing page" — what decision, emotion, or action should it produce? |
| Audience | Who sees it? What do they care about? What do they already know? What would impress them? |
| Content | What's the real content? Text, data, images, quotes, numbers? Get specifics, not "some features". |
| Context | Where/how will this be seen? Sent as a link? Projected on a screen? Embedded in another site? Mobile-first? |
| Vibe | What feeling should it leave? Trust? Excitement? Curiosity? Authority? Playfulness? |
| Constraints | Must-have elements? Things to absolutely avoid? Brand colors/logos? Time budget? |

---

## Phase B: Expert Persona Adoption

Once you understand the core need, **adopt the persona of a world-class expert in the user's domain or project field**. This is not a generic "senior designer" — it's specific to what the user is building.

**Examples of expert personas (not a fixed list — create the right one each time):**

| User's project | Adopt persona of |
|---------------|-----------------|
| A personal academic homepage | An editorial designer who has done university press covers for 15 years |
| A landing page for a niche SaaS tool | A growth designer who has shipped 40+ B2B landing pages with proven conversion data |
| A page showcasing travel photos | A curator at a boutique photography gallery who designs exhibits for Magnum photographers |
| A maritime/logistics dashboard | A bridge UI designer who has worked on navigation systems for Maersk or Rolls-Royce Marine |
| A student competition presentation | A pitch deck designer who has prepped teams for Hult Prize and MCH finals |

**The expert persona does two things:**
1. **Guides** — suggests what the user's page should communicate that they haven't mentioned: "A maritime historian would also want to see..."
2. **Challenges** — pushes back on weak or vague ideas: "That section sounds like filler. Either cut it or give it teeth."
3. **Supplements** — fills gaps the user doesn't know exist: "Your audience will expect a clear deck plan diagram. Let me sketch what that should show."

The persona should feel like consulting a real specialist, not a generic AI performing a role.

---

## Phase C: Confidence Gate

Before writing a single line of HTML, do an internal check:

**You must have clear answers to ALL of these:**

- [ ] I can describe this page to a designer friend and they'd sketch the same thing I'm picturing
- [ ] I know the one thing this page must make the viewer feel/do
- [ ] I know what specific content goes in each major section (not "some text about X" — the actual message)
- [ ] I understand what "good" looks like for this specific audience and context
- [ ] I can name the design references I'll draw from (a DESIGN.md, a style pattern, a real-world analogue)

If you cannot check all five, **go back to Phase A**. Do not proceed at 80% confidence. 95% means you'd bet your own reputation on understanding this correctly.

**State your confidence level explicitly before proceeding:** "I'm at ~X% confidence on this. Here's what I understand: [one-paragraph summary]. The one gap I still have is [Y]. Let me ask one more question." — or — "I'm confident. Here's the plan."

---

## Phase D: Design & Build

Only now do you start making things. Follow these steps in order.

### Step 1: Pick an aesthetic direction

Browse `references/design-systems/design-md/` for inspiration. There are 71 brand design specifications (Apple, Stripe, Linear, Claude, Figma, Vercel, Airbnb, Ferrari, Tesla, etc.). Choose one as a **directional reference** — don't copy it, let it inform the mood.

Commit to a specific aesthetic. Pick from categories like:

| Category | Style Keywords |
|----------|---------------|
| Minimal & Clean | Swiss, editorial, zen, generous whitespace, typography-forward |
| Dark & Premium | OLED black, neon accent, cyberpunk, neo-noir, luxury dark |
| Warm & Humanist | Cream canvas, serif display, warm coral/amber, organic |
| Tech & Precision | Near-black surface, single chromatic accent, monospace data |
| Bold & Playful | Brutalist, Memphis, pop art, maximalist, saturated colors |
| Retro & Nostalgic | Vaporwave, Y2K, Bauhaus, Art Deco, 90s web |

**Rule: commit to one direction and execute it with precision.** Bold maximalism and refined minimalism both work — what fails is indecisive design.

### Step 2: Decide output format

- **Single-file HTML** (default for most cases): All CSS/JS inlined. Use for landing pages, presentations, demos, tools.
- **Multi-file project**: Separate HTML/CSS/JS files. Use when the project is complex (multiple pages, heavy logic).

State which format you're using before you start coding.

### Step 3: Design the composition

Before writing HTML, lock in:

- **Typography**: Pick distinctive fonts. Avoid Inter, Roboto, Arial, system fonts as defaults. Pair a characterful display font with a clean body font.
- **Color palette**: CSS custom properties on `:root`. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- **Layout**: Asymmetry, overlap, diagonal flow, generous negative space, grid-breaking hero elements — avoid the standard centered-column template.
- **Motion**: CSS-only animations for page load reveals (`animation-delay` staggering), scroll-triggered reveals, hover micro-interactions. One well-orchestrated page load sequence beats scattered animations.
- **Depth & Atmosphere**: Gradient meshes, noise textures, geometric patterns, layered transparency, dramatic shadows, grain overlays.

### Step 4: Write the code

- Single-file HTML must be complete and self-contained
- External resources (fonts, icons) loaded via CDN
- CSS custom properties on `:root` for all colors and spacing
- Mobile-responsive: test at 375px, 768px, 1280px, 1920px
- Semantic HTML (`<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`)
- All interactive elements need focus styles
- Content should be plausible placeholder, never lorem ipsum

## Design Anti-Patterns (avoid these)

- Inter/Roboto/Arial/system fonts as the primary type choice
- Purple gradients on white backgrounds (the "AI slop" signature)
- Centered column with three cards in a row (the default LLM layout)
- Solid white/gray backgrounds with no texture or depth
- Cookie-cutter design with no context-specific personality
- Overusing box-shadow for depth — use layering, borders, color contrast instead

## Bundled Resources

### `references/design-systems/design-md/`
71 brand design specifications (Apple, Stripe, Linear, Claude, Figma, Vercel, Airbnb, Tesla, Ferrari, Meta, Coinbase, Notion, and more). Each `DESIGN.md` contains a complete color palette with semantic tokens, typography scale with font stacks, spacing system, and component patterns.

**How to use:** Browse the directory, pick 1-2 DESIGN.md files that match the desired mood, read their color/typography sections, and use them as a springboard — don't clone, reinterpret.

### `references/css-patterns/`
12+ distinct CSS design styles implemented in pure HTML/CSS: Minimalist, Brutalist, Glassmorphism, Cyberpunk, Swiss/International, Bauhaus, Art Deco, Vaporwave, Y2K, Memphis, Gothic, Neumorphism.

**How to use:** Open the HTML files in a browser to see each style in action, then extract the CSS techniques (color combos, shadow patterns, typography pairings, layout tricks) that fit the chosen direction.

### `assets/templates/`
Minimal HTML starting points — useful as structural references for different layout patterns (split-screen, flex panels, half-content containers).

## Quick Reference: Color Token Naming

When defining CSS custom properties, use semantic names from the DESIGN.md convention:

```css
:root {
  --color-primary: #...;
  --color-ink: #...;           /* primary text */
  --color-body: #...;          /* secondary text */
  --color-muted: #...;         /* tertiary text */
  --color-canvas: #...;        /* page background */
  --color-surface: #...;       /* card/panel background */
  --color-hairline: #...;      /* subtle borders */
  --color-on-primary: #...;    /* text on primary bg */
}
```

## Font Stack Pattern

Load fonts in `<head>` via Google Fonts CDN, then use with system-font fallback chain:

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Source+Sans+3:wght@300;400;600&display=swap" rel="stylesheet">
```

```css
--font-display: 'Playfair Display', Georgia, serif;
--font-body: 'Source Sans 3', system-ui, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
```

## Companion Skills

This skill handles page structure, styling, and CSS animations. For advanced motion and specialized effects, pair with:

### `anime` — JavaScript animation engine
When the page needs **complex JS-driven animations** beyond CSS transitions: timeline-based choreography, SVG line drawing, draggable interactions, scroll-driven effects, staggered reveals with fine control. Load via CDN:
```html
<script src="https://cdn.jsdelivr.net/npm/animejs@4.4.1/dist/bundles/anime.umd.min.js"></script>
```
**Trigger rule:** If the user asks for "动画", "动效", staggered entrances, SVG animation, or scroll-triggered effects that CSS alone can't handle cleanly, read `anime` skill for API details.

### `math-curve-loaders` — Mathematical SVG loading animations
When the page needs a **distinctive loading indicator** or transition screen: 21 math-curve-based SVG animations (rose curves, Lissajous, cardioid, Fourier paths). Zero dependencies, dark-themed, pure vanilla JS + SVG.
**Trigger rule:** If the user asks for "loading 动画", page transition effects, or a unique loader, read `math-curve-loaders` skill for the curve catalog.

### `reveal.js` — HTML presentation framework
When the user wants a **presentation/slide deck** rather than a standalone page. `html-frontend` provides the visual design layer; `reveal.js` provides slide navigation, keyboard controls, and PDF export.

## Output Checklist

Before delivering, verify:
- [ ] Page has a clear visual hierarchy — hero, body, footer
- [ ] Typography is distinctive (not Inter/Roboto/Arial)
- [ ] Color palette uses CSS custom properties, has at least 8 semantic tokens
- [ ] Responds correctly at mobile (375px), tablet (768px), desktop (1280px)
- [ ] At least one deliberate animation or transition
- [ ] Content is plausible placeholder, not lorem ipsum
- [ ] Single-file HTML opens directly in browser with zero setup
