# 2026Fall-IU-Math
# Math Decoder — Camila

Interactive study tool for **Camila Nieto**, IU Indianapolis, **Fall 2026** college algebra final.

**Live:** https://sunshine-daisy.github.io/2026Fall-IU-Math/

---

## What problem this solves

The difficulty was not the math — it was the English. Camila could not reliably tell what a word problem was **giving** her versus what it was **asking** for. So this tool teaches decoding first and arithmetic second.

Everything is written in Spanish, explaining English. That is deliberate.

The single highest-value idea in it: **`less than` means two different things**, and one word decides which.

| What comes before | Meaning | Example |
|---|---|---|
| a number | subtraction | `"7 less than x"` → `x − 7` |
| is / are / was | inequality | `"x is less than 7"` → `x < 7` |

---

## The four modes

| Mode | Count | What it drills |
|---|---|---|
| **Traductor** | 80 | English phrase → correct expression |
| **Datos y pregunta** | 48 | Identify the data, the question, and the filler |
| **Práctica por unidad** | 144 | Full problems, bilingual explanation on a miss |
| **Flashcards** | 48 | Vocabulary, tap to flip |

**320 questions total, 40 per syllabus unit.** Plus a 30-question mixed practice exam and a "repeat what I missed" mode that persists between sessions.

## Units covered

Matches the IU Indianapolis syllabus:

1. Linear equations and expressions
2. Graphing and functions
3. Systems of equations
4. Inequalities and interval notation
5. Polynomials and factoring
6. Radicals
7. Quadratics (max/min, projectiles)
8. Exponential and logarithmic

---

## Access codes

| Code | User |
|---|---|
| `CAM` | Camila |
| `LIL` | Lilian |
| `ISA` | Isabela |

All three unlock identical content. The code only tags whose progress is being saved, so scores stay separate in the sheet.

## Score sync

Sessions post to **"Camila - IU Math - Fall 2026"** in Google Drive:

`G:\My Drive\NEW - LILIAN PERSONAL\Relatives - CAMILA NIETO\IU Indianapolis\202608 Fall Semester 1\Math`

One row per finished session: date, mode or unit, correct, total, percent. Rows are tagged `MathDecoder [CAM]`.

This tool has **its own** Apps Script and sheet — it does **not** write to the shared sheet behind the IB Biology and Psychology tools.

The deployment URL lives in `CFG.SCRIPT_URL` at the top of `index.html`. Blank it out and the tool still works fully; progress just stays in localStorage on the device.

---

## Companion materials

- **12-page printable PDF** — same content laid out for paper: 3 general pages, 1 per unit, 1 exam-day checklist
- **Web guide** — browsable version of the same reference

## Architecture

Single-file HTML. No build step, no dependencies, no framework.

- Progress in `localStorage`, keyed `lgmath_v1_<CODE>`
- Questions in one array near the top of the `<script>` block — each is `{id, u, t, q, o[], a, e}` where `u` is the unit (0–7) and `t` is the mode (`tr`, `id`, `mcq`, `vo`)
- Answer options are shuffled at render, so the correct answer sitting at index 0 in the source is fine
- Teal palette matching the Cruise_Packing page

## Updating

Open `index.html` in this repo, click the pencil icon, paste the new version, commit. Live in about 30 seconds.

To add questions, append objects to the `Q` array with unique `id` values.

---

*Built December 2026, the weekend before her final.*
