# SearchPlus benchmark: Opus 5.6 at four effort levels

Run on 22 December 2026 with SearchPlus 1.2.5. Claude Opus 5.6 answered 9 research questions at `low`, `medium`, `high` and `xhigh` effort, once without the skill and once with it: 72 answers, graded by two blind judges.

The same setup on the same day: [Sonnet 5.6](sonnet-5-6.md).

## Results

<img width="1240" alt="Every square is one answer: 36 answers without the skill and 36 with it, by effort level" src="https://explor3universe.github.io/SearchPlus/img/opus-5-6.png" />

| Effort | Solved w/o | Solved with | Full marks w/o | Full marks with | Score w/o | Score with | Answers with errors w/o | Answers with errors with | $ per answer w/o | $ per answer with | Time w/o | Time with |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| low | 9/9 | 9/9 | 1/9 | **8/9** | 2.11 | **2.94** | 4 | 0 | $0.63 | $1.97 | 1.2 min | 2.1 min |
| medium | 9/9 | 9/9 | 1/9 | **9/9** | 2.22 | **3.00** | 1 | 1 | $0.72 | $2.16 | 1.4 min | 2.6 min |
| high | 9/9 | 9/9 | 3/9 | **9/9** | 2.50 | **3.00** | 1 | 0 | $0.96 | $2.65 | 1.8 min | 3.6 min |
| xhigh | 9/9 | 9/9 | 4/9 | **9/9** | 2.61 | **3.00** | 1 | 0 | $1.38 | $3.32 | 3.5 min | 8.8 min |
| **All** | 36/36 | 36/36 | 9/36 | **35/36** | 2.36 | **2.99** | 7 | 1 | $0.92 | $2.52 | 1.5 min | 3.1 min |

- **Opus 5.6 solved every question with and without the skill.** On "solved" this set can no longer show a difference for this model.
- **The skill changes how well the answer is verified.** Answers that both judges gave full marks (correct, with the key facts confirmed at the primary source) went from 9 to 35 of 36. 26 pairs got full marks only with the skill, none only without it (exact McNemar test, p < 0.0001).
- The skill improved the score in 27 of 36 pairs, tied in 9 and was worse in 0. The mean gain is **+0.62** on the 0–3 scale (95% interval +0.46 to +0.78, resampled by question).
- **The gain shrinks as effort grows:** +0.83 at low, +0.78 at medium, +0.50 at high, +0.39 at xhigh. Without the skill, more effort means better verification.
- **`low` with the skill scored higher than `xhigh` without it:** 8/9 against 4/9 full marks, for $1.97 against $1.38 per answer.
- With the skill, going above `medium` brought no measurable gain here: 9/9 full marks at `medium`, `high` and `xhigh`.
- **The price:** with the skill an answer costs 2.7 times as much, takes 2.1 times as long and is less clear (clarity 2.97 → 2.67).

### Quality criteria, 0–3

| Criterion | Without the skill | With the skill |
|---|---:|---:|
| Accuracy | 2.58 | 2.94 |
| Reasoning | 1.76 | 2.96 |
| Sources | 1.96 | 2.94 |
| Calibration | 2.53 | 2.96 |
| Usefulness | 2.82 | 3.00 |
| Clarity | 2.97 | 2.67 |

### Behaviour, means per answer

| Effort | Pages w/o | Pages with | Searches w/o | Searches with | Tokens w/o | Tokens with |
|---|---:|---:|---:|---:|---:|---:|
| low | 7.6 | 25.7 | 4.0 | 13.3 | 199k | 858k |
| medium | 7.3 | 29.9 | 4.8 | 14.2 | 217k | 944k |
| high | 12.8 | 36.9 | 6.0 | 17.1 | 351k | 1,263k |
| xhigh | 15.3 | 45.0 | 8.1 | 19.1 | 469k | 1,715k |

## Not directly comparable with the November run

The method, the grading rubric and the judges are the same as in the [25 November run](https://github.com/Explor3Universe/SearchPlus/blob/main/benchmark/README.md). Four things changed, so differences between Opus 5.6 here and the models there are not only differences between models:

- **Skill version:** 1.2.5 instead of 1.1.1.
- **Claude Code version:** 2.1.356 instead of 2.1.332.
- **Questions:** the same 9 topics, with the dates moved about a month forward because the November trips are in the past.
- **Reference answers:** checked again at the owners' sources on 22 December 2026 by Opus 5.5, not by the model under test.

Only the comparison between the two columns, with and without the skill, is like for like.

## Method

- **Arms.** *Without the skill*: the skill is not installed. *With the skill*: the prompt explicitly invokes it. Both arms have web search and page reading.
- **Runs.** One run per question, effort level and arm in Claude Code 2.1.356. All 72 finished normally; the model, the effort level and the presence of the skill were checked in every log.
- **Grading.** Fable 5.2 and Opus 5.5 at high effort graded all answers independently, without knowing the effort level or the arm. Exact score match 88%, no disagreement on "solved", so no answer needed a third judge.
- **Full marks.** Both judges gave 3 of 3.
- **Cost.** API list price of each run. Time is the median; several runs were in progress at once.

## Limitations

- **Small set.** 9 questions with one run each. Differences between neighbouring effort levels are within noise.
- **In-sample questions.** The skill was developed on these topics. The result does not show how it generalises to new ones.
- **Ceiling.** With the skill the scores are almost at the maximum, so the set cannot rank effort levels above `medium`.
- **Judges from the same model family** as the tested model.
- **Forced skill.** Whether Opus 5.6 switches the skill on by itself was not tested in this run.
- **Questions are not published,** so the set stays usable for future runs.

## Data

[`runs.json`](data/opus-5-6/runs.json): one row per answer (72) · [`paired_stats.json`](data/opus-5-6/paired_stats.json): paired differences overall, by effort level and by question · [`judges.json`](data/opus-5-6/judges.json): judge agreement
