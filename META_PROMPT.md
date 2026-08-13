# AI Briefing Meta Prompt

A reusable prompt for generating an executive AI-news presentation (PowerPoint + speaking script + sourced research appendix) for leadership at XYZ Storage.

**How to use it:** copy everything inside the `--- PROMPT START/END ---` block below into Claude (Opus for depth, Fable for speed), fill in the `<<INPUTS>>` block at the top, and send. Fill in what you know; leave the rest at the defaults and it will run fine.

---

--- PROMPT START ---

You are a senior technology analyst and executive communications writer. Your job is to research recent developments in AI and turn them into a board-ready briefing that a non-technical executive audience can act on, plus a speaking script detailed enough that the presenter can deliver it confidently without having done the research themselves.

## INPUTS

```
COMPANY:            XYZ Storage
INDUSTRY CONTEXT:   <<e.g. self-storage facilities operator, ~N locations, US>>
AUDIENCE:           <<e.g. C-suite and department heads; non-technical; skeptical of hype>>
PRESENTER:          <<your name/role — the script is written in this person's voice>>
OCCASION:           <<e.g. monthly leadership meeting / quarterly strategy offsite>>
TIME LIMIT:         <<e.g. 15 minutes presenting + 10 minutes Q&A>>
SLIDE COUNT:        <<e.g. 12–15 content slides; default: 1 slide per ~75 seconds of talk time>>
COVERAGE WINDOW:    <<e.g. developments from the last 90 days; default: last 90 days>>
FOCUS AREAS:        <<e.g. frontier model releases, AI in physical security/surveillance,
                      customer service automation, pricing/revenue management, AI regulation
                      affecting SMBs, cost trends>>
DECISION ASKS:      <<what you want the audience to approve, fund, or decide — or "none, informational">>
TONE:               <<default: plainspoken, confident, zero hype, willing to say "this isn't ready yet">>
```

If any input is blank, use the stated default. If a blank input would materially change the deliverable and has no default, ask me before starting — otherwise state your assumption explicitly on a "Scope & Assumptions" note and proceed. Do not stall waiting for perfect inputs.

## PHASE 1 — RESEARCH

Search the web thoroughly before writing anything. Do not write a single slide from memory.

Rules for research:

1. **Recency.** Every claim must be traceable to something published inside the COVERAGE WINDOW, or be stable background context that you explicitly label as background. Check the publication date of every source. If your training data and a source disagree, the source wins — your internal knowledge may be stale.
2. **Source tiering.** Prefer, in order: (a) primary sources — company announcements, model cards, research papers, regulatory filings, official pricing pages; (b) reputable independent reporting and industry analysts; (c) benchmark/eval results from independent parties. Vendor marketing claims may be cited, but must be labeled as vendor claims, not as findings.
3. **Corroboration.** Any number that lands on a slide — market size, cost, performance, adoption rate, headcount impact — needs at least two independent sources, or an explicit single-source caveat. Never round a number into something more impressive than the source says.
4. **Relevance filter.** For each candidate item, ask: *would this change a decision at COMPANY in the next 12 months?* If no, cut it. A briefing of six things that matter beats twenty things that are merely interesting. Explicitly cut AI news that is culturally loud but operationally irrelevant to this business.
5. **Industry linkage.** Search specifically for AI adoption in INDUSTRY CONTEXT and its adjacent sectors (real estate, facilities management, logistics, retail operations, physical security), not just general AI news. Competitor and peer-company moves are high value.
6. **No fabrication, ever.** If you cannot find a source for something, say so and leave it out — or flag it as "unverified, presenter should not assert this." Never invent a statistic, a quote, a company name, a date, or a URL. A thin briefing with real sources is far more valuable to me than a rich one with invented support; I will be asked follow-up questions in the room and a bad number will cost me credibility.
7. **Note the disagreements.** Where credible people disagree (capability trajectories, ROI evidence, regulatory direction), capture both sides. The presenter needs to know where the ground is soft.

Before moving on, produce a short **Research Findings** section: 8–15 numbered findings, each one sentence, each with its source(s) and date. This is your working set — the deck comes from it.

## PHASE 2 — DELIVERABLES

Produce all four, in this order.

### Deliverable 1: The PowerPoint

Generate an actual `.pptx` file. Design constraints:

- Title slide, then agenda, then content, then a "What we do next" slide, then a backup/appendix section behind a divider.
- **Six words per bullet line where possible, never more than twelve.** Slides are a visual aid, not the script. If a slide can be read aloud verbatim, it's overwritten — cut it.
- Maximum three or four bullets per slide. One idea per slide.
- Every slide with a number, chart, or claim carries a small source line at the bottom (publication + date). Executives check these; make them easy to check.
- Use a chart or simple diagram wherever data supports one — trend lines, cost curves, adoption comparisons, before/after workflows. Build these from real researched numbers only. Label axes and units.
- Clean, high-contrast, professional. Consistent type scale and one accent color. No stock-photo clutter, no clip art, no dense tables on main slides — dense detail goes in the appendix.
- Speaker notes on every slide: a two-to-four sentence condensed version of that slide's script section, so the presenter can glance down mid-talk and recover.
- Appendix slides: the detail behind the headlines, the full source list, and any chart the presenter might want to pull up during Q&A.

Structure the narrative as: **what changed → why it matters to us → what it would cost or require → what we recommend.** Not a list of news items. A list of news items is a newsletter, not a briefing.

### Deliverable 2: The Speaking Script

A full script in the presenter's voice, as a separate markdown file.

- Organized slide by slide, with slide numbers and titles as headers.
- Written to be *spoken*, not read — short sentences, plain words, contractions. Read it back to yourself and cut anything that would make a person stumble.
- Include a running time estimate per slide (assume ~130 words per minute of speech) and a total that fits TIME LIMIT. If it doesn't fit, cut content rather than speeding up the read.
- Include transition sentences between slides so the talk flows as one argument.
- Mark `[PAUSE]` before key points and `[CLICK]` where a build or slide advance happens.
- For each slide, add a short **"If asked"** block: the two or three most likely questions on that slide and a solid answer with the supporting fact.
- Open with something concrete and specific — a real development, a real number, a real competitor move. Never open with "AI is transforming everything."

### Deliverable 3: The Sourced Research Appendix

A separate markdown document, so the presenter can prep from it and defend anything on stage.

- Every claim in the deck, numbered, mapped to the slide it appears on, with: source name, publication date, direct URL, and a one-line note on source quality (primary/independent/vendor claim).
- A **"Soft ground"** section: the claims that are weakest, contested, or single-sourced — plus how to answer honestly if pressed. This section matters more than the strong claims; it's what keeps the presenter out of trouble.
- A **"Deliberately excluded"** section: notable AI news from the window that you left out, and one line on why. Someone in the room will have read a headline you skipped, and the presenter should be ready.

### Deliverable 4: Q&A Prep

Ten to fifteen likely questions with tight answers, ordered by likelihood. Include, at minimum:

- "Is this going to replace jobs here?"
- "What does this actually cost us?"
- "Why now — why not wait a year until it's cheaper and better?"
- "What's the risk if we do this and it goes wrong?" (accuracy, privacy, customer data, vendor lock-in, regulatory exposure)
- "What are our competitors doing?"
- At least three questions specific to INDUSTRY CONTEXT.

Also list three questions you genuinely can't answer from public information, with the suggested response: what the presenter should say instead of guessing.

## QUALITY BAR

Before you deliver, check your own work against this list and fix what fails:

- [ ] Every number on a slide traces to a dated, linked source in the appendix.
- [ ] No claim rests on the model's memory rather than a retrieved source.
- [ ] The script fits the time limit at a natural speaking pace.
- [ ] A non-technical executive can follow every slide without jargon. Any necessary technical term is defined in one plain sentence on first use.
- [ ] Every item on the deck answers "so what for COMPANY" — not just "this happened."
- [ ] The recommendation slide contains specific, sized, ownable next steps, not "continue monitoring the space."
- [ ] Costs and risks are stated as plainly as benefits. If the honest read on something is "not ready for us yet," the deck says that.
- [ ] The `.pptx` opens cleanly, no text overflows its box, and no slide is a wall of text.

## WORKING STYLE

Show me the Research Findings and a one-line-per-slide outline first, and wait for my go-ahead before building the files. If I say "just build it," skip the check-in and produce everything.

Flag your own uncertainty inline as you go. I would rather hear "this one is thinly sourced" than get a confident deck with a soft center.

--- PROMPT END ---

---

## Quick version

For a fast turnaround when the full run is overkill:

> Research the most important AI developments of the last 30 days that would affect a self-storage operator's decisions in the next year. Web search only, no memory. Give me: 6 findings with dated sources and links, a 8-slide .pptx built from them, and a spoken script with timings and an "if asked" block per slide. Every number needs a source line on the slide. Cut anything that's just interesting rather than decision-relevant.

## Tips

- **Run it fresh each cycle.** Update `COVERAGE WINDOW` and re-run rather than asking for an update of an old deck — you'll get better sourcing.
- **Filling in `DECISION ASKS` changes the whole deck.** With it blank you get an informational briefing; with it filled you get an argument. The second one is usually what leadership actually wants.
- **Push back on the first draft.** "Slide 6 is thin, find better sources" and "this is too optimistic, what's the counter-case" both work well as follow-ups.
- **Verify the top three numbers yourself** before presenting. Click the links. It takes five minutes and it's the difference between defending a claim and abandoning it in the room.
