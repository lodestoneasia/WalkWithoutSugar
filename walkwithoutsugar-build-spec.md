# WalkWithoutSugar — Build Spec & Token Playbook

**Purpose of this file.** This is the single source of truth for the site. Paste it (or point an AI tool at it) at the start of any build session so you never have to re-explain the project. Everything the builder needs — stack, design tokens, section order, copy slots, rules — is here.

**Status:** v1 draft. Items in `[[double brackets]]` are placeholders **you** must fill before building. Do not let any AI invent them — invented facts about a health program are a real liability.

---

## 0. Project at a glance

| Field | Value |
|---|---|
| Name | WalkWithoutSugar |
| Type | Health program / coaching |
| Deliverable | One-page landing site |
| Stack | Plain HTML + CSS. No framework, no build step, no npm. |
| Files | `index.html`, `style.css`, `/assets/` (images), `favicon.svg` |
| Primary goal | Visitor books a call / joins the waitlist |
| Secondary goal | Visitor understands the method in under 30 seconds |
| Hosting | Netlify, Cloudflare Pages, or GitHub Pages (drag-and-drop, free) |

### Facts to fill in before any build session
- `[[One-line description of the program]]`
- `[[Who it is for — e.g. adults 40+ with prediabetes]]`
- `[[Program length and format — e.g. 12 weeks, weekly 1:1 calls + WhatsApp support]]`
- `[[Price or "price on call"]]`
- `[[Founder name + credentials]]`
- `[[Real testimonials — name, one line, permission obtained]]`
- `[[Booking link — Calendly / WhatsApp / form endpoint]]`
- `[[Contact email + business location for the footer]]`

---

## 1. Hard rules for whoever builds this

These exist to keep the site fast, cheap, and easy to change.

1. **Two files only.** All CSS lives in `style.css`. All markup in `index.html`. No JS unless a section below explicitly requires it (only the FAQ accordion and mobile nav do — both under 20 lines).
2. **No frameworks.** No Tailwind, no Bootstrap, no React, no build tooling. Nothing that requires `npm install`.
3. **CSS variables for everything.** Every colour, font size, and spacing value comes from the token list in §2. Never hardcode a hex or a pixel value in a rule.
4. **Mobile first.** Write base styles for a 375px screen. Add exactly **one** breakpoint: `@media (min-width: 768px)`. Do not add more.
5. **No invented claims.** No health outcomes, statistics, testimonials, or credentials that aren't in the filled-in placeholders above. Medical claims must be hedged ("many clients report…", not "reverses diabetes").
6. **Semantic HTML.** `<header> <main> <section> <footer>`, one `<h1>`, headings in order. Every image needs real `alt` text.
7. **Self-hosted or system fonts.** Google Fonts via `<link>` is acceptable; nothing else external. No analytics, no chat widgets, no tracking pixels in v1.
8. **Performance budget.** Total page under 500KB. Images exported as WebP, max 1600px wide, `loading="lazy"` on everything below the fold.

---

## 2. Design system

### Palette

The mood is *calm clinical warmth* — trustworthy but not a hospital. Deep green carries the "walk / outdoors / health" idea; the clay accent keeps it human.

```css
:root {
  /* Brand */
  --green-900: #12301f;   /* headings, footer bg */
  --green-700: #1d5137;   /* primary buttons, links */
  --green-500: #2f7d55;   /* hover states */
  --green-100: #e4efe7;   /* tinted section backgrounds */

  /* Accent — use sparingly, max 2 places per screen */
  --clay-600:  #b8552f;
  --clay-100:  #f7e9e2;

  /* Neutrals */
  --ink:       #17211c;   /* body text */
  --ink-muted: #5b6a62;   /* secondary text */
  --line:      #dfe5e1;   /* hairline borders */
  --paper:     #fbfaf7;   /* page background — warm off-white, NOT pure white */
  --white:     #ffffff;   /* cards */
}
```

**Contrast:** body text `--ink` on `--paper` and white text on `--green-700` both clear WCAG AA. Never put `--clay-600` text on `--green-100`.

### Type

```css
:root {
  --font-display: "Fraunces", Georgia, "Times New Roman", serif;
  --font-body:    "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;

  --step--1: 0.9rem;    /* captions, labels */
  --step-0:  1.0625rem; /* body — 17px, generous for a 40+ audience */
  --step-1:  1.3rem;    /* lead paragraph, card titles */
  --step-2:  1.75rem;   /* h3 */
  --step-3:  2.25rem;   /* h2 */
  --step-4:  clamp(2.5rem, 6vw, 3.75rem); /* h1 */
}
```

- Display font for `h1`, `h2`, and pull quotes only. Everything else is body font.
- Body line-height `1.65`. Heading line-height `1.15`.
- Max line length `65ch` for any paragraph. This is the single biggest readability win.

### Spacing & shape

```css
:root {
  --space-xs: 0.5rem;  --space-sm: 1rem;   --space-md: 1.75rem;
  --space-lg: 3rem;    --space-xl: 5rem;   --space-2xl: 7rem;

  --radius:    12px;
  --radius-lg: 20px;
  --shadow:    0 1px 2px rgba(23,33,28,.06), 0 8px 24px rgba(23,33,28,.06);
  --maxw:      1120px;
  --maxw-text: 65ch;
}
```

Section vertical padding: `--space-xl` on mobile, `--space-2xl` on desktop. Consistent rhythm matters more than any individual value.

### Components

**Button (primary)** — `--green-700` bg, white text, `--radius`, padding `0.9rem 1.6rem`, font-weight 600, no uppercase, no letter-spacing tricks. Hover: `--green-500`. Focus: 3px `--clay-600` outline with 2px offset. Never remove focus rings.

**Button (secondary)** — transparent bg, `--green-700` text, 1.5px `--green-700` border.

**Card** — `--white` bg, 1px `--line` border, `--radius-lg`, padding `--space-md`, `--shadow`. No hover animation.

**Section label** — small uppercase `--step--1` text in `--ink-muted`, letter-spacing `0.08em`, sits above each `h2`.

### Motion

One rule only: `transition: background-color .18s ease, border-color .18s ease;` on interactive elements. No scroll animations, no parallax, no fade-ins. Respect `prefers-reduced-motion`.

---

## 3. Page structure

Build in this order. Each section is one `<section>` with a stable `id`.

| # | id | Section | Job |
|---|---|---|---|
| 1 | — | Header | Logo left, anchor nav right, "Book a call" button |
| 2 | `hero` | Hero | Say what it is and who it's for. One CTA. |
| 3 | `problem` | The problem | Name the frustration the visitor already feels |
| 4 | `method` | How it works | 3 steps, numbered |
| 5 | `program` | What you get | Card grid, 4–6 items |
| 6 | `proof` | Results & stories | Real testimonials only |
| 7 | `about` | Who's behind it | Founder photo + credentials |
| 8 | `faq` | FAQ | 6–8 questions, accordion |
| 9 | `cta` | Final CTA | Repeat the booking action on green bg |
| 10 | — | Footer | Contact, socials, medical disclaimer, copyright |

### Section detail

**Header** — sticky, `--paper` bg with a `--line` bottom border once scrolled. Under 768px the anchor nav collapses; keep only the logo and the CTA button. Don't build a hamburger menu — a one-page site doesn't need one.

**Hero** — Two-column on desktop (text 55% / image 45%), stacked on mobile with text first.
- Eyebrow: who it's for → `[[For adults living with prediabetes / type 2 diabetes]]`
- `h1`: outcome-focused, max 9 words → `[[e.g. Walk more. Eat less sugar. Feel like yourself again.]]`
- Lead paragraph, 2 sentences, `--step-1`, max 50 words: what the program is and how long it takes.
- Primary CTA: `[[Book a free 15-minute call]]` + one line of reassurance under it ("No obligation. No sales pitch.").
- Image: a real photo of people walking outdoors, or the founder. **Not** a stock photo of a glucose meter.

**Problem** — Centred, narrow (`--maxw-text`). One `h2` plus 3 short paragraphs or 4 bullet lines naming the specific frustrations: conflicting advice, diets that don't stick, being told to "just eat better" with no plan. Empathy, not fear. Do not use scare statistics.

**Method** — `--green-100` background band. Three numbered steps in a row (stacked on mobile). Each: big numeral in `--font-display` `--green-700`, an `h3`, and two sentences. Suggested shape:
1. Assess — where you are now
2. Walk & swap — the daily practice
3. Sustain — keeping it after the program ends

**Program / What you get** — Card grid, `repeat(auto-fit, minmax(260px, 1fr))`. Each card: a simple inline SVG icon (24px, 1.5px stroke, `--green-700`), an `h3`, two lines. Cover: coaching calls, the walking plan, the food framework, messaging support, materials, and what happens after.

**Proof** — Two or three testimonial cards. Each: quote in `--step-1`, then name and one identifying detail. If you have fewer than two real testimonials, **delete this section entirely** rather than filling it with invented ones. A missing section is fine; a fake one is not.

**About** — Photo left, text right. Founder name, credentials, and a 3-sentence story about why this program exists. This section carries most of the trust load for a health offer, so make the photo a real one.

**FAQ** — `<details>` / `<summary>` elements styled with CSS. No JavaScript required. Questions to cover: Is this medical treatment? Do I need to be fit already? How much time per day? What if I can't walk far? Is it online or in person? What does it cost? What if it doesn't work for me?

**Final CTA** — Full-width `--green-900` band, white text, centred. Restate the offer in one sentence, repeat the button, add the reassurance line.

**Footer** — `--green-900`. Contact email, WhatsApp, socials, and this disclaimer in `--step--1`:

> WalkWithoutSugar provides lifestyle coaching and education. It is not medical advice and does not replace care from your doctor. Talk to your healthcare provider before changing medication, diet, or exercise routines.

---

## 4. Copy rules

- Second person. "You", not "clients" or "participants".
- Sentences under 20 words. Paragraphs under 3 sentences.
- No jargon without a plain-language gloss on first use.
- Every claim is either hedged or attributed. Ban: "cure", "reverse", "guaranteed", "proven to".
- Every CTA uses the same verb everywhere on the page. Pick one: *Book a call* **or** *Join the waitlist*. Not both.

---

## 5. Pre-launch checklist

- [ ] All `[[placeholders]]` replaced — search the source for `[[` to confirm zero remain
- [ ] Booking link works and goes to the right calendar
- [ ] Tested at 375px, 768px, 1440px
- [ ] Tab through the whole page — focus ring visible on every interactive element
- [ ] Images: WebP, under 200KB each, real alt text, `loading="lazy"` below the fold
- [ ] `<title>`, `<meta name="description">`, and Open Graph tags set
- [ ] Favicon present
- [ ] Medical disclaimer in footer
- [ ] Lighthouse: 95+ on Performance and Accessibility
- [ ] Works with JavaScript disabled (it should, entirely)

---

## 6. Token playbook — how to build this cheaply

The cost of AI-assisted building is driven by **how much context gets re-read**, not by how much you ask for. These are ranked by impact.

### The big four

**1. Never let the AI re-read the whole file to make a small change.**
This is where 80% of waste happens. Instead of "update the hero", say: *"In `style.css`, change `--green-700` to `#1d5137`. Don't read the rest of the file."* Name the file, name the token, name the line. A targeted edit costs a few hundred tokens; a "look at my site and improve it" costs tens of thousands and usually rewrites things you liked.

**2. One session per section, then stop.**
Long sessions get expensive on a curve, not a line — every new message re-sends the entire conversation so far. A session that builds the hero and stops costs a fraction of one that builds all ten sections, because the tenth section is paying to re-read the previous nine. Build hero → new session → build method → new session. This file is what makes that possible: each fresh session reads it and knows everything.

**3. Decide before you generate.**
Every "actually, make it blue instead" throws away work you already paid for. That's why §2 exists — the palette, type scale, and spacing are settled *here*, in cheap plain text, before anyone writes CSS. Changing a hex value in this doc costs nothing. Changing it after three sections are built costs a rebuild.

**4. Paste, don't attach.**
If you want a section changed, paste the 30 lines of that section into the chat rather than asking the AI to open and scan the file. You control exactly what enters context.

### Session recipe

Open a session with this shape:

> Read `walkwithoutsugar-build-spec.md`. Build **only** section 4 (Method) as HTML in `index.html` plus its CSS in `style.css`. Follow the tokens in §2 exactly. Don't touch other sections. Don't explain the code afterwards.

The last sentence matters more than it looks — explanation output is output you pay for and rarely read.

### Habits that quietly save a lot

- **Ask for diffs, not files.** "Show me just the lines that change" instead of reprinting 200 lines of HTML.
- **Turn off explanations.** Add "no commentary, code only" to build requests.
- **Batch your feedback.** Collect five fixes and send them in one message rather than five round trips — each round trip re-sends everything.
- **Kill dead threads.** If a session has gone in circles for three messages, start fresh with this doc rather than trying to steer it back. Restarting is almost always cheaper than recovering.
- **Keep images out of the AI's context.** Don't ask it to look at photos to write alt text; write the alt text yourself in one line each.
- **Do the copy in a plain doc first.** Write all the words in a text file, then hand them over for markup. Copywriting and coding in the same session means every copy tweak re-processes the code.
- **Say "don't refactor".** Unprompted cleanup of code you didn't ask about is a common and expensive default.

### What is genuinely worth spending on

Not everything should be minimised. Spend freely on: getting §2 and §3 right before building, one careful accessibility pass at the end, and the FAQ and disclaimer wording for a health offer. These are cheap in tokens and expensive to get wrong.

### Rough budget

| Task | Sessions | Notes |
|---|---|---|
| Fill in placeholders + write copy | 0 | Do this yourself, in a text editor |
| Skeleton + `:root` tokens + header/footer | 1 | Sets the foundation everything reuses |
| Sections 2–6 | 2–3 | Two sections per session, then stop |
| Sections 7–10 | 1–2 | |
| Accessibility + performance pass | 1 | Worth doing properly |
| Deploy | 0 | Drag the folder into Netlify |

Roughly 6–8 short sessions. The same site built in one sprawling conversation typically costs three to five times as much.

---

## 7. Change log

| Date | Change |
|---|---|
| 2026-08-25 | v1 — initial spec |

*Update this file whenever a decision changes. It is cheaper to keep this accurate than to re-explain the project.*
