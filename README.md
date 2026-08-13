# Presentation-and-Report

Tooling for producing recurring AI-news briefings — PowerPoint deck, speaking script, and sourced research appendix — for leadership at XYZ Storage.

The core asset is **[META_PROMPT.md](META_PROMPT.md)**: a reusable prompt you paste into a Claude model (Opus for depth, Fable for speed) with a short inputs block filled in. It runs live web research, then produces:

1. A `.pptx` deck with speaker notes and per-slide source lines
2. A full speaking script with timings, transitions, and "if asked" answers
3. A research appendix mapping every claim to a dated, linked source
4. Q&A prep, including the questions that can't be answered from public info

The prompt is built around one rule: nothing goes on a slide that isn't traceable to a real, dated source. That's what makes the deck defensible when someone in the room asks where a number came from.
