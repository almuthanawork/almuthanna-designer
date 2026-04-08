# AlMuthanna Designer - LinkedIn Post Image Designer

## Trigger
`/design` or `/almuthanna-design`

Use when the user asks to design a LinkedIn post image, infographic, carousel, quote card, chart, comparison, or any visual content for LinkedIn.

## Knowledge Base
**MUST READ before any design task:**
`~/Desktop/المثنى — الهوية البصرية.md`

This file contains the complete brand identity, all 20 design styles, LinkedIn dimensions, typography scale, color system, RTL rules, safe zones, visual hooks, dark mode rules, and algorithm insights.

## Design Workflow

### Step 1: Analyze the Request

1. Read `~/Desktop/المثنى — الهوية البصرية.md` (full file, every time)
2. Determine from the user's request:
   - **Content type**: What information needs to be visualized?
   - **Design style**: Which of the 20 styles fits best? (see Section 6 of the guide)
   - **Format**: Single image (1080x1350 default), carousel PDF, or other?
   - **Layout pattern**: Which of the 3 layout patterns? (Section 7)
   - **Hook technique**: Which visual hook to apply? (Section 10)

3. If ambiguous, select the best match automatically. Do NOT ask the user to choose a style — pick the most effective one for the content.

### Step 2: Build HTML + CSS

Write a complete HTML file with these mandatory elements:

```html
<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
<meta charset="UTF-8">
<style>
  @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    width: {WIDTH}px;
    height: {HEIGHT}px;
    font-family: 'IBM Plex Sans Arabic', sans-serif;
    direction: rtl;
    overflow: hidden;
  }
</style>
</head>
<body>
  <!-- Design content here -->
</body>
</html>
```

**Iron Rules for HTML:**
1. `dir="rtl"` and `lang="ar"` on `<html>` — always
2. IBM Plex Sans Arabic via Google Fonts — the ONLY font
3. Fixed `width` and `height` on `body` matching the target dimensions
4. `overflow: hidden` on body — nothing bleeds out
5. All text alignment: `text-align: right` (never justify for Arabic)
6. No letter-spacing on Arabic text (breaks letter connections)
7. `line-height: 1.8` minimum for Arabic body text
8. No text smaller than 13px
9. Colors from the brand palette only (Section 3 of guide)
10. Flat design — no gradients, no box-shadows, no complexity
11. Keywords/highlights in gold `#E8C83C` — one per zone max
12. border-radius: 8-10px on columns/cards
13. Padding: 50-60px sides, 60-70px top, 40-60px bottom

### Step 3: Render with Playwright

```javascript
import { chromium } from 'playwright';

const browser = await chromium.launch();
const page = await browser.newPage();
await page.setViewportSize({ width: WIDTH, height: HEIGHT });

// Set content with font loading wait
await page.setContent(htmlContent, { waitUntil: 'networkidle' });

// Wait for fonts to load
await page.waitForFunction(() => document.fonts.ready);
await page.waitForTimeout(1000); // Extra safety for Arabic font rendering

// Screenshot
await page.screenshot({
  path: outputPath,
  type: 'png',
  fullPage: false
});

await browser.close();
```

**For Carousel PDF:**
```javascript
// Each slide is a separate HTML page
await page.pdf({
  path: outputPath,
  width: '1080px',
  height: '1350px',
  printBackground: true,
  pageRanges: undefined // all pages
});
```

### Step 4: Present to User

1. Save the PNG to a temporary path: `~/Desktop/design-drafts/draft-{timestamp}.png`
2. Show the image to the user
3. Wait for approval

### Step 5: Approval Loop

**If approved:**
- Move final PNG to `~/Desktop/design-final/{descriptive-name}.png`
- Save the HTML source alongside: `~/Desktop/design-final/{descriptive-name}.html`
- Delete all files in `~/Desktop/design-drafts/`
- Confirm delivery

**If rejected:**
- Take user's feedback notes
- OR auto-improve if user says "حسّنه" / "improve it"
- Modify the HTML accordingly
- Re-render with Playwright
- Return to Step 4

## Default Dimensions

| Format | Width | Height | When to Use |
|--------|-------|--------|-------------|
| Single post (default) | 1080 | 1350 | Standard LinkedIn post (4:5) |
| Square post | 1080 | 1080 | Multi-image posts |
| Carousel slide | 1080 | 1350 | Each slide of carousel PDF |
| Article cover | 1200 | 644 | LinkedIn article header |
| Link preview | 1200 | 627 | OG image for shared links |
| Newsletter cover | 1920 | 1080 | LinkedIn newsletter |
| Video thumbnail | 1280 | 720 | Video posts |
| Event cover | 1776 | 444 | LinkedIn events |

Default if unspecified: **1080x1350** (4:5 vertical — 32% more feed space)

## Design Style Quick Reference

Auto-select based on content type:

| Content Type | Recommended Style | Style # |
|-------------|-------------------|---------|
| Numbers/stats comparison | Column Comparison | 1 |
| Trend over time | Line Chart | 2 |
| Multiple categories data | Bar Chart | 3 |
| Single shocking stat | Stat Statement | 4 |
| Feature comparison | Cards | 5 |
| Before/after | Before/After | 6 |
| Myth busting | Myth vs Reality | 7 |
| Multi-criteria comparison | Comparison Matrix | 8 |
| Action items / tips | List/Checklist | 9 |
| Bold statement | Statement | 10 |
| Quote from someone | Quote Card | 11 |
| Historical / sequential | Timeline | 12 |
| How-to / tutorial | Step-by-Step | 13 |
| Strategic model | Framework | 14 |
| Multi-slide story | Carousel Storytelling | 15 |
| Annotated screenshot | Screenshot Annotation | 16 |
| Industry humor | Professional Meme | 17 |
| Personal story | Personal + Text | 18 |
| Dark aesthetic | Dark Mode | 19 |
| Tease / engagement bait | Curiosity Gap | 20 |

## Color Quick Reference

```
Primary Background:  #F5F0E6  (warm beige — 60%)
Text / Structure:    #3D3D3D  (charcoal — 30%)
Accent / Highlight:  #E8C83C  (gold — 10%)
Dark bar background: #2D2A26
Subtitle text:       #6B6B6B
Grid lines:          #D4CFC5
Secondary label:     #9A9590
Negative (optional): #D35050
Positive (optional): #3BA55C
White (on dark):     #FFFFFF
```

## Typography Quick Reference

```
H1 (main title):     55-72px, weight 700, line-height 1.2
H2 (subtitle):       36-44px, weight 600, line-height 1.3
Body text:            26-32px, weight 400, line-height 1.8+
Hero number:          80-160px, weight 700, line-height 1.1
Caption:              22-26px, weight 300, line-height 1.8+
Source/legend:        14-16px, weight 400
MINIMUM SIZE:         13px (absolute floor)
```

## RTL Checklist (verify before every render)

- [ ] `dir="rtl"` on `<html>`
- [ ] Text aligned right (never justify)
- [ ] No `letter-spacing` on Arabic
- [ ] `line-height >= 1.8` for body text
- [ ] Visual flow: top-right to bottom-left
- [ ] Directional icons flipped (arrows, chevrons)
- [ ] Chart axes: values increase right-to-left
- [ ] Logo position: top-right corner
- [ ] CTA position: bottom-left

## Quality Checklist (verify before presenting to user)

- [ ] Font loaded (IBM Plex Sans Arabic visible, not fallback)
- [ ] All text readable at 35% zoom (mobile simulation)
- [ ] Contrast ratio 4.5:1+ on all text
- [ ] No text in bottom 10% danger zone
- [ ] No text in top 120px of carousel slides
- [ ] Gold accent used on max 10% of area
- [ ] PNG-24 format for Arabic text designs
- [ ] File size under 2MB after compression
- [ ] Works on both light (#FFFFFF) and dark (#1B1F23) LinkedIn backgrounds
- [ ] Safe zone: 40-60px from all edges

## File Structure

```
~/Desktop/
├── design-drafts/          # Temporary drafts (deleted after approval)
│   └── draft-{timestamp}.png
├── design-final/           # Approved deliverables
│   ├── {name}.png          # Final image
│   └── {name}.html         # Source HTML
└── المثنى — الهوية البصرية.md  # Brand guide (read-only reference)
```

## Examples

### Example 1: User says "صمم لي بوست عن أهمية البراندنق"
→ Auto-select: Style #4 (Stat Statement) or Style #1 (Column Comparison)
→ Dimensions: 1080x1350
→ Hook: Number Anchoring with a compelling stat
→ Build HTML → Playwright → PNG → Show → Approve/Revise

### Example 2: User says "كاروسيل عن 5 خطوات لبناء علامة تجارية"
→ Auto-select: Style #15 (Carousel Storytelling) + Style #13 (Step-by-Step)
→ 7 slides: Hook + 5 steps + CTA
→ Each slide 1080x1350 → PDF
→ Show → Approve/Revise

### Example 3: User says "صورة اقتباس من بيتر دراكر"
→ Auto-select: Style #11 (Quote Card)
→ Dimensions: 1080x1080
→ Gold decorative quotation marks, centered text
→ Build → Render → Show → Approve/Revise

## Important Notes

- NEVER use any font other than IBM Plex Sans Arabic
- NEVER use SHOA'A (شعاع) brand colors — this is المثنى's personal brand
- NEVER use gradients, shadows, or 3D effects
- ALWAYS read the full identity file before designing
- ALWAYS render through Playwright (not just output HTML)
- ALWAYS show the PNG to the user before finalizing
- ALWAYS clean up drafts after approval
- For carousel: minimum swipe-through rate target is 35% (LinkedIn algorithm threshold)
