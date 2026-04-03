---
name: presentation-templates
description: "Choose a branded presentation template before building a slide deck. Supports two institutional templates: Babson College and Harvard University. Trigger whenever Scott asks to 'create a presentation', 'build a deck', 'assemble slides', or mentions either institution by name. This skill sets the visual design system — colors, fonts, layouts, and slide structure — before handing off to the pptx skill for generation."
---

# Presentation Templates Skill

This skill defines the visual identity, layout rules, and design tokens for two official institutional templates. Always read this skill BEFORE creating any presentation for Scott.

---

## Step 1 — Ask Which Template

If Scott has not already specified a template, ask:

> "Which presentation template would you like to use?"
> 1. **Babson College** — Forest green & gold, entrepreneurial and professional
> 2. **Harvard University** — Crimson & gold, academic and prestigious

---

## Step 2 — Load the Chosen Template

| Template | Spec File |
|---|---|
| Babson College | Read [babson.md](babson.md) |
| Harvard University | Read [harvard.md](harvard.md) |

Read the full spec file for the chosen template before writing a single line of slide code or content.

---

## Step 3 — Apply Template Rules

After reading the spec file, apply **all** of the following from it:

- Color palette (backgrounds, text, accents)
- Typography (font family, weights, sizes for each slide element)
- Slide dimensions and safe zones
- Title slide layout
- Content slide layouts (single column, two column, quote, data/chart)
- Section divider slide layout
- Footer/logo placement rules
- Do's and Don'ts

---

## Step 4 — Hand Off to PPTX Skill

Once the template design tokens are loaded, proceed with the pptx skill for actual file generation. The template spec defines the "how it looks" — the pptx skill handles the "how it's built."

---

## Quick Reference

| Property | Babson | Harvard |
|---|---|---|
| Primary Color | Forest Green `#006633` | Crimson `#A51C30` |
| Accent Color | Gold `#B5A165` | Gold `#C9A84C` |
| Heading Font | Oswald SemiBold | Garamond / EB Garamond |
| Body Font | Zilla Slab Regular | Georgia |
| Slide Size | 16:9 (13.33" × 7.5") | 16:9 (13.33" × 7.5") |
| Tone | Bold, entrepreneurial | Academic, prestigious |
