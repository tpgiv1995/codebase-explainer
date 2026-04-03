# Design System Reference -- Higginbotham Branded

Complete CSS design tokens for the walkthrough. These tokens implement the Higginbotham Document Style Guide. All walkthroughs must use this system for brand consistency.

## Table of Contents
1. [Color Palette](#color-palette)
2. [Typography](#typography)
3. [Spacing & Layout](#spacing--layout)
4. [Depth & Borders](#depth--borders)
5. [Animations & Transitions](#animations--transitions)
6. [Navigation & Progress](#navigation--progress)
7. [Section Structure](#section-structure)
8. [Header & Footer Bars](#header--footer-bars)
9. [Responsive Breakpoints](#responsive-breakpoints)
10. [Scrollbar & Background](#scrollbar--background)
11. [Code Block Globals](#code-block-globals)
12. [Syntax Highlighting](#syntax-highlighting)

---

## Color Palette

```css
:root {
  /* --- HIGGINBOTHAM PRIMARY --- */
  --color-navy:             #0A3255;
  --color-coral:            #F05541;
  --color-steel-blue:       #465F82;

  /* --- HIGGINBOTHAM SECONDARY --- */
  --color-medium-blue:      #5596E1;
  --color-light-blue:       #AAD7F5;
  --color-green:            #00B464;

  /* --- HIGGINBOTHAM NEUTRALS --- */
  --color-white:            #FFFFFF;
  --color-off-white:        #F5F7FA;
  --color-medium-gray:      #666666;
  --color-dark-gray:        #555555;
  --color-border-gray:      #DDDDDD;

  /* --- SEMANTIC MAPPING (used by components) --- */
  --color-bg:               var(--color-white);
  --color-bg-alt:           var(--color-off-white);
  --color-bg-code:          #1E1E2E;        /* deep charcoal for code blocks */
  --color-text:             var(--color-steel-blue);
  --color-text-heading:     var(--color-navy);
  --color-text-secondary:   var(--color-medium-gray);
  --color-text-muted:       #999999;
  --color-border:           var(--color-border-gray);
  --color-border-emphasis:  var(--color-navy);
  --color-surface:          var(--color-white);
  --color-surface-alt:      var(--color-off-white);

  /* --- ACCENT (Coral -- use sparingly for emphasis only) --- */
  --color-accent:           var(--color-coral);
  --color-accent-light:     #FEF0EE;

  /* --- SEMANTIC STATUS --- */
  --color-success:          var(--color-green);
  --color-success-light:    #E6F9F0;
  --color-error:            var(--color-coral);
  --color-error-light:      #FEF0EE;
  --color-info:             var(--color-medium-blue);
  --color-info-light:       #EBF4FD;

  /* --- CALLOUT ACCENT COLORS --- */
  --color-callout-why:      var(--color-medium-blue);
  --color-callout-info:     var(--color-steel-blue);
  --color-callout-warning:  var(--color-coral);
  --color-callout-vocab:    var(--color-green);

  /* --- ACTOR COLORS (for data flow / chat animations) --- */
  --color-actor-1:          var(--color-navy);
  --color-actor-2:          var(--color-coral);
  --color-actor-3:          var(--color-medium-blue);
  --color-actor-4:          var(--color-green);
  --color-actor-5:          var(--color-steel-blue);
}
```

**Rules:**
- **Never use pure black** (`#000000`) for text. Always Navy or Steel Blue.
- **Coral is reserved for emphasis and action** -- overuse dilutes impact. Use it for important callouts, not routine UI elements.
- **Headings are always Navy.** No exceptions.
- **Body text is always Steel Blue.**
- Even-numbered sections use `--color-bg`, odd-numbered use `--color-bg-alt` (alternating White / Off-White).
- On dark backgrounds (Navy header/footer), use white text.
- Actor colors should be visually distinct from each other. The sequence follows the brand chart color order: Navy, Coral, Medium Blue, Green, Steel Blue.

---

## Typography

```css
:root {
  /* --- FONTS ---
     Primary: Arial per Higginbotham brand guide. No decorative fonts.
     Code: JetBrains Mono for code blocks only (loaded via Google Fonts). */
  --font-primary:  Arial, "Helvetica Neue", Helvetica, sans-serif;
  --font-mono:     'JetBrains Mono', 'Consolas', 'Courier New', monospace;

  /* --- TYPE SCALE --- */
  --text-xs:   0.5rem;     /* 8px -- footnotes, legal */
  --text-sm:   0.625rem;   /* 10px -- table headers, labels, code */
  --text-base: 0.6875rem;  /* 11px -- body text */
  --text-lg:   0.75rem;    /* 12px -- lead paragraphs, minor headings */
  --text-xl:   1rem;       /* 16px -- subsection headings (H2) */
  --text-2xl:  1.125rem;   /* 18px -- subsection headings */
  --text-3xl:  1.375rem;   /* 22px -- section headings (H1) */
  --text-4xl:  1.75rem;    /* 28px -- section titles */
  --text-5xl:  2rem;       /* 32px -- document title */
  --text-6xl:  3rem;       /* 48px -- section numbers (decorative) */

  /* --- LINE HEIGHTS --- */
  --leading-tight:  1.15;  /* headings */
  --leading-snug:   1.3;   /* subheadings */
  --leading-normal: 1.65;  /* body text (brand spec: 1.6-1.75) */
  --leading-loose:  1.8;   /* relaxed reading */

  /* --- LETTER SPACING --- */
  --tracking-heading: 0.25px;   /* subtle openness on headings */
  --tracking-label:   1.5px;    /* UPPERCASE labels and table headers */
}
```

**Google Fonts link (only for code font -- put in `<head>`):**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
```

**NOTE ON SCALE:** The type scale above is calibrated for a full-viewport HTML walkthrough viewed in a browser, not a print document. The rem values will render larger on screen than pt values in a PDF. If text appears too small or too large, the issue is likely the root font-size on `<html>`. Set `html { font-size: 16px; }` as the baseline, then the scale works as intended. Adjust the base if needed for the specific output context.

**Rules:**
- Section numbers: `--text-6xl`, font-primary, weight 800, Navy at 10% opacity
- Section titles: `--text-4xl` to `--text-5xl`, font-primary, weight 700 (Bold), Navy, letter-spacing `--tracking-heading`. **Title Case.**
- Screen headings (H2): `--text-xl` or `--text-2xl`, font-primary, weight 700, Navy, letter-spacing `--tracking-heading`. **Title Case.**
- Body text: `--text-base` or `--text-lg`, font-primary, weight 400 (Regular), Steel Blue, `--leading-normal`
- Code: `--text-sm`, font-mono
- Labels/badges/table headers: `--text-xs` or `--text-sm`, font-primary, weight 700, UPPERCASE, letter-spacing `--tracking-label`. This is a core brand signature.
- **Weight hierarchy:** Bold (700) for headings and emphasis. Regular (400) for body. Avoid medium (500) or semibold (600).

---

## Spacing & Layout

```css
:root {
  --space-1:  0.25rem;   /* 4px */
  --space-2:  0.5rem;    /* 8px */
  --space-3:  0.75rem;   /* 12px */
  --space-4:  1rem;      /* 16px */
  --space-5:  1.25rem;   /* 20px */
  --space-6:  1.5rem;    /* 24px */
  --space-8:  2rem;      /* 32px */
  --space-10: 2.5rem;    /* 40px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
  --space-20: 5rem;      /* 80px */
  --space-24: 6rem;      /* 96px */

  --content-width:     800px;   /* standard reading width */
  --content-width-wide: 1000px; /* for side-by-side layouts */
  --nav-height:        50px;
  --header-bar-height: 48px;    /* Higginbotham Navy header bar */
  --footer-bar-height: 32px;    /* Higginbotham Navy footer bar */
}
```

**CRITICAL: No rounded corners.** The Higginbotham brand uses sharp edges on everything -- tables, cards, callouts, badges, code blocks, buttons, inputs. Do NOT use `border-radius` on any UI element. The only exceptions are:
- Actor avatars in chat animations (circles by nature)
- Tooltip arrows (CSS triangles)
- Nav dots (circular by nature)

```css
/* Reset -- enforce sharp corners globally */
*, *::before, *::after {
  border-radius: 0 !important;
}
/* Exceptions */
.chat-avatar, .flow-actor-icon, .nav-dot, .step-num {
  border-radius: 50% !important;
}
```

**Section layout:**
```css
.section {
  min-height: 100dvh;       /* fallback: 100vh */
  scroll-snap-align: start;
  padding: var(--space-16) var(--space-6);
  padding-top: calc(var(--nav-height) + var(--header-bar-height) + var(--space-12));
}
.section-content {
  max-width: var(--content-width);
  margin: 0 auto;
}
```

---

## Depth & Borders

The Higginbotham brand achieves hierarchy through **color and spacing**, not shadows or gradients.

```css
:root {
  /* NO drop shadows on cards, tables, or containers.
     These subtle shadows are ONLY for interactive state feedback
     (e.g., active flow actor glow). Use sparingly. */
  --shadow-interactive: 0 0 0 3px var(--color-accent), 0 0 16px rgba(240, 85, 65, 0.15);
}
```

**Border rules:**
- **Primary border:** 1px solid `--color-border` (Border Gray #DDDDDD)
- **Emphasis border:** 2px solid `--color-border-emphasis` (Navy) -- used below table headers, above totals
- **Accent border:** 3-4px solid Coral or Medium Blue -- callout boxes only
- **Avoid heavy borders.** When in doubt, use background color changes instead of lines.
- **Vertical dividers:** Use sparingly. 1px Border Gray if needed in multi-column layouts.

---

## Animations & Transitions

```css
:root {
  --ease-out:    cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  --duration-fast:   150ms;
  --duration-normal: 300ms;
  --duration-slow:   500ms;
  --stagger-delay:   120ms;
}
```

**Scroll-triggered reveal pattern:**
```css
.animate-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity var(--duration-slow) var(--ease-out),
              transform var(--duration-slow) var(--ease-out);
}
.animate-in.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger children */
.stagger-children > .animate-in {
  transition-delay: calc(var(--stagger-index, 0) * var(--stagger-delay));
}
```

**JS setup for stagger:**
```javascript
document.querySelectorAll('.stagger-children').forEach(parent => {
  Array.from(parent.children).forEach((child, i) => {
    child.style.setProperty('--stagger-index', i);
  });
});
```

**Intersection Observer (trigger reveals):**
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { rootMargin: '0px 0px -10% 0px', threshold: 0.1 });

document.querySelectorAll('.animate-in').forEach(el => observer.observe(el));
```

**Note on animation restraint:** The Higginbotham style guide says "No heavy animation/transitions." Keep animations subtle -- scroll-reveal fades and data flow step animations are fine. Avoid bouncing, spinning, or attention-grabbing motion.

---

## Navigation & Progress

**HTML structure:**
```html
<nav class="nav">
  <div class="progress-bar" role="progressbar" aria-valuenow="0"></div>
  <div class="nav-inner">
    <span class="nav-title" style="font-family: var(--font-primary); font-weight: 700; color: var(--color-navy);">Walkthrough Title</span>
    <div class="nav-dots">
      <button class="nav-dot" data-target="section-1" data-tooltip="Section 1 Name"
              role="tab" aria-label="Section 1"></button>
      <!-- one per section -->
    </div>
  </div>
</nav>
```

**Progress bar styling:**
```css
.progress-bar {
  position: absolute;
  top: 0;
  left: 0;
  height: 3px;
  background: var(--color-coral);  /* Coral progress indicator */
  transition: width 100ms linear;
}
```

**JS:**
```javascript
function updateProgressBar() {
  const scrollTop = window.scrollY;
  const scrollHeight = document.documentElement.scrollHeight - window.innerHeight;
  const progress = (scrollTop / scrollHeight) * 100;
  progressBar.style.width = progress + '%';
}
window.addEventListener('scroll', () => {
  requestAnimationFrame(updateProgressBar);
}, { passive: true });
```

**Nav dot states:**
- Default: `border: 2px solid var(--color-medium-gray)`, empty center
- Current: `border-color: var(--color-coral)`, filled center
- Visited: `background: var(--color-navy)`, filled solid

**Keyboard navigation:**
```javascript
document.addEventListener('keydown', (e) => {
  if (['INPUT', 'TEXTAREA'].includes(e.target.tagName)) return;
  if (e.key === 'ArrowDown' || e.key === 'ArrowRight') { nextSection(); e.preventDefault(); }
  if (e.key === 'ArrowUp' || e.key === 'ArrowLeft') { prevSection(); e.preventDefault(); }
});
```

---

## Section Structure

**HTML template for each section:**
```html
<section class="section" id="section-N" style="background: var(--color-bg or --color-bg-alt)">
  <div class="section-content">
    <header class="section-header animate-in">
      <span class="section-number">0N</span>
      <h1 class="section-title">Section Title</h1>
      <p class="section-subtitle">One-line description of what this section covers</p>
    </header>

    <div class="section-body">
      <div class="screen animate-in">
        <h2 class="screen-heading">Screen Title</h2>
        <p>Content...</p>
        <!-- Interactive elements, code translations, etc. -->
      </div>

      <div class="screen animate-in">
        <!-- Next screen -->
      </div>
    </div>
  </div>
</section>
```

**Section header styling:**
```css
.section-number {
  font-family: var(--font-primary);
  font-size: var(--text-6xl);
  font-weight: 800;
  color: var(--color-navy);
  opacity: 0.1;
  line-height: 1;
}
.section-title {
  font-family: var(--font-primary);
  font-size: var(--text-4xl);
  font-weight: 700;
  color: var(--color-navy);
  letter-spacing: var(--tracking-heading);
  line-height: var(--leading-tight);
  margin-top: var(--space-2);
}
.section-subtitle {
  font-family: var(--font-primary);
  font-size: var(--text-lg);
  color: var(--color-steel-blue);
  margin-top: var(--space-2);
}
```

---

## Header & Footer Bars

Every walkthrough gets Higginbotham's signature Navy "bookend" bars -- a header bar at the top and footer bar at the bottom. These are fixed/sticky elements separate from the content sections.

**Header bar:**
```html
<header class="brand-header">
  <div class="brand-header-inner">
    <div class="brand-header-left">
      <!-- Inline SVG: Higginbotham Standard White logo -->
      <svg class="brand-logo" viewBox="..." xmlns="http://www.w3.org/2000/svg">
        <!-- Logo SVG paths here -->
      </svg>
      <span class="brand-header-title">WALKTHROUGH TITLE</span>
    </div>
    <div class="brand-header-right">
      <span class="brand-header-meta">CONFIDENTIAL</span>
      <span class="brand-header-meta">APRIL 2026</span>
    </div>
  </div>
</header>
```

```css
.brand-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: var(--header-bar-height);
  background: var(--color-navy);
  z-index: 1000;
  display: flex;
  align-items: center;
}
.brand-header-inner {
  width: 100%;
  max-width: var(--content-width-wide);
  margin: 0 auto;
  padding: 0 var(--space-6);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.brand-logo {
  height: 24px;
  width: auto;
  margin-right: var(--space-4);
}
.brand-header-title {
  color: white;
  font-family: var(--font-primary);
  font-weight: 700;
  font-size: var(--text-lg);
  letter-spacing: var(--tracking-heading);
}
.brand-header-meta {
  color: white;
  font-family: var(--font-primary);
  font-size: var(--text-xs);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  opacity: 0.7;
  margin-left: var(--space-4);
}
```

**Footer bar:**
```html
<footer class="brand-footer">
  <div class="brand-footer-inner">
    <span>&copy; 2026 Higginbotham</span>
    <span>Internal Use Only</span>
  </div>
</footer>
```

```css
.brand-footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: var(--footer-bar-height);
  background: var(--color-navy);
  z-index: 1000;
  display: flex;
  align-items: center;
}
.brand-footer-inner {
  width: 100%;
  max-width: var(--content-width-wide);
  margin: 0 auto;
  padding: 0 var(--space-6);
  display: flex;
  justify-content: space-between;
  color: white;
  font-family: var(--font-primary);
  font-size: var(--text-xs);
}
```

---

## Responsive Breakpoints

```css
/* Tablet */
@media (max-width: 768px) {
  :root {
    --text-4xl: 1.375rem;
    --text-5xl: 1.75rem;
    --text-6xl: 2.25rem;
  }
  .translation-block { grid-template-columns: 1fr; }
  .pattern-cards { grid-template-columns: 1fr 1fr; }
}

/* Mobile */
@media (max-width: 480px) {
  :root {
    --text-4xl: 1.125rem;
    --text-5xl: 1.375rem;
    --text-6xl: 1.75rem;
  }
  .section { padding: var(--space-8) var(--space-4); }
  .pattern-cards { grid-template-columns: 1fr; }
  .flow-steps { flex-direction: column; }
  .flow-arrow { transform: rotate(90deg); }
}
```

---

## Scrollbar & Background

```css
/* Custom scrollbar */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb {
  background: var(--color-border);
}

/* Clean white background -- no atmospheric gradients per brand guide */
body {
  background: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-primary);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  margin: 0;
  padding: 0;
  /* Account for fixed header and footer */
  padding-top: var(--header-bar-height);
  padding-bottom: var(--footer-bar-height);
}

/* Page scroll setup */
html {
  scroll-snap-type: y proximity;
  scroll-behavior: smooth;
  font-size: 16px;
}
```

---

## Code Block Globals

All code blocks -- whether inside translation blocks, standalone snippets, or anywhere else -- must wrap text and never show a horizontal scrollbar.

```css
pre, code {
  white-space: pre-wrap;
  word-break: break-word;
  overflow-x: hidden;
  font-family: var(--font-mono);
}
/* Hide scrollbars on code containers */
.translation-code::-webkit-scrollbar,
pre::-webkit-scrollbar {
  display: none;
}
```

Code snippets must be **exact copies** from the real codebase -- never modified, trimmed, or simplified.

---

## Syntax Highlighting (Catppuccin-inspired)

For code blocks on the dark `--color-bg-code` background:

```css
.code-keyword  { color: #CBA6F7; }  /* purple -- if, else, return, function */
.code-string   { color: #A6E3A1; }  /* green -- "strings" */
.code-function { color: #89B4FA; }  /* blue -- function names */
.code-comment  { color: #6C7086; }  /* muted gray -- // comments */
.code-number   { color: #FAB387; }  /* peach -- numbers */
.code-property { color: #F9E2AF; }  /* yellow -- object keys */
.code-operator { color: #94E2D5; }  /* teal -- =, =>, +, etc. */
.code-tag      { color: #F38BA8; }  /* pink -- HTML tags */
.code-attr     { color: #F9E2AF; }  /* yellow -- HTML attributes */
.code-value    { color: #A6E3A1; }  /* green -- attribute values */
```
