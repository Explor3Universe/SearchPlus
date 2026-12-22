# SearchPlus benchmark: Sonnet 5.6 at four effort levels

Run on 22 December 2026 with SearchPlus 1.2.5. Claude Sonnet 5.6 answered 9 research questions at `low`, `medium`, `high` and `xhigh` effort, once without the skill and once with it: 72 answers, graded by two blind judges.

## Results

<img width="1240" alt="Every square is one answer: 36 answers without the skill and 36 with it, by effort level" src="https://explor3universe.github.io/SearchPlus/img/sonnet-5-6.png" />

| Effort | Solved w/o | Solved with | Full marks w/o | Full marks with | Score w/o | Score with | Answers with errors w/o | Answers with errors with | $ per answer w/o | $ per answer with | Time w/o | Time with |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| low | 9/9 | 9/9 | 1/9 | **8/9** | 2.17 | **2.94** | 2 | 0 | $0.33 | $0.97 | 0.9 min | 2.0 min |
| medium | 9/9 | 9/9 | 1/9 | **7/9** | 2.28 | **2.89** | 2 | 1 | $0.41 | $1.09 | 1.0 min | 2.5 min |
| high | 9/9 | 9/9 | 2/9 | **8/9** | 2.39 | **2.89** | 1 | 1 | $0.60 | $1.56 | 1.8 min | 4.9 min |
| xhigh | 9/9 | 9/9 | 5/9 | **9/9** | 2.67 | **3.00** | 1 | 0 | $0.93 | $2.38 | 3.5 min | 10.8 min |
| **All** | 36/36 | 36/36 | 9/36 | **32/36** | 2.38 | **2.93** | 6 | 2 | $0.57 | $1.50 | 1.4 min | 3.5 min |

- **Sonnet 5.6 solved every question with and without the skill.** On "solved" this set can no longer show a difference for this model.
- **The skill changes how well the answer is verified.** Answers that both judges gave full marks (correct, with the key facts confirmed at the primary source) went from 9 to 32 of 36. 23 pairs got full marks only with the skill, none only without it (exact McNemar test, p < 0.0001).
- The skill improved the score in 25 of 36 pairs, tied in 10 and was worse in 1. The mean gain is **+0.56** on the 0–3 scale (95% interval +0.38 to +0.75, resampled by question).
- **The gain shrinks as effort grows:** +0.78 at low, +0.61 at medium, +0.50 at high, +0.33 at xhigh.
- **`low` with the skill scored higher than `xhigh` without it at about the same price:** 8/9 against 5/9 full marks, $0.97 against $0.93 per answer, 2.0 min against 3.5 min.
- **The price:** with the skill an answer costs 2.6 times as much, takes 2.5 times as long and is less clear (clarity 2.96 → 2.60). At `xhigh` clarity drops the most, 2.94 → 2.17.

### Compared with Opus 5.6

[Opus 5.6](opus-5-6.md) ran on the same day with the same questions, reference answers, skill version and judges, so these two runs can be compared directly.

| | Opus 5.6 | Sonnet 5.6 |
|---|---:|---:|
| Full marks without the skill | 9/36 | 9/36 |
| Full marks with the skill | 35/36 | 32/36 |
| Mean score without → with | 2.36 → 2.99 | 2.38 → 2.93 |
| Answers with errors without → with | 7 → 1 | 6 → 2 |
| $ per answer without → with | $0.92 → $2.52 | $0.57 → $1.50 |
| Median time without → with | 1.5 min → 3.1 min | 1.4 min → 3.5 min |

Without the skill the two models are level. With it Opus 5.6 got full marks on 3 more answers; on a set this small that is within noise (exact McNemar test, p = 0.25). Sonnet 5.6 with the skill costs about 41% less per answer.

### Quality criteria, 0–3

| Criterion | Without the skill | With the skill |
|---|---:|---:|
| Accuracy | 2.53 | 2.92 |
| Reasoning | 1.69 | 2.93 |
| Sources | 1.99 | 2.90 |
| Calibration | 2.50 | 2.94 |
| Usefulness | 2.75 | 2.97 |
| Clarity | 2.96 | 2.60 |

### Behaviour, means per answer

| Effort | Pages w/o | Pages with | Searches w/o | Searches with | Tokens w/o | Tokens with |
|---|---:|---:|---:|---:|---:|---:|
| low | 4.0 | 19.9 | 4.0 | 12.2 | 179k | 779k |
| medium | 4.6 | 24.8 | 5.3 | 13.2 | 215k | 1,005k |
| high | 7.9 | 31.4 | 7.6 | 17.6 | 323k | 1,515k |
| xhigh | 11.4 | 40.3 | 9.8 | 23.9 | 540k | 2,508k |

## Not directly comparable with the November run

The method, the grading rubric and the judges are the same as in the [25 November run](https://github.com/Explor3Universe/SearchPlus/blob/main/benchmark/README.md), but the skill version (1.2.5 instead of 1.1.1), the Claude Code version (2.1.356 instead of 2.1.332), the dates in the questions and the reference answers are newer. Differences between Sonnet 5.6 here and the models there are not only differences between models.

## Method

- **Arms.** *Without the skill*: the skill is not installed. *With the skill*: the prompt explicitly invokes it. Both arms have web search and page reading.
- **Runs.** One run per question, effort level and arm in Claude Code 2.1.356. All 72 finished normally; the model, the effort level and the presence of the skill were checked in every log.
- **Grading.** Fable 5.2 and Opus 5.5 at high effort graded all answers independently, without knowing the effort level or the arm. Exact score match 82%; the one disagreement on "solved" was settled by a third pass.
- **Full marks.** Both judges gave 3 of 3.
- **Cost.** API list price of each run. Time is the median; several runs were in progress at once.

## Limitations

- **Small set.** 9 questions with one run each. Differences between neighbouring effort levels are within noise.
- **In-sample questions.** The skill was developed on these topics. The result does not show how it generalises to new ones.
- **Ceiling.** Every question was solved in both arms, and with the skill the scores are close to the maximum.
- **Judges from the same model family** as the tested model.
- **Forced skill.** Whether Sonnet 5.6 switches the skill on by itself was not tested in this run.
- **Questions are not published,** so the set stays usable for future runs.

## Data

[`runs.json`](data/sonnet-5-6/runs.json): one row per answer (72) · [`paired_stats.json`](data/sonnet-5-6/paired_stats.json): paired differences overall, by effort level and by question · [`judges.json`](data/sonnet-5-6/judges.json): judge agreement
