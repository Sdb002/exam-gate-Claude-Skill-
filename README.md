# /exam — Exam Pack Builder with a Verification Gate

Turns raw course materials — past papers, syllabus, slides, notes — into a ranked, exam-ready study pack, then refuses to hand it over until the pack passes a two-stage check.

## The problem

Ask an LLM for a "study guide" and you'll get one. Ask whether it's actually *right* — every question covered, every top-priority topic backed by real evidence, nothing invented — and most tools have no way to answer that. The document looks finished. Whether it's correct is a separate question nobody checked.

## What it does

Given exam questions, a syllabus, and/or course materials, `/exam`:

1. Merges everything into a deduplicated list of topics
2. Ranks each topic ★ / ★★ / ★★★ on evidence — repetition across past papers, marks weight, instructor emphasis, syllabus weight, question overlap, structural dependency
3. Writes exam-ready answers, depth scaled to rank (full derivation for ★★★, 2–4 lines for ★)
4. Produces a `.docx` study pack — priority index, ranked topics, a Question Coverage Map, a final revision list
5. Runs the pack through a **mandatory verification gate** before it's handed over

Every ★★★ topic carries a one-line **Why**, citing the actual evidence — *"3 of 4 past papers, 10 marks each time"* — not a vibe. When the evidence is thin, the Why line says so instead of inflating the rank.

## The verification gate

This is the part that matters. The pack isn't done when the file is written — it's done when the checker passes.

**Stage 1 — machine check** (`check_exam_doc.py`, stdlib only, no dependencies)

Fails the document automatically if:

- any source question is missing from the Question Coverage Map
- any topic has no star rank, or an invalid one
- any ★★★ topic has no evidence-backed Why line — or one under 15 characters, or one that cites nothing checkable (no numbers, no "marks," "paper," "syllabus," etc.)
- an answer is too short for its rank (under 400 chars for ★★★, 150 for ★★, 60 for ★)
- more than 45% of topics are ranked ★★★ — a ranking that doesn't discriminate isn't a ranking
- all topics share a single rank
- placeholder text survived (`TODO`, `lorem ipsum`, `[insert...]`, etc.)
- required sections are missing (legend, priority index, coverage map, revision list)

**Stage 2 — eye check**

The script checks presence, not sense. So the pack is also rendered to PDF and inspected visually — tables running off the page, orphaned headings, padded-looking answers, stars rendering as boxes in the wrong font — none of which a text-only check catches.

Failures get fixed at the cause, not the symptom — a missing Why line gets real evidence added, not a rewritten Why line that still isn't evidence. Regenerate, recheck, up to 5 rounds. If it still fails after that, it ships anyway, with the failures stated plainly rather than hidden.

## Example failure it catches

A draft ranks "Dijkstra's Algorithm" ★★★ with the Why line *"important algorithm."* The machine check fails it immediately — no numbers, no "marks," no "paper," nothing checkable. That line reads confident and is actually unverifiable. The gate forces it back to something like *"appeared in 3 of 4 final papers, 10 marks each time"* — or, if that evidence genuinely doesn't exist, forces the rank down to ★★ instead of shipping a guess dressed as certainty.

## Output structure

```
Title block            Course code, exam name, date, source materials used
Star legend
Priority Index         # | Topic | Stars | Why | Covers Q...
★★★ topics             Full answers, Why line, Covers line
★★ topics              Condensed answers
★ topics               2–4 line recognition answers
Question Coverage Map  Every source question → topic number(s)
Final Revision List    One line per ★★★ topic
```

## Usage

```bash
python3 check_exam_doc.py output.docx --manifest exam_manifest.json
```

Exit 0 = clean (warnings allowed). Exit 1 = prints exactly what failed.

## Why this exists

Most AI-generated study guides optimize for looking finished. This one optimizes for being checkable — every high-priority claim traceable to evidence in the source material, every gap stated rather than papered over. That's the standard I'd want applied to any AI system before it's trusted with something that actually matters.
