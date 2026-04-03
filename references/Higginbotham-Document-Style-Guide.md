# Higginbotham — Document Style Guide

> Universal design standards for Word documents, Excel workbooks, PDFs, presentations, and any branded deliverable.
> Source: higginbotham.com brand identity, corporate website styling.

---

## 1. Color Palette

### Primary

| Color | Hex | RGB | Usage |
|-------|-----|-----|-------|
| **Navy** | `#0A3255` | 10, 50, 85 | Headings, header/footer bars, table headers, primary brand surface |
| **Coral** | `#F05541` | 240, 85, 65 | CTAs, action items, emphasis, alerts, highlighted values |
| **Steel Blue** | `#465F82` | 70, 95, 130 | Body text, secondary labels, supporting copy |

### Secondary

| Color | Hex | RGB | Usage |
|-------|-----|-----|-------|
| **Medium Blue** | `#5596E1` | 85, 150, 225 | Informational highlights, charts, secondary accents |
| **Light Blue** | `#AAD7F5` | 170, 215, 245 | Soft backgrounds, decorative fills, chart secondary |
| **Green** | `#00B464` | 0, 180, 100 | Positive values, success states, approvals |

### Neutrals

| Color | Hex | RGB | Usage |
|-------|-----|-----|-------|
| **White** | `#FFFFFF` | 255, 255, 255 | Page backgrounds, card/cell backgrounds |
| **Off-White** | `#F5F7FA` | 245, 247, 250 | Alternating row/section backgrounds |
| **Medium Gray** | `#666666` | 102, 102, 102 | Captions, footnotes, metadata |
| **Dark Gray** | `#555555` | 85, 85, 85 | Tertiary text (use sparingly) |
| **Border Gray** | `#DDDDDD` | 221, 221, 221 | Table borders, dividers, form outlines |

### Rules

- **Never use pure black** (`#000000`) for text. Use Navy or Steel Blue.
- **Coral is reserved for emphasis and action** — overuse dilutes its impact.
- **Headings are always Navy.** No exceptions.
- **Body text is always Steel Blue** — warm and readable.
- On dark backgrounds (Navy, Steel Blue), use white text.

---

## 2. Typography

### Font

```
Arial
```

Fallback stack (digital contexts): `Arial, "Helvetica Neue", Helvetica, sans-serif`

No custom, decorative, or Google Fonts. Arial is the sole typeface across all document types. This ensures universal rendering on every system, printer, and PDF viewer.

### Type Scale

| Element | Size | Weight | Color | Letter Spacing | Case |
|---------|------|--------|-------|----------------|------|
| **Document Title** | 28–32pt | Bold | Navy | 0.25px | Title Case |
| **Section Heading (H1)** | 22–24pt | Bold | Navy | 0.25px | Title Case |
| **Subsection (H2)** | 16–18pt | Bold | Navy | 0.25px | Title Case |
| **Minor Heading (H3)** | 12–14pt | Bold | Navy | 0.25px | Title Case |
| **Body Text** | 11–12pt | Regular | Steel Blue | Normal | Sentence case |
| **Table Header** | 10–11pt | Bold | White (on Navy) or Gray (on Off-White) | 1.5px | UPPERCASE |
| **Table Data** | 10–11pt | Regular | Navy or Steel Blue | Normal | As appropriate |
| **Labels / Metadata** | 9–11pt | Bold | Medium Gray | 1.5px | UPPERCASE |
| **Footnotes / Legal** | 8–9pt | Regular | Medium Gray | Normal | Sentence case |

### Principles

- **Headings:** Title case, never fully uppercase.
- **Labels, badges, and column headers:** UPPERCASE with 1–1.5px letter-spacing. This is a core brand signature.
- **Body line height:** 1.6–1.75 for comfortable reading.
- **Weight hierarchy:** Bold (700) for headings and emphasis. Regular (400) for body. Avoid medium (500) or semibold (600).
- **Heading letter-spacing:** A subtle `0.25px` adds openness.

---

## 3. Page Setup

| Property | Value |
|----------|-------|
| **Paper Size** | US Letter (8.5" × 11") |
| **Margins** | 1" all sides (standard); 0.75" acceptable for data-heavy layouts |
| **Orientation** | Portrait default; Landscape for wide tables or dashboards |

---

## 4. Headers & Footers

### Page Header

- **Full-width Navy bar** (`#0A3255`) at top of every page.
- **Left:** Higginbotham logo (white/inverted) + document or department title, white, bold, 12–14pt.
- **Right:** Context line (date, version, confidentiality), white, 10pt, uppercase, letter-spacing 1px.
- **Bar height:** Approximately 0.6–0.75".

### Page Footer

- **Full-width Navy bar** at bottom.
- **Left:** "© 2026 Higginbotham" or confidentiality notice, white, 8pt.
- **Right:** "Page X of Y", white, 8pt.
- **Bar height:** Approximately 0.35–0.4".

This Navy "bookend" pattern (matching header and footer bars) anchors every page to the brand.

---

## 5. Tables

### Structure

- **No rounded corners** on any table element.
- **No drop shadows** or cell elevation.
- **Zebra striping:** Alternate rows between White and Off-White (`#F5F7FA`).
- **Row borders:** 1pt solid Border Gray (`#DDDDDD`).
- **Header border:** 2pt solid below header row for emphasis.
- **Cell padding:** 8–10pt vertical, 10–12pt horizontal.

### Header Row

- **Background:** Navy `#0A3255` (primary tables) or Off-White `#F5F7FA` (secondary/nested tables).
- **Text:** White on Navy; Medium Gray on Off-White.
- **Style:** 10pt, Bold, UPPERCASE, letter-spacing 1.5px.

### Data Formatting

| Data Type | Style |
|-----------|-------|
| Text values | 10–11pt, Regular, Steel Blue |
| Currency / numbers | 11pt, Bold, Navy. Right-aligned. |
| Positive / success values | Bold, Green `#00B464` |
| Negative / warning values | Bold, Coral `#F05541` |
| Informational highlights | Bold, Medium Blue `#5596E1` |
| Null / empty | "—" in Medium Gray |

---

## 6. Excel-Specific Guidance

### Worksheet Tab Colors

- **Primary data tabs:** Navy `#0A3255`
- **Summary/dashboard tabs:** Coral `#F05541`
- **Reference/lookup tabs:** Medium Gray `#666666`

### Cell Formatting

- **Header row:** Navy fill, white bold text, UPPERCASE, freeze panes below header.
- **Data area:** White fill with Off-White alternating rows. 1pt Border Gray gridlines.
- **Totals / summary row:** Off-White fill with bold Navy text. Top border 2pt Navy.
- **Input cells** (user-editable): Light Blue fill (`#AAD7F5`) or light yellow to distinguish from calculated cells.
- **Column widths:** Auto-fit to content with 10–15% padding. Avoid truncated text.

### Named Ranges & Styles

- Define a consistent set of Excel cell styles: "Higg Header," "Higg Body," "Higg Currency," "Higg Negative," "Higg Total."
- Currency format: `$#,##0` (no decimals) for summary values; `$#,##0.00` for detail.
- Negative numbers: Coral-colored text, no parentheses (unless financial convention requires them).

---

## 7. Section Backgrounds & Visual Rhythm

The brand achieves hierarchy through **alternating background colors**, not borders or shadows. Apply this in all document types:

| Section Type | Background | Text |
|-------------|-----------|------|
| Header / Footer bars | Navy `#0A3255` | White |
| Summary / KPI bands | Steel Blue `#465F82` | White |
| Primary content | White `#FFFFFF` | Steel Blue (body), Navy (headings) |
| Alternating sections | Off-White `#F5F7FA` | Steel Blue (body), Navy (headings) |
| High-impact callouts | Coral `#F05541` | White (use very sparingly) |

Transition between sections by changing the background color — not by adding borders, horizontal rules, or extra whitespace.

---

## 8. Callout Boxes

For key takeaways, notes, or action items:

- **Background:** Off-White `#F5F7FA` (standard) or very light coral for urgent items.
- **Left accent border:** 3–4pt solid Coral (action) or Medium Blue (informational).
- **No rounded corners.**
- **Padding:** 12–16pt all sides.
- **Label:** "KEY TAKEAWAY" / "NOTE" / "ACTION REQUIRED" — 9pt, Bold, UPPERCASE, 1.5px letter-spacing, colored to match the accent border.
- **Body:** 11pt, Steel Blue, regular weight.

---

## 9. Charts & Data Visualization

### Color Sequence

Use this order for multi-series charts: Navy → Coral → Medium Blue → Green → Light Blue → Steel Blue.

For single-metric charts, use Navy as the primary bar/line color with Coral for emphasis.

### Styling

- **Axis labels:** 9pt, Medium Gray.
- **Data labels:** 10pt, Bold, Navy.
- **Grid lines:** 0.5pt, Border Gray `#DDDDDD`. Horizontal only (remove vertical grid lines).
- **Bar/column shapes:** Sharp-cornered rectangles. Never rounded.
- **No 3D effects, no gradients, no decorative fills.**
- **Chart background:** White or transparent. No colored chart areas.
- **Legend:** 9pt, Medium Gray, positioned below or to the right.

---

## 10. Status Indicators & Badges

For inline status tags, labels, or indicators:

- **Shape:** Small rectangles, sharp corners. No pills, no circles.
- **Sizing:** 4pt vertical padding, 8–10pt horizontal.
- **Text:** 8–9pt, Bold, UPPERCASE, white on colored background.
- **Colors by meaning:**

| Status | Background | Text |
|--------|-----------|------|
| Approved / Complete | Green `#00B464` | White |
| Pending / In Review | Medium Blue `#5596E1` | White |
| Action Required | Coral `#F05541` | White |
| Neutral / Info | Off-White `#F5F7FA` | Steel Blue |

Square indicator dots (not circles) can substitute where badges are too large: 6–8px, same color mapping.

---

## 11. Logo Usage

| Context | Version | Size |
|---------|---------|------|
| Document header (dark background) | White/inverted monogram | 0.35–0.4" tall |
| Document header (light background) | Navy monogram | 0.35–0.4" tall |
| Cover page | Full lockup (monogram + wordmark) | 1–1.5" wide |
| Watermark | Navy monogram at 5–8% opacity | Centered, ~3" |

- **Clear space:** Minimum 0.25" padding around the logo on all sides.
- **Never stretch, rotate, recolor, or add effects to the logo.**

---

## 12. Borders & Dividers

- **Primary border:** 1pt solid Border Gray `#DDDDDD`.
- **Emphasis border:** 2pt solid Navy `#0A3255` (used below table headers, above totals).
- **Accent border:** 3–4pt solid Coral or Medium Blue (callout boxes only).
- **Avoid heavy borders.** When in doubt, use background color changes instead of lines.
- **Vertical dividers:** Use sparingly. 1pt Border Gray if needed in multi-column layouts.

---

## 13. Spacing & Alignment

| Element | Spacing |
|---------|---------|
| After document title | 24–30pt |
| Before section heading | 24pt |
| After section heading | 12pt |
| Between body paragraphs | 8–10pt |
| Table cell padding | 8–10pt vertical, 10–12pt horizontal |
| Before/after tables | 16–20pt |
| Before/after callout boxes | 16pt |

- **Left-align** all body text and headings. No center-aligned body copy.
- **Right-align** all numeric/currency values in tables.
- **Center-align** table headers only when the column contains short, uniform data.

---

## 14. File Naming Convention

```
Higginbotham_[Department-or-Project]_[Document-Name]_[Date].ext
```

Examples:
```
Higginbotham_HCF_Q4-2025-Board-Report.pdf
Higginbotham_HCF_Grant-Approval-List.xlsx
Higginbotham_Marketing_Brand-Guidelines.docx
Higginbotham_EB_Open-Enrollment-Summary_2026.pdf
```

- Use hyphens within name segments, underscores between segments.
- Date format: YYYY or QN-YYYY.
- No spaces in filenames.

---

## 15. Design Don'ts

| Rule | Reason |
|------|--------|
| ❌ No rounded corners | Sharp edges are the brand signature — on tables, buttons, badges, charts, callouts, everything |
| ❌ No drop shadows | Flat design only. Hierarchy comes from color and spacing |
| ❌ No gradients | Solid colors only on all backgrounds and fills |
| ❌ No black text | Always Navy `#0A3255` or Steel Blue `#465F82` |
| ❌ No decorative fonts | Arial only, all weights |
| ❌ No uppercase headings | Uppercase is for labels, table headers, and CTAs only |
| ❌ No centered body text | Left-align everything except short table cell values |
| ❌ No heavy animation/transitions | Documents should be clean and static (applies to PowerPoint) |
| ❌ No clip art or stock icons | Use simple geometric shapes or the brand icon set if available |
