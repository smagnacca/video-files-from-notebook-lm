# Changelog — NotebookLM Presentation Library

All notable changes to this project are recorded here.
Format: `## [Date] — Summary` followed by categorized entries.

---

## [2026-03-30] — Initial Library Build & GitHub Setup

### 📚 Slide Library Inventory
- Catalogued **22 presentations** and **330 slides** from the "Video Files from Notebook LM" workspace folder
- Converted all 22 image-based PPTX files to PDF using LibreOffice for vision-based slide reading
- Extracted and structured slide content (titles, key points, slide types) for all presentations
- Tagged every slide with one of 15 slide type categories: `title_cover`, `hook`, `problem_statement`, `data_stat`, `concept_explanation`, `framework`, `case_study`, `client_profile`, `quote`, `story`, `ai_tool`, `exercise`, `engagement`, `conclusion`, `next_steps`, `cta`

### 📂 Presentations Catalogued (22 total)
1. The Hybrid Advisor: Hub and Spokes Model (15 slides)
2. The Detective's Handbook: Client Identity Uncovered (15 slides)
3. Storytelling in the Age of AI: From Confusion to Clarity (15 slides)
4. Storyselling in the Age of AI: The New Art of Deep Connection (15 slides)
5. Storytelling Your AI Advantage (15 slides)
6. The AI Storyseller (20 slides)
7. The Architect's Script (15 slides)
8. The Biology of Influence (14 slides)
9. The Biology of Selling (12 slides)
10. The Corporate Field Guide (14 slides)
11. The Hidden Architecture of Persuasion and Influence (16 slides)
12. The Hybrid Advantage (15 slides)
13. The Hybrid Advisor Horizon (15 slides)
14. The Neurobiology of StorySelling (15 slides)
15. The Risk and Hybrid Advisor Horizon (15 slides)
16. The Storyselling Code (17 slides)
17. The Translator's Playbook (18 slides)
18. Unfreezing the Sale (14 slides)
19. John Mitchell: A Client Profile (13 slides)
20. Modern Sales Performance (14 slides)
21. Storyselling: From Buffett to AI (14 slides)
22. Storyselling: Invest in Skills (14 slides)

### 🗂️ Files Created
- `SLIDE_INVENTORY.md` — Full searchable slide library (630 lines, 5 thematic categories, quick-search index)
- `RAPID_PRESENTATION_PROMPT.md` — Master prompt template for assembling custom presentations of any length, audience, and depth
- `slide_inventory_raw.json` — Machine-readable JSON database of all 330 slides
- `CHANGELOG.md` — This file

### 🐙 GitHub Setup
- Created private repo: [smagnacca/notebooklm-presentation-library](https://github.com/smagnacca/notebooklm-presentation-library)
- Pushed all 4 files (SLIDE_INVENTORY.md, RAPID_PRESENTATION_PROMPT.md, slide_inventory_raw.json, README.md) to repo
- Stored GitHub credentials in `.claude/github_config.json`
- Configured weekly automated backup every **Sunday at 9:00 AM** via scheduled task

### 🔧 Infrastructure
- GitHub token (Token 2 from Tokens 3.15.26.rtf) stored in `.claude/github_config.json`
- Netlify token also stored in config for future use
- Session memory saved to `.auto-memory/` (user profile, project state, workflow preferences, GitHub config)

---

## [Template for Future Entries]

<!--
## [YYYY-MM-DD] — Brief summary of session

### ➕ Added
- New presentations catalogued
- New files created

### ✏️ Updated
- Files modified (describe what changed)
- Slides re-tagged or corrected

### 🐙 GitHub
- Files pushed / synced
- Manual or auto backup notes

### 🗑️ Removed
- Any files deleted or deprecated

### 🔧 Infrastructure
- Config changes, token updates, schedule adjustments
-->

---

*This changelog follows a modified [Keep a Changelog](https://keepachangelog.com) format.*
*Repo: https://github.com/smagnacca/notebooklm-presentation-library*
