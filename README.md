# WBPSC Clerkship — Part I Mock Tests

Five timed mock papers for the **WBPSC Clerkship Examination, Part I**, set one level above the official 2019 and 2023 papers.

- **5 sets × 100 questions**: 30 English, 40 General Studies, 30 Arithmetic per set (500 questions in all)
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

To add a set, copy a file to `sets/set6.json`, add `6` to the `SETS` array in `index.html`, and pick a `seed`.

## Content notes

- The topics and difficulty follow the official syllabus (Advt. No. 12/2024) and the question patterns in the 2019 and 2023 Part I papers from psc.wb.gov.in.
- Every Arithmetic answer was recomputed in code against its answer key.
- The current affairs questions (2025–26: FIFA World Cup 2026, Men's and Women's T20 World Cups 2026, Nobel Prizes 2025–26, Commonwealth Games 2026, Asian Games 2026) were checked against news reports as of December 2026.
- This is unofficial practice material and is not affiliated with the Public Service Commission, West Bengal.
