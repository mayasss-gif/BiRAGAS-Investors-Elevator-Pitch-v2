# BiRAGAS Investors Elevator Pitch, v2

Version two of the elevator pitch, put on the current financials.

The plan now runs **2027 to 2031**, base case **$619M of revenue in 2031** with **$291M of
operating profit**, a margin of 47 percent. Every figure is taken from
`BiRAGAS_Explained_for_Investors_Numbers.xlsx`, sheet `01_Revenue_build`.

## What changed from version one

* The projected line read "Year-5 ARR base case: $287M". Neither the investor pack nor its
  workbook uses the term ARR or publishes a recurring-revenue figure, and 387 already means
  2030 total revenue there. The line now reads 2031 revenue of $619M and shows the whole curve.
* The liquidity paragraph recomputes the outcome envelope from $619M at a 10x revenue
  multiple, which is the mid case in the offering brief, giving $6.2B.
* The q6 narration was re-recorded, because it spoke the old figure aloud. Its captions were
  rebuilt from the new word timings.

## What deliberately did not change

The SAFE terms, the re-rating ladder, the MasterPlan track prices, the grant range, and the
market facts. None of those move when the plan moves.

---
# Investors Elevator Pitch · Q&A Playbook

Nine investor questions, nine direct answers — packaged in the same dark editorial format as the BiRAGAS Investor Pitch Guide v2 and the Investors Technical Playbook, with audio narration on every section.

## Contents

| File | Purpose |
|---|---|
| `BiRAGAS_Elevator_Pitch.docx` | Source long-form Q&A document (May 17, 2026) |
| `index.html` | Self-contained React 18 single-page app — open in any browser |
| `pitch_qa.json` | Structured backup of all 9 Q&As with bullets, footnotes, and manifesto |
| `audio/q1.mp3 … q9.mp3` | 9 Ava Multilingual Neural narrations (edge-tts) + matching `.vtt` subtitles |
| `README.md` | This file |

## Sections

| # | Question |
|---|---|
| Q01 | Problems Addressed — five expensive, interlocking failures |
| Q02 | Major Competitors — named, with positioning |
| Q03 | How We Resolve — five operational answers, shipping today |
| Q04 | Why We Win — better than the named competitors |
| Q05 | Who We Sell To — three tiers of customer |
| Q06 | Revenue Streams — existing, MasterPlan, and projected |
| Q07 | External Validation — partners and validators already in place |
| Q08 | Money & Returns — how much, by when, what investors make |
| Q09 | Slam-Dunk Thesis — eight categories of de-risking |

## Preview

```bash
open "index.html"
```

Or serve locally to dodge any CDN caching:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Audio

Click the `🔇 OFF` button in the header to toggle to `🔊 ON`. The narration for the active section auto-plays, and swaps when you change sections. Voice: `en-US-AvaMultilingualNeural` via `edge-tts`, matching the v2 deployment.

## Live URL

**https://mayasss-gif.github.io/BiRAGAS-Investors-Elevator-Pitch/**

## Deployment commands used (for reference)

```bash
cd "/Users/mohamadammarayass/Desktop/Ayass _ Strategic Planning/Pitch/Elevator Pitch"
git init && git add . && git commit -m "Initial: Investors Elevator Pitch Q&A Playbook"
gh repo create mayasss-gif/BiRAGAS-Investors-Elevator-Pitch --public --source=. --push
gh api repos/mayasss-gif/BiRAGAS-Investors-Elevator-Pitch/pages --method POST \
  -f source[branch]=main -f source[path]=/
```

Final URL would be: `https://mayasss-gif.github.io/BiRAGAS-Investors-Elevator-Pitch/`

## Companion materials

- **BiRAGAS Investor Pitch Guide v2** — https://mayasss-gif.github.io/BiRAGAS-Investor-Pitch-Guide-v2/
- **BiRAGAS Investors Technical Playbook** — https://mayasss-gif.github.io/BiRAGAS-Investors-Technical-Playbook/
- `Documents/OFFERING MEMORANDUM _ PPM/` — $20M PPM source documents
