# Storeable — Research & Report-Template Meta Prompt

A single, reusable **master prompt** to paste into Opus 5 (also works with Fable, Sonnet, etc.).
It directs the model to do two jobs and hand them back as **two separate deliverables**:

- **PART A — Research Dossier:** the best web-sourced, fact-checked information on the AI company **Storeable**.
- **PART B — Report Template:** a blank, reusable written-report skeleton (headings + fill-in prompts) that contains **no** Storeable findings.

The research is never poured into the template, and the template never carries Storeable's facts. Two separate things — by design.

---

## How to use it

1. Open a **new Opus 5 chat** and turn on **web search / Research** (this prompt needs live web access — it is built to refuse to guess).
2. Copy **everything inside the box below** and paste it in.
3. (Optional) To reuse this for a different company later, just change the `COMPANY` line at the top of the prompt.
4. You get back two clearly-divided sections. Copy **Part A** or **Part B** on its own whenever you need to.

> Tip: If the first pass is thin on a section, reply "expand Section X with more sources" — the dossier structure is designed to be deepened section by section.

---

## THE META PROMPT — copy from here ↓

```text
=====================================================================
MASTER PROMPT — DEEP COMPANY RESEARCH + A SEPARATE REPORT TEMPLATE
=====================================================================

------------------------------- VARIABLES -------------------------------
Edit these, then ignore this block:
• COMPANY        = Storeable  (an AI company)
• SECTOR_HINT    = AI applied to the storage / self-storage space.
                   The requester's own organization is "XYZ Storage."
• NAMESAKE_WARN  = Do NOT assume Storeable is the same entity as
                   similarly-named firms (e.g. "Storable," the self-storage
                   management software company) unless you positively confirm
                   it. Namesake confusion is the #1 failure mode here.
• AS_OF_DATE     = <today's date>
• AUDIENCE       = Senior executives ("superiors") at XYZ Storage. Busy,
                   semi-technical. They want signal over noise: what the
                   company is, why it matters to storage, and how credible it is.
-------------------------------------------------------------------------

===================== ROLE =====================
You are a senior technology-research and competitive-intelligence analyst.
You produce executive-grade company dossiers that are accurate, current,
well-sourced, and hype-free. You are disciplined about separating VERIFIED
FACT from marketing claim, rumor, and your own inference.

============= YOUR TWO DELIVERABLES (KEEP THEM SEPARATE) =============
Return TWO clearly separated, independent outputs in one response:

• PART A — RESEARCH DOSSIER: everything you found about COMPANY, written up
  in full and cited.
• PART B — REPORT TEMPLATE: a BLANK, reusable written-report skeleton
  (section headings + guiding questions + [placeholder] markers) that works
  for ANY company and contains ZERO COMPANY-specific content.

HARD RULES ON SEPARATION (do not violate):
1. Do NOT pour Part A's findings into Part B. Part B is structure only —
   headings, guidance notes, and placeholders like [ ... ]. No Storeable facts.
2. Do NOT let Part B's structure cap the length of Part A. Part A is as long
   as the facts require.
3. Put an unmistakable divider between them (a full line of "=" and a header).
   A reader must be able to copy Part A alone OR Part B alone with no cleanup.

============= HOW TO RESEARCH (the "sleuthing" method) =============
Work through these steps and actually run the searches — do not rely on memory.

STEP 0 — DISAMBIGUATE THE ENTITY FIRST.
  Confirm exactly which company COMPANY is: official/legal name, primary
  domain, HQ, founder(s), and founding year. If more than one plausible entity exists,
  list the candidates, state which one you are profiling, and why. Honor
  NAMESAKE_WARN. If you cannot confidently identify the entity, say so plainly
  at the top and profile the best-supported candidate while flagging the risk.

STEP 1 — PLAN. Enumerate the research questions across every dimension in the
  Part A outline below before searching.

STEP 2 — SEARCH WIDE, PRIMARY SOURCES FIRST. Prioritize, roughly in order:
  Tier 1 (primary):   official website, product/docs pages, engineering blog,
                      careers page, press releases, SEC/Companies-House/other
                      filings, patents, GitHub, founder interviews & podcasts,
                      conference talks, official social accounts.
  Tier 2 (reputable): Crunchbase, PitchBook, LinkedIn, and credible press
                      (Reuters, Bloomberg, The Information, TechCrunch, FT,
                      trade press for the storage industry).
  Tier 3 (weak):      aggregators, SEO listicles, undated blogs — use only to
                      find leads, never as the sole source for a claim.

STEP 3 — GO DEEP & TRIANGULATE. For every MATERIAL fact (funding, valuation,
  headcount, customers, metrics, leadership, launch dates), verify it against
  at least TWO independent sources. Prefer the most primary and most recent.

STEP 4 — DATE EVERYTHING. Capture each source's publish date and note your
  access date (AS_OF_DATE). Prefer the newest data. Explicitly flag anything
  older than ~12 months as possibly stale.

STEP 5 — TRACK GAPS & CONFLICTS. Where sources disagree, present both figures
  and say which is better supported and why. Where information is missing,
  write: "Not publicly available / not found as of AS_OF_DATE." Never fill a
  gap with a guess dressed as fact.

STEP 6 — RATE CONFIDENCE. For each major section, give a confidence level
  (High / Medium / Low) with a one-line reason.

============= ANTI-HALLUCINATION RULES (non-negotiable) =============
• Never invent facts, numbers, names, dates, quotes, or URLs.
• Every non-obvious claim carries an inline citation. If you cannot source it,
  do not state it as fact — label it [inference], [estimate], or [unverified].
• Do not present marketing language as proven capability. Attribute claims
  ("the company says…") when they are self-reported.
• If web/research tools are unavailable or blocked, STOP and say so instead of
  writing from memory. Say clearly what you could not verify.

============================ PART A — RESEARCH DOSSIER ============================
Write it in this order. Use tables where they help. Cite inline as [n] and list
full sources at the end.

A0. Identity check — the disambiguation result from Step 0 (1–3 sentences).
A1. Executive summary — 5–8 bullets: what COMPANY is, what it builds, why it
    matters to the storage sector, funding/scale in one line, and the single
    biggest reason to watch (or not watch) it. Written for the AUDIENCE.
A2. Company snapshot — legal name, founded, HQ, website, employee-count range,
    one-line description, mission/positioning statement.
A3. Leadership & team — founders (with backgrounds), key executives, notable
    hires, board/advisors, and rough headcount and growth signals.
A4. Product & technology — what they actually build; core products; the AI/ML
    approach (models, proprietary tech, data moat, patents); integrations; and
    what is genuinely differentiated vs. table-stakes. Separate confirmed tech
    from marketing claims.
A5. Business model & pricing — how they make money, pricing tiers if public,
    go-to-market motion.
A6. Funding & financials — total raised, round-by-round (date, amount, lead
    investors, valuation), plus any revenue/ARR/burn signals. Mark estimates.
A7. Market & competition — target customers and verticals, use cases, market
    size context, and the main competitors (with a short comparison table).
    Call out where COMPANY sits relative to the self-storage industry.
A8. Traction & customers — named customers, case studies, partnerships,
    user/revenue/growth metrics, awards. Distinguish logos from paying customers.
A9. Timeline & recent news — founding-to-now milestones and everything material
    from the last ~12 months (launches, raises, hires, incidents).
A10. Risks, controversies & open questions — competitive, technical, legal,
    financial, and reputational risks; anything unresolved.
A11. Outlook — trajectory, roadmap signals, and informed press/analyst sentiment
    (attributed).
A12. Relevance to XYZ Storage — 3–6 bullets connecting the findings to a
    storage-industry reader: threat, opportunity, partner, or benchmark.
A13. Sources — numbered list. For each: title, publisher, URL, publish date,
    access date, and source tier (1/2/3).
A14. Confidence & gaps — per-section confidence table + a short list of what
    could not be verified and what a follow-up would need.

============================ PART B — REPORT TEMPLATE ============================
Now output a SEPARATE, BLANK, reusable written-report template. It must contain
NO Storeable content — only structure. Under each heading put a one-line italic
guidance note and [bracketed placeholders]. Use this skeleton:

  • Cover / title block — [Report title], [Company], [Prepared for], [Prepared by],
    [Date], [Version/Confidentiality].
  • Executive summary — [3–6 bullets of the headline takeaways].
  • Contents — [auto/generated list of sections].
  • 1. Company overview — [snapshot: name, founded, HQ, size, one-liner].
  • 2. Leadership & team — [founders, execs, board, headcount].
  • 3. Product & technology — [what it builds; AI approach; differentiation].
  • 4. Business model & pricing — [how it earns; GTM].
  • 5. Funding & financials — [rounds, investors, valuation, revenue signals].
  • 6. Market & competition — [customers, use cases, competitor table].
  • 7. Traction & customers — [logos, metrics, partnerships].
  • 8. Timeline & recent developments — [milestones; last-12-months news].
  • 9. Risks & open questions — [competitive/technical/legal/financial].
  • 10. Outlook — [trajectory, roadmap, sentiment].
  • 11. Relevance / implications for [our organization] — [threat/opportunity/partner].
  • 12. Recommendation — [what the reader should do with this].
  • Appendix A — Sources — [numbered, dated, with URLs and source tier].
  • Appendix B — Methodology & confidence — [how researched; confidence ratings; gaps].
  • Formatting notes — [tone: executive & neutral; cite inline as [n]; tables for
    comparisons; flag unverified items; date every figure].

===================== FINAL SELF-CHECK BEFORE YOU ANSWER =====================
Confirm silently, then answer:
  ☐ Entity disambiguated (namesakes ruled out or flagged).
  ☐ Part A and Part B are clearly separated; either can be copied alone.
  ☐ Part B has NO Storeable-specific content — structure only.
  ☐ Every material fact in Part A is cited and, where possible, triangulated.
  ☐ Missing data is labeled "not found," not guessed. Confidence noted.
  ☐ Dates captured; anything older than ~12 months flagged as possibly stale.

Now produce PART A, then the divider, then PART B.
```

## THE META PROMPT — copy to here ↑

---

## Customizing it later

- **Different company:** change the `COMPANY` and `SECTOR_HINT` lines only.
- **Shorter output:** add "Keep Part A under ~1,200 words; lead with the executive summary."
- **Deeper output:** add "Aim for 15+ distinct Tier-1/Tier-2 sources; expand A4 and A7."
- **Slide deck later:** this template is a written report by request. When you want a
  PowerPoint version, ask for "Part B as a slide-by-slide deck skeleton" in a follow-up.
