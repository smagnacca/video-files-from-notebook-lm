# 🚀 Rapid Presentation Builder — Prompt Template
### Scott Magnacca | Storyselling & AI Advisor Library

> **How to use:** Copy the prompt below, fill in the `[BRACKETS]`, and paste it to Claude in a new session.
> Claude will reference the SLIDE_INVENTORY.md file in your workspace to assemble the best slides for your needs.

---

## THE MASTER PROMPT

```
I need you to build a custom PowerPoint presentation by selecting and assembling the best slides from my slide library.

**Reference file:** Use the SLIDE_INVENTORY.md in my workspace folder ("Video Files from Notebook LM") as your source material. This contains 330 slides across 22 presentations.

---

### PRESENTATION BRIEF

**Topic / Goal:** [e.g., "Introduce storyselling to a group of financial advisors" / "Make the case for AI adoption in wealth management" / "Workshop on client psychology and persuasion"]

**Audience:** [e.g., "Regional sales directors, skeptical of AI" / "New financial advisors, 2-5 years experience" / "C-suite executives at a financial firm" / "MBA students at Babson"]

**Length / Format:**
- [ ] Lightning Talk (5-7 slides, 10 minutes)
- [ ] Standard Presentation (12-15 slides, 30 minutes)
- [ ] Deep Dive Workshop (20-25 slides, 60-90 minutes)
- [ ] Full Training Program (30+ slides, half-day or full-day)

**Depth of Content:**
- [ ] Introductory — big ideas, simple frameworks, accessible language
- [ ] Intermediate — methodology + research + practical tools
- [ ] Advanced — full neuroscience, deep frameworks, case studies, exercises

**Tone:**
- [ ] Inspirational / Motivational
- [ ] Educational / Instructional
- [ ] Provocative / Challenging assumptions
- [ ] Conversational / Workshop style

---

### CONTENT STRUCTURE (Required sections — adjust depth based on length)

Please build the presentation in this arc:

1. **HOOK** (1-2 slides)
   - Attention-grabbing opening: a counterintuitive stat, a bold claim, or a compelling question
   - Make the audience feel the problem before showing the solution

2. **THE 2-3 KEY QUESTIONS** (1 slide)
   - State the central questions this presentation will answer
   - These become the "spine" of the narrative

3. **THE NARRATIVE** — Supporting Research & Content (varies by length)
   - Core concepts explained with frameworks
   - Data and statistics that validate the approach
   - The neuroscience or psychology behind the ideas (if relevant)
   - AI tools and technology (if relevant)

4. **REAL STORIES & CASE STUDIES** (1-3 slides depending on length)
   - Client profiles or real-world examples
   - Make it tangible and relatable to the audience

5. **AUDIENCE ENGAGEMENT** (1-2 slides)
   - Interactive exercise, reflection prompt, or discussion question
   - Reinforce the core idea through participation

6. **CONCLUSION** (1-2 slides)
   - Synthesize the key takeaways
   - Leave them with one unforgettable insight

7. **NEXT STEPS / CALL TO ACTION** (1 slide)
   - Specific, actionable next steps
   - What they should DO in the next 24-48 hours

---

### SPECIFIC CONTENT PREFERENCES (Optional)

**Must include these topics:** [e.g., "neuroscience of trust", "NotebookLM demo", "client identity framework"]

**Avoid these topics:** [e.g., "robo-advisor statistics are outdated", "skip the SpaceX analogy"]

**Preferred presentations to draw from:** [e.g., "prioritize slides from The Biology of Selling and Unfreezing the Sale"]

**Audience interaction style:** [e.g., "they are skeptical so build credibility before asking for participation" / "they love exercises, include 2-3"]

---

### OUTPUT INSTRUCTIONS

For each slide selected, provide:
1. **Slide number** and **source presentation**
2. **Why this slide was chosen** for this specific audience/goal
3. **Suggested modifications** (tone adjustments, stats to update, examples to swap)
4. A **complete slide outline** with title, 3-5 bullet points, and any suggested visuals

At the end, provide:
- The **complete running order** with a one-line description of each slide
- A **presenter's narrative guide** — 1-2 sentences per slide explaining what to say and how to transition
- **Estimated timing** per section
- **3 audience engagement moments** with specific questions to ask
```

---

## QUICK REFERENCE: TOPIC → PRESENTATION MAPPING

Use this to guide Claude on which source material to prioritize:

| If your topic is... | Draw primarily from... |
|---------------------|------------------------|
| Storyselling 101 / Introduction | The Storyselling Code, The AI Storyseller, Unfreezing the Sale |
| AI Tools for Advisors | Hybrid Advisor Hub & Spokes, Storytelling Your AI Advantage, Storyselling & AI Sales Mastery |
| Neuroscience of Persuasion | Biology of Selling, Biology of Influence, Neurobiology of StorySelling |
| Client Psychology & Trust | Client Identity Uncovered, John Mitchell Profile, Hidden Architecture of Persuasion |
| Hybrid Advisor Model | Hybrid Advisor Horizon, Hybrid Advantage, Risk & Hybrid Advisor Horizon |
| Financial Services Context | Storyselling Clarity Finance, Modern Sales Performance, Corporate Field Guide |
| Storytelling Frameworks | Architect's Script, Translator's Playbook, Storyselling From Buffett to AI |
| Skill Development | Storyselling Invest in Skills, Modern Sales Performance |

---

## SLIDE COUNT GUIDE BY PRESENTATION LENGTH

| Format | Total Slides | Hook | Questions | Narrative | Stories | Engagement | Conclusion | CTA |
|--------|-------------|------|-----------|-----------|---------|------------|------------|-----|
| Lightning Talk (10 min) | 5–7 | 1 | 1 | 2 | 0 | 0 | 1 | 1 |
| Standard (30 min) | 12–15 | 2 | 1 | 5–6 | 1–2 | 1 | 2 | 1 |
| Workshop (60–90 min) | 20–25 | 2 | 1 | 8–10 | 2–3 | 2–3 | 2 | 2 |
| Full Training (half-day) | 30–40 | 2–3 | 1–2 | 14–18 | 3–4 | 4–5 | 3 | 2–3 |

---

## EXAMPLE FILLED PROMPT (Copy & Adapt)

```
I need you to build a custom PowerPoint presentation from my slide library.

Reference file: SLIDE_INVENTORY.md in my workspace folder.

PRESENTATION BRIEF:
- Topic: How storyselling and AI are transforming the financial advisor's role
- Audience: 40 regional financial advisors, experienced (10+ years), somewhat skeptical of AI hype, motivated by client relationships
- Length: Standard Presentation (12-15 slides, 30 minutes)
- Depth: Intermediate
- Tone: Provocative / Challenging assumptions — open with a stat that disrupts their comfort zone

CONTENT STRUCTURE:
1. HOOK: Open with a surprising statistic about AI replacing basic advisory tasks
2. KEY QUESTIONS:
   - Why is basic financial advice being commoditized?
   - What do clients actually buy when they hire an advisor?
   - How do you become irreplaceable?
3. NARRATIVE: Neuroscience of trust, storyselling framework, AI as a tool (not a threat)
4. STORIES: One client profile showing identity-based selling in action
5. ENGAGEMENT: "What's your unique story?" reflection exercise
6. CONCLUSION: The Hybrid Advisor model — human intelligence + AI leverage
7. CTA: 3 actions to take this week to begin building their storyselling practice

SPECIFIC PREFERENCES:
- Must include: the oxytocin/trust neuroscience, at least one "before and after" story slide
- Draw from: Biology of Selling, Hybrid Advisor Hub & Spokes, Unfreezing the Sale, Client Identity Uncovered
- Avoid: anything too academic or jargon-heavy — this audience is practical

Please output the full slide-by-slide plan with presenter notes and timing.
```

---

## SESSION MEMORY NOTE

This inventory and prompt template are saved to your workspace. In any future session, simply tell Claude:

> *"Use the SLIDE_INVENTORY.md and RAPID_PRESENTATION_PROMPT.md in my 'Video Files from Notebook LM' folder to build me a presentation about [topic]."*

Claude will have everything needed to assemble a custom, audience-specific presentation in minutes.
