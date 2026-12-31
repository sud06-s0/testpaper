# WBPSC Clerkship — Part I Mock Tests

Ten timed mock papers for the **WBPSC Clerkship Examination, Part I**, set one level above the official 2019 and 2023 papers.

- **10 sets × 100 questions**: 30 English, 40 General Studies, 30 Arithmetic per set (1,000 questions in all)
- **Timer**: 90 min for the full paper; 22 / 25 / 35 min for the English / GS / Arithmetic section-only modes
- **Marking**: +1 for a correct answer, −¼ for a wrong one, 0 for a skipped one; the test auto-submits at 0:00
- **OMR-style palette**: jump to any question and mark questions for review
- **Result**: score, section table, accuracy, and a review of every question with the correct answer and why (filter by wrong / skipped / correct)
- **Saved in the browser**: an attempt in progress survives a reload; the last score for each set shows on the picker
- Keyboard: `1–4` or `A–D` to answer, `←` `→` to move, `M` to mark for review

## Run it

It's a static site with no build step and no dependencies.

**GitHub Pages:** push this folder, then go to *Settings → Pages → Deploy from branch* (`main`, `/root`). The site will be at `https://<user>.github.io/<repo>/`.

**Locally:** the page loads `sets/*.json` with `fetch`, so it needs to be served over http (opening `index.html` straight from disk won't load the sets):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Structure

```
index.html        test engine: set picker, timer, palette, scoring, review
sets/set1.json    Set 1 … one file per paper
sets/set2.json
sets/set3.json
sets/set4.json
sets/set5.json
…
sets/set10.json
```

### Question format

```json
{"id": 2, "title": "Set 2", "seed": 311, "questions": [
  {"s": "M", "q": "Question text", "o": ["opt A", "opt B", "opt C", "opt D"], "a": 1, "x": "Explanation"}
]}
```

- `s`: section, one of `E` (English), `G` (General Studies) or `M` (Arithmetic)
- `a`: index of the correct option in `o` as written in the file (0–3)
- `seed`: options are shuffled with a fixed seed when the page loads, so correct answers are spread evenly across A–D but stay the same on every visit. Error-spotting questions (options `A`–`D`) are never shuffled.

To add a set, copy a file to `sets/set11.json`, add `11` to the `SETS` array in `index.html`, and pick a `seed`.

## Monthly GK with audio (`gk.html`)

A read-and-listen page for current affairs, January 2025 to December 2026 (December 2026 covers 1–8 Dec). Each month has 40 questions with answers and a one-line note, tagged West Bengal, India or World. Open it from the "Monthly GK · audio" button on the mock-test page.

- `gk/YYYY-MM.json`: the questions, as `{"month","label","items":[{"s":"WB|IN|WD","q","a","n"}]}`
- `audio/YYYY-MM.mp3`: the month read aloud (Kokoro TTS, voice `af_heart`), about 10 minutes each
- `gk/YYYY-MM.cues.json`: the start time of each question in the MP3, so the page can highlight the question being read and jump between questions

The player supports tap-a-card-to-jump, previous/next question (also from headphone or lock-screen buttons), 1×–1.75× speed, a West Bengal / India / World filter that skips the other questions while playing, and auto-advance to the next month. It remembers where you stopped. Seeking needs a server that supports byte ranges; GitHub Pages does, `python -m http.server` doesn't (use `npx http-server` locally).

Some items in each month are month-linked static GK (important days, anniversaries, Bengal personalities) rather than news from that month.

## Content notes

- The topics and difficulty follow the official syllabus (Advt. No. 12/2024) and the question patterns in the 2019 and 2023 Part I papers from psc.wb.gov.in.
- Every Arithmetic answer was recomputed in code against its answer key.
- The current affairs questions (2025–26: FIFA World Cup 2026, Men's and Women's T20 World Cups 2026, Nobel Prizes 2025–26, Commonwealth Games 2026, Asian Games 2026) were checked against news reports as of December 2026.
- This is unofficial practice material and is not affiliated with the Public Service Commission, West Bengal.

## Static GK
`gk-static.html` — 1,087 static GK questions with answers (West Bengal, history, geography, polity, economy, science, general), filterable by subject and topic, with a Test me mode. Data in `static/`.


## 2026 in depth
`year-2026.html` — 2026 current affairs for all exams, up to 31 December 2026: big topics explained with background, quick reference tables and a summary of each month. All content is in `year2026/year.json`.
