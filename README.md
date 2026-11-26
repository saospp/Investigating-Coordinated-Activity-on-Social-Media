# Investigating Coordinated Activity on Social Media

Analysis of a Facebook post dataset (1,132 posts, 38 accounts, 17 Jan – 21 Mar 2026, UTC) for signs of
coordinated inauthentic behaviour. Author: Osadcha Oleksandra.

**Main finding:** content reuse is strong and stable, but coordinated *behaviour* is not shown.
22 of 38 accounts reuse near-identical text, yet posting times are no more synchronised than each account's own
schedule predicts (0 of 4 windows significant under two permutation nulls), and the single account-pair timing
lead does not survive control for news days. The data support coordinated content reuse (shared content pool,
one operator, or a viral template copied independently), not coordinated inauthentic behaviour. See the report for
limitations (no control sample, one annotator for the theme labels).

## Contents

| File | Description |
|---|---|
| `coordination_analysis_osadcha_public.ipynb` | Full analysis notebook (outputs cleared) |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Keeps raw data and private outputs out of the repository |

The 3-page analytical report and the CSV with flagged accounts are submitted separately.

## Data is not included

`posts.csv` (the task dataset) is **not** part of this repository, and all notebook outputs were cleared, so no
account IDs or post texts are stored here. The notebook therefore cannot be run without the original file.
Expected columns: `User ID`, `User Name`, `User URL`, `Post ID`, `Post URL`, `Text`, `Post Created Time`,
`Comments Count`, `Share Count`, `Reaction Total Count`, `Reactions`, `Video View Count`, `Play Count`,
`Video Post View`.

## How to run

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

1. Put `posts.csv` next to the notebook.
2. Open the notebook and choose **Restart & Run All** (fixed random seeds; runtime is a few minutes, the
   permutation tests with 2,000 shuffles take the longest).
3. Outputs are written to `coordination_output/` (created automatically). Files with `PRIVATE` in the name contain
   account identifiers and must not be published.

### Interactive and optional parts

- **Manual labelling** (`label_file(...)`) asks for input in the notebook; it is skipped if labels already exist.
  The theme validation cells need the labelled files, so they report "skipped" until you label them.
- **Local LLM section** (Ollama) is exploratory, not validated and not used for any conclusion. To run it, install
  [Ollama](https://ollama.com) and run `ollama pull qwen3:1.7b`; otherwise skip that cell.

## Method in brief

1. **Content reuse:** cleaned text, TF-IDF (1–2-grams) cosine similarity, threshold 0.80 (sensitivity at 0.70 / 0.90 and
   with hashtags removed), posts of at least 4 words linked into templates.
2. **Timing:** similar cross-account pairs inside 5 min / 1 h / 24 h / 7 d windows, tested against permutation nulls
   (timestamps shuffled within account, and within account and day), Holm correction across windows,
   Benjamini–Hochberg across account pairs, minimum detectable excess reported.
3. **Network:** accounts linked by at least 3 unique similar text pairs; hub test with the largest template removed.
4. **Accounts:** evidence tiers on separate axes (content reuse, timing, automation, metadata) with threshold
   sensitivity; tiers describe the strength of evidence, not guilt.
5. **Content:** keyword dictionary validated on 100 + 50 manual labels (Cohen's kappa), account-level bootstrap CIs.
6. **Impact:** shares, Gini, bootstrap CIs and Mann–Whitney tests with Holm correction.

## Caveats

Similarity, timing and engagement counters are indicators, not proof of intent. View and engagement counts are
post-level counters, not unique reach. The dataset has no control sample, so the level of reuse cannot be compared
with a baseline.
