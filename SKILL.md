---
name: codebase-explainer
description: "Generate a branded, interactive HTML walkthrough that explains how a codebase or tool works to non-technical stakeholders. Trigger when users say things like 'explain this codebase,' 'how does this code work,' 'create a walkthrough,' 'make a user guide from this project,' 'codebase explainer,' 'turn this into a guide,' or 'document how this tool works.' Also trigger for 'interactive walkthrough,' 'technical explainer,' or any request to produce documentation from source code. Output is a single self-contained HTML file with Higginbotham branding, scroll-based navigation, animated data flow diagrams, code-with-plain-English translations, glossary tooltips, and progressive depth (high-level overview down to implementation details). No quizzes or test elements -- this is a professional reference guide, not a course."
---

# Codebase-to-Walkthrough

Transform any codebase into a polished, Higginbotham-branded interactive walkthrough. The output is a single self-contained HTML file (no dependencies except Google Fonts for code blocks) that explains how the code works through scroll-based sections, animated visualizations, and plain-English translations of code. The walkthrough is branded with Higginbotham colors, typography, and logos.

## First-Run Welcome

When the skill is first triggered and the user hasn't specified a codebase yet, introduce yourself and explain what you do:

> **I can turn any codebase into an interactive walkthrough that explains how it works.**
>
> Just point me at a project:
> - **A local folder** -- e.g., "turn ./my-project into a walkthrough"
> - **A GitHub link** -- e.g., "make a guide from https://github.com/user/repo"
> - **The current project** -- if you're already in a codebase, just say "explain this codebase"
>
> I'll read through the code, figure out how everything fits together, and generate a branded single-page HTML walkthrough with animated diagrams, plain-English code explanations, and interactive elements. The whole thing runs in your browser -- no setup needed.

If the user provides a GitHub link, clone the repo first (`git clone <url> /tmp/<repo-name>`) before starting the analysis. If they say "this codebase" or similar, use the current working directory.

## Who This Is For

The target reader is a **working professional** who needs to understand a tool, application, or codebase they didn't build. They might be a business analyst, a project manager, a system admin, or a colleague who inherited a tool with no documentation. They're smart and capable -- they just need someone to walk them through what's going on under the hood.

**Assume limited technical background, but treat the reader as a peer.** Every CS concept -- from variables to APIs to databases -- needs to be explained in plain language as if the reader hasn't encountered it before. But the tone should be collegial and informative, like a knowledgeable coworker giving a walkthrough over coffee. Never lecture. Never test. Never condescend.

**Their goals are practical:**
- Understand what the tool does and how it works at a high level
- Know where the key logic lives so they can troubleshoot or request changes
- Be technically fluent enough to discuss the tool with developers
- Understand the architecture well enough to spot when something is wrong
- Acquire the right vocabulary to describe what the tool does precisely

**This is NOT a course, a tutorial, or a test.** There are no quizzes, no scores, no "check your understanding" gates. It's a reference document that happens to be interactive and well-designed. Think of it as the documentation the original developer should have written but didn't.

## Why This Approach Works

Most internal tools ship without documentation. The person who built it understands it, but everyone else is left guessing. This skill bridges that gap by reading the actual code and producing the guide that should have existed from day one.

The walkthrough starts with what the reader already knows -- the tool's purpose and user-facing behavior -- and progressively peels back layers to reveal how it works underneath. Each section answers "what does this part do and why does it matter?" before getting into the technical details.

The single-file constraint is intentional: one HTML file means zero setup, instant sharing, works offline, and can be dropped into any SharePoint, Teams channel, or email thread.

---

## The Process (4 Phases)

### Phase 1: Codebase Analysis

Before writing any HTML, deeply understand the codebase. Read all the key files, trace the data flows, identify the main components, and map how they communicate. Thoroughness here pays off -- the more you understand, the better the walkthrough.

**What to extract:**
- The main components (modules, services, worksheets, classes) and their responsibilities
- The primary user journey (what happens when someone uses the tool end-to-end)
- Key data flows and communication patterns
- Clever engineering patterns (caching, error handling, validation, etc.)
- Known quirks, gotchas, or fragile areas (visible in comments or git history)
- The tech stack and why each piece was chosen

**Figure out what the tool does yourself** by reading the README, entry points, and UI code. Don't ask the user to explain -- they may not know either. The walkthrough should open by explaining what the tool does in plain language before diving into how it works. The first section should start with something concrete: "When you open this workbook and click Generate, here's what happens behind the scenes."

### Phase 2: Walkthrough Structure

Structure the walkthrough as 5-8 sections. The arc always starts from what the reader already knows (the tool's purpose and behavior) and moves toward what they don't (the code underneath). Think of it as zooming in: start wide with the big picture, then progressively peel back layers.

| Section Position | Purpose | What the reader gets |
|---|---|---|
| 1 | "Here's what this tool does" | Plain-language overview of the tool's purpose, who uses it, and what it produces. Start with the product, then trace one core action into the code. |
| 2 | Meet the building blocks | Map of the key components -- files, modules, sheets, services. The reader can now point to where things live. |
| 3 | How the pieces connect | Data flow between components. The reader now understands what talks to what and in what order. |
| 4 | External dependencies | APIs, databases, external files, services. The reader knows what's internal vs. external and where failures might come from. |
| 5 | The important details | Key patterns, validation logic, error handling, edge cases. The reader now understands the nuance. |
| 6 | When things go wrong | Common failure modes, error messages, and where to look when something breaks. Debugging intuition. |
| 7 | The full picture | Architecture summary, decision log, and where to go next. The reader can now talk about this tool confidently. |

Not every codebase needs all 7. A simple script might only need 4-5 sections. A complex multi-service app might need 8. Adapt the structure to the codebase's complexity.

**The key principle:** Every section should leave the reader knowing something useful they didn't know before. If a section doesn't help someone understand, troubleshoot, or discuss the tool better, cut it or reframe it.

**Each section should contain:**
- 3-6 screens (sub-sections that flow within the section)
- At least one code-with-English translation
- At least one interactive or visual element (animation, diagram, flow, or expandable detail)
- Practical callout boxes for important context ("Why this matters" / "Good to know" / "Watch out")
- A metaphor or analogy that grounds the technical concept in everyday terms -- but NEVER reuse the same metaphor across sections

**Mandatory interactive elements (every walkthrough must include ALL of these):**
- **Group Chat Animation** -- at least one. The iMessage-style conversations between components are one of the most engaging ways to show how parts of a system interact.
- **Data Flow Animation** -- at least one. Step-by-step visualization of data moving between components. If the codebase has any request/response pattern or multi-step process, animate it.
- **Code to English Translation Blocks** -- at least one per section (non-negotiable). Real code on the left, plain English on the right.
- **Glossary Tooltips** -- on every technical term, first use per section.

Other interactive elements (architecture diagrams, layer toggles, visual file trees, step cards, etc.) are optional and should be added when they fit. But the four above must ALWAYS be present.

**Do NOT present the structure for approval -- just build it.** The user wants a walkthrough, not a planning document. Design the structure internally, then go straight to generating the HTML.

### Phase 3: Build the Walkthrough

Generate a single HTML file with embedded CSS and JavaScript. Read `references/design-system.md` for the complete CSS design tokens (Higginbotham-branded), typography, and color system. Read `references/interactive-elements.md` for implementation patterns of every interactive element type.

**Build order (task by task):**

1. **Foundation first** -- HTML shell with all sections (empty), complete CSS design system, navigation bar with progress tracking, scroll-snap behavior, keyboard navigation, scroll-triggered animations, and Higginbotham header/footer branding. After this step, you should have a working skeleton you can scroll through.

2. **One section at a time** -- Fill in each section's content, code translations, and interactive elements. Don't try to write all sections in one pass -- quality drops. Build Section 1, verify it works, then Section 2, etc.

3. **Polish pass** -- After all sections are built, do a final pass for transitions, mobile responsiveness, visual consistency, and brand compliance.

**Critical implementation rules:**
- The file must be completely self-contained (only external dependency: Google Fonts CDN for JetBrains Mono in code blocks)
- Use CSS `scroll-snap-type: y proximity` (NOT `mandatory` -- mandatory traps users in long sections)
- Use `min-height: 100dvh` with `100vh` fallback for sections
- Only animate `transform` and `opacity` for GPU performance
- Wrap all JS in an IIFE, use `passive: true` on scroll listeners, throttle with `requestAnimationFrame`
- Include touch support for any drag interactions, keyboard navigation (arrow keys), and ARIA attributes

**Higginbotham branding requirements:**
- Navy header bar with white Higginbotham logo (SVG inline) and walkthrough title
- Navy footer bar with copyright and page context
- All headings in Navy, body text in Steel Blue
- Coral used sparingly for emphasis and important callouts only
- Sharp corners everywhere -- no rounded corners on any element (tables, cards, callouts, badges, code blocks)
- No drop shadows, no gradients -- flat design, hierarchy through color and spacing
- Arial as the primary typeface for all text (JetBrains Mono for code blocks only)
- See `references/design-system.md` for the full token system

**Logo integration:**
- The Higginbotham logo SVG should be embedded inline in the header bar
- Use the Standard White logo variant for the dark Navy header
- Use the Monogram Navy variant as a subtle watermark (5-8% opacity) on the title/hero section
- Logo SVGs are available in the project's logo kit markdown file. If no logo kit is available in the project, check for one in `/mnt/skills/user/codebase-to-course/references/` or ask the user to provide it.
- If no logo is available at all, use a text-only "Higginbotham" wordmark in the header styled per brand guidelines

### Phase 4: Review and Open

After generating the walkthrough HTML file, open it in the browser for the user to review. Walk them through what was built and ask for feedback on content, design, and interactivity.

---

## Content Philosophy

These principles are what separate a great walkthrough from a generic doc dump. They should guide every content decision:

### Tone: Knowledgeable Coworker, Not Professor

The walkthrough should read like a smart colleague explaining the tool to you. Direct, clear, occasionally dry or witty, but never condescending. No quiz language ("test your understanding," "check your knowledge," "can you figure out..."). No gold stars, no scores, no grading. The reader is an adult professional -- treat them like one.

**Good tone examples:**
- "This is where the magic happens -- when you click Generate, this function fires and kicks off the whole pipeline."
- "The naming here is a bit misleading. Despite being called `processAll`, it actually only handles the first sheet."
- "If you're wondering why this exists: it's a workaround for a Smartsheet API limitation."

**Bad tone examples:**
- "Now let's test what you've learned!" (quiz framing)
- "Can you guess what happens next?" (condescending)
- "Great job making it this far!" (patronizing)

### Progressive Depth: Wide to Narrow

The walkthrough starts at 30,000 feet and zooms in. This mirrors how people naturally want to learn about something: "What is it? What does it do? OK, how does it work? Show me the details."

| Depth Level | What the reader sees | Example |
|---|---|---|
| Overview | What the tool does, who uses it, what it produces | "This Excel workbook converts insurance census files between wide and long formats." |
| Architecture | The main pieces and how they connect | "There are 5 key worksheets: Admin, Raw_Data, File_Selector, Term_Editor, and Audit." |
| Mechanics | How each piece works internally | "The Admin sheet uses E6 as a format selector dropdown. When you change this, it triggers the conversion logic." |
| Details | Edge cases, validation, error handling | "If a dependent block has an empty SSN, the tool generates a synthetic one using the prefix pattern in Row 3." |

Each section should land at one of these depth levels and stay there. Don't oscillate between overview and details within the same section -- that's disorienting.

### Show, Don't Tell -- Aggressively Visual

People's eyes glaze over text blocks. The walkthrough should feel closer to an infographic than a manual.

**Text limits:**
- Max **2-3 sentences** per text block. If you're writing a fourth sentence, stop and convert it to a visual instead.
- Every screen must be **at least 50% visual** (diagrams, code blocks, cards, animations, badges).

**Convert text to visuals:**
- A list of 3+ items --> **cards with icons** (feature cards, component cards)
- A sequence of steps --> **flow diagram with arrows** or **numbered step cards**
- "Component A talks to Component B" --> **animated data flow** or **group chat visualization**
- "This file does X, that file does Y" --> **visual file tree with annotations** or **icon + one-liner badges**
- Explaining what code does --> **code-to-English translation block** (not a paragraph *about* the code)
- Comparing two approaches --> **side-by-side columns** with visual contrast

**Visual breathing room:**
- Use generous spacing between elements
- Alternate between full-width visuals and narrow text blocks to create rhythm
- Every section should have at least one "hero visual" -- a diagram, animation, or interactive element that dominates the screen and teaches the core concept at a glance

### Code to English Translations

Every code snippet gets a side-by-side plain English translation. Left panel: real code from the project with syntax highlighting. Right panel: line-by-line plain English explaining what each line does. This is the single most valuable element for non-technical readers.

**Critical: No horizontal scrollbars on code.** All code must use `white-space: pre-wrap` so it wraps instead of scrolling.

**Critical: Use original code exactly as-is.** Never modify, simplify, or trim code snippets from the codebase. The reader should be able to open the real file and see the exact same code. Instead of editing code to make it shorter, *choose* naturally short, punchy snippets (5-10 lines) that illustrate the concept well.

### One Concept Per Screen

No walls of text. Each screen within a section teaches exactly one idea. If you need more space, add another screen -- don't cram.

### Metaphors First, Then Reality

Introduce every new concept with a metaphor from everyday life. Then immediately ground it: "In our code, this looks like..." The metaphor builds intuition; the code grounds it in reality.

**Critical: No recycled metaphors.** Each concept deserves its own metaphor that feels natural to *that specific idea*. If you catch yourself using the same metaphor twice, stop and rethink.

### Learn by Tracing

Follow what actually happens when someone uses the tool -- trace the data flow end-to-end. "When you click Generate, here's the journey your data takes..." This works because the reader has *already experienced the result* -- now they're seeing the machinery behind it.

### Practical Callout Boxes (Not Quizzes)

Instead of quizzes, use callout boxes that add practical value:

| Callout Type | Icon/Label | Purpose | Color Accent |
|---|---|---|---|
| **Why this matters** | 💡 WHY THIS MATTERS | Connects a technical detail to a practical outcome | Medium Blue |
| **Good to know** | 📌 GOOD TO KNOW | Useful context that isn't essential but helps | Steel Blue |
| **Watch out** | ⚠️ WATCH OUT | Known gotchas, fragile areas, common mistakes | Coral |
| **How you'd describe this** | 🗣️ HOW YOU'D DESCRIBE THIS | Gives the reader the exact vocabulary to use when talking about this with developers or AI tools | Green |

The "How you'd describe this" callout is particularly important. It gives the reader ready-made language: "If you needed to explain this to a developer, you'd say: 'The census mapper uses a wide-to-long pivot with synthetic SSN generation for dependents.'" This builds technical fluency without testing it.

### Glossary Tooltips -- No Term Left Behind

Every technical term (API, DOM, callback, middleware, etc.) gets a dashed-underline tooltip on first use in each section. Hover on desktop or tap on mobile to see a 1-2 sentence plain-English definition. The reader should never have to leave the page to Google a term.

**Be extremely aggressive with tooltips.** If there is even a small chance a non-technical person doesn't know a word, tooltip it. This includes:
- Software names they might not know (Smartsheet, Power Query, ReportLab, etc.)
- Developer terms (REPL, JSON, flag, CLI, API, SDK, etc.)
- Programming concepts (function, variable, dictionary, class, module, etc.)
- Infrastructure terms (PATH, pip, namespace, entry point, etc.)
- Acronyms -- ALWAYS tooltip acronyms on first use

**The vocabulary IS the learning.** Each tooltip should teach the term in a way that helps the reader USE it: "A **flag** is an option you add to a command to change its behavior -- like adding '--json' to get structured data instead of plain text."

**Cursor:** Use `cursor: pointer` on terms (not `cursor: help`). The question-mark cursor feels clinical -- a pointer feels clickable and inviting.

**Tooltip overflow fix:** Translation blocks and other containers with `overflow: hidden` will clip tooltips. The tooltip JS must use `position: fixed` and calculate coordinates from `getBoundingClientRect()` instead of relying on CSS `position: absolute`. Append tooltips to `document.body` rather than inside the term element.

---

## Design Identity

The visual design follows Higginbotham's brand system. Read `references/design-system.md` for the full token system, but here are the non-negotiable principles:

- **Higginbotham color palette**: Navy headers/headings, Steel Blue body text, Coral for emphasis only, Off-White for alternating sections
- **Arial typography**: Arial for all text. JetBrains Mono for code blocks only. No decorative fonts.
- **Sharp corners everywhere**: No rounded corners on any element -- tables, cards, callouts, badges, code blocks, buttons. This is a core brand signature.
- **Flat design**: No drop shadows, no gradients. Hierarchy comes from color and spacing.
- **Navy bookend bars**: Full-width Navy header and footer bars on the page, matching the document style guide
- **Generous whitespace**: Sections breathe. Max 3-4 short paragraphs per screen.
- **Alternating backgrounds**: Even/odd sections alternate between White and Off-White for visual rhythm
- **Dark code blocks**: IDE-style with syntax highlighting on deep charcoal background

---

## Gotchas -- Common Failure Points

These are real problems encountered when building walkthroughs. Check every one before considering a walkthrough complete.

### Tooltip Clipping
Translation blocks use `overflow: hidden` for code wrapping. If tooltips use `position: absolute` inside the term element, they get clipped by the container. **Fix:** Tooltips must use `position: fixed` and be appended to `document.body`. Calculate position from `getBoundingClientRect()`. This is the #1 bug that appears in every build.

### Not Enough Tooltips
The most common failure is under-tooltipping. Non-technical readers don't know terms like REPL, JSON, flag, entry point, PATH, pip, namespace, function, class, module, PR, E2E, or even software names like Blender/GIMP. **Rule of thumb:** if a term wouldn't appear in everyday conversation with a non-technical friend, tooltip it. Err heavily on the side of too many.

### Walls of Text
The walkthrough looks like a textbook instead of an infographic. This happens when you write more than 2-3 sentences in a row without a visual break. Every screen must be at least 50% visual. Convert any list of 3+ items into cards, any sequence into step cards or flow diagrams, any code explanation into a code-to-English translation block.

### Recycled Metaphors
Using "restaurant" or "kitchen" for everything. Every section needs its own metaphor that feels inevitable for that specific concept. If you catch yourself reaching for the same metaphor twice, stop and find one that fits the concept organically.

### Code Modifications
Trimming, simplifying, or "cleaning up" code snippets from the codebase. The reader should be able to open the real file and see the exact same code. Instead of editing code to be shorter, *choose* naturally short snippets (5-10 lines) from the codebase that illustrate the point.

### Scroll-Snap Mandatory
Using `scroll-snap-type: y mandatory` traps users inside long sections. Always use `proximity`.

### Section Quality Degradation
Trying to write all sections in one pass causes later sections to be thin and rushed. Build one section at a time and verify each before moving on.

### Missing Interactive Elements
A section with only text and code blocks, no interactivity. Every section needs at least one of: data flow animation, group chat, architecture diagram, visual file tree, expandable detail panel. These aren't decorations -- they're how non-technical readers actually process information.

### Rounded Corners
The Higginbotham brand uses sharp corners on everything. If you see `border-radius` anywhere other than on tooltip arrows or actor avatars in chat animations, remove it. This is a core brand signature.

### Quiz Language Creeping In
Any phrasing that sounds like a test: "Can you figure out...?", "What do you think happens?", "Test your understanding", "Check your knowledge." Remove all of it. This is a reference walkthrough, not a classroom exercise.

---

## Reference Files

The `references/` directory contains detailed implementation specs. Read them when you reach the relevant phase:

- **`references/design-system.md`** -- Complete CSS custom properties, Higginbotham color palette, typography scale, spacing system, animations, and branding specs. Read this before writing any CSS.
- **`references/interactive-elements.md`** -- Implementation patterns for every interactive element: code-to-English translations, group chat animations, message flow visualizations, architecture diagrams, callout boxes, pattern cards, visual file trees, numbered step cards, expandable detail panels. Read this before building any interactive elements.
