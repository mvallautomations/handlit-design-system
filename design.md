# handlit — Visual Design System & Branding Guide (design.md)
> **Owner:** Mishael Vallar | **Version:** 1.0 (2026-07-07)
> **Brand Role:** Sibling brand for AI automations, systems builder operations, and vibe-dev services.
> **Identity Focus:** Clinical precision, brutalist structured editorial layouts, premium Glassmorphism, and Neumorphism.

---

## 🎨 1. Theme Color Palettes (CSS Custom Properties)

The design system maps tokens using CSS variables to handle light/dark mode toggling. The default state for handlit is **Dark (Midnight)**.

```css
:root {
  /* ========================================== */
  /* --- DARK MODE (Default handlit Theme) --- */
  /* ========================================== */
  --bg-base:          #18171A;  /* Deep midnight canvas - page background */
  --bg-surface:       #201F22;  /* Panels, cards, container surfaces */
  --bg-elevated:      #2A292D;  /* Nested cards, tooltips, dialogs */

  /* --- Ink & Typography --- */
  --ink-primary:      #F0EDE7;  /* High contrast readable copy */
  --ink-secondary:    #A8A49C;  /* Secondary desc tags and paragraphs */
  --ink-muted:        #8B8784;  /* Muted timestamps, code captions, nav links */
  --ink-ghost:        #706C69;  /* Inactive or low priority metadata text */

  /* --- Accent Colors --- */
  --accent-turquoise: #4ECDC4;  /* The Handlit signature brand turquoise */
  --accent-hover:     #3dbab1;  /* Hover state for links and active tabs */
  --accent-warning:   #E07A61;  /* Terracotta accent for alerts / pulse state */

  /* --- Borders & Dividers --- */
  --border-subtle:    rgba(240, 237, 231, 0.08); /* Faint baseline lines */
  --border-light:     rgba(240, 237, 231, 0.14); /* Standard card borders */
  --border-medium:    rgba(240, 237, 231, 0.24); /* Interactive states */

  /* --- Layout & Typography Stacks --- */
  --font-display:     "Plus Jakarta Sans", system-ui, sans-serif;
  --font-body:        "DM Sans", system-ui, sans-serif;
  --font-serif:       "DM Serif Display", Georgia, serif;
  --font-mono:        "JetBrains Mono", Menlo, monospace;

  /* --- Border Radius --- */
  --r-sm:             4px;      /* Buttons, tags, inputs */
  --r-md:             8px;      /* Micro UI containers */
  --r-lg:             16px;     /* Core feature cards */
  --r-xl:             32px;     /* Floating islands, page blocks */

  /* --- Motion Easing --- */
  --ease-out:         cubic-bezier(0.16, 1, 0.3, 1);
  --ease-bounce:      cubic-bezier(0.34, 1.56, 0.64, 1);
  --transition:       all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

[data-theme="light"] {
  /* ========================================== */
  /* --- LIGHT MODE (Parchment Canvas Theme) --- */
  /* ========================================== */
  --bg-base:          #EDEAE3;  /* Warm parchment canvas */
  --bg-surface:       #F5F2EB;  /* Light card surfaces */
  --bg-elevated:      #FAF8F4;  /* Light elevated layers */

  /* --- Ink & Typography --- */
  --ink-primary:      #18171A;  /* Deep charcoal ink */
  --ink-secondary:    #5A5855;  /* Soft grey body text */
  --ink-muted:        #9B978F;  /* Subdued text elements */
  --ink-ghost:        #888480;  /* Quiet text signatures */

  /* --- Accent Colors --- */
  --accent-turquoise: #46bbb7;  /* High contrast light turquoise */
  --accent-hover:     #3ca39f;  /* Bright turquoise hover */
  --accent-warning:   #C85A3C;  /* Muted terracotta alert accent */

  /* --- Borders & Dividers --- */
  --border-subtle:    rgba(24, 23, 26, 0.08);
  --border-light:     rgba(24, 23, 26, 0.14);
  --border-medium:    rgba(24, 23, 26, 0.24);
}
```

---

## 🔤 2. Typography Rules & The Ghost Signature

### Font Stack Hierarchy
1. **Primary Headings (`h1`, `h2`):** `Plus Jakarta Sans` — bold, geometric, tight letter-spacing (`tracking-tight` / `-0.03em` to `-0.04em`).
2. **Subheadings & Paragraphs (`h3`, `p`):** `DM Sans` — clean sans-serif body copy with regular/light weights (`300` to `400`).
3. **Ghost Word Accent:** `DM Serif Display` — italicized, bold, styled using the `--accent-turquoise` color.
4. **Micro-copy & Status Labels:** `JetBrains Mono` — monospace utility font for system stats, logs, tags, and command logs.

### The Ghost Italic Rule
Every primary hero and subhead title must contain exactly **one** keyword wrapped in `<span class="ghost">` style. This word represents the core concept being analyzed or delivered.
*   **Correct:** `Building systems that future-proof your <span class="ghost">business</span>.`
*   **Correct:** `Run a zero-friction workflow <span class="ghost">audit</span>.`
*   **Incorrect:** `I build <span class="ghost">systems</span> that <span class="ghost">deliver</span>.` (Only one ghost word per headline!)
*   **Incorrect:** Using the ghost signature in plain body copy paragraphs.

```html
<!-- Markup standard -->
<h2>A system that is built to <span class="ghost">survive</span>.</h2>
```

---

## 📐 3. Grid & Structural Materiality

To convey the "Systems Builder" identity, the layout should incorporate technical blueprint and drafting aesthetics.

1. **SVG Grain/Noise Overlay:** Overlay a subtle SVG turbulence noise mask on the `<body>` background at `0.025` to `0.035` opacity. This breaks flat digital vector graphics and gives the UI a tactile plaster or textured paper feel.
2. **5-Vertical Drafting Lines:** Render 5 absolute vertical `1px` lines spanning the entire viewport container height at equal intervals (`width: 1px; background-color: var(--border-subtle)`).
3. **Corner Brackets `[ ]`:** Frame stats and data highlight boxes with mathematically styled corner brackets to draw visual anchors:
```html
<div class="bracket-card">
  <!-- Styles pull corner brackets with absolute positioning -->
</div>
```

---

## ⚡ 4. Buttons & Micro-Interactions

Buttons and links should feel tactile, weighted, and responsive to user input.

1. **Magnetic Hover Feel:** Interactive button elements scale by `scale(1.03)` and lift slightly (`translateY(-1px)`) on cursor hover with a transition speed of `120ms` using `cubic-bezier(0.16, 1, 0.3, 1)`.
2. **Sliding Backgrounds:** Implement button fills with an `overflow-hidden` container and a sliding color indicator `<span>` that transitions on mouse hover.
3. **Pulse Voice Circle:** The Discovery Voice Agent pulse widget runs a looping CSS `box-shadow` ring expansion animation to simulate an active microphone ready for capture.

---

## 🚫 5. Branding Constraints & Quality Checklist

*   [ ] **Zero Emojis:** All emojis are completely banned. Use text, clean SVG icons, or Unicode arrows (`→`) to indicate action steps.
*   [ ] **No Icon Libraries:** Standard menu symbols (`☰`, `✕`) or inline hand-drawn SVG vectors only. No dependencies on Lucide or FontAwesome.
*   [ ] **No Pure White:** Light themes must resolve to `--bg-base` (`#EDEAE3` Parchment Canvas). Standard `#FFFFFF` is forbidden to maintain the soft-contrast feel.
*   [ ] **Solo-Founder Positioning:** All copywriting must use "I", "my", or brand-direct language. Plural pronouns ("we", "us", "our") are forbidden on the Handlit site.
*   [ ] **FOSS-First Stack:** Scaffold and host using standard, non-proprietary local tools. Keep code clean and single-page before building complex backend routing.

---

## 📁 6. Logo & Asset References

All logo variations reside inside:
`\\wsl.localhost\Ubuntu\home\vall\m-2nd-brain\handlit-os\apps\handlit-landing\logo.svg`

### Logo Guidelines
*   **Dark background (Default):** Use `handlit-logo-variant4.svg` (`logo.svg`). Renders "handlit" letters in turquoise (`#46bbb7` / `#4ECDC4`) and white on a solid black/dark background.
*   **Light background:** Use `handlit-logo-variant5.svg`. Renders the turquoise letters on a solid white/light background.
