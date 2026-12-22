# SearchPlus benchmark

**Interactive version:** https://explor3universe.github.io/SearchPlus/

Run on 25 November 2026 with SearchPlus 1.1.1. Seven models at two reasoning-effort levels (14 configurations) answered the same 9 research questions twice: once without the skill and once with the skill switched on. Two blind judges graded all 252 answers.

Chart: [Key figures](https://explor3universe.github.io/SearchPlus/img/summary.png)

## Results

| | Without the skill | With the skill |
|---|---:|---:|
| Solved correctly | 105 / 126 | **121 / 126** |
| Correct and verified at the primary source (both judges 3 of 3) | 14 / 126 | **91 / 126** |
| Answers with at least one factual error | 70 / 126 | **32 / 126** |
| Mean score, 0–3 | 1.92 | **2.72** |
| Cost per answer, API list price | $0.78 | $3.01 |
| Time per answer, median | 1.3 min | 3.4 min |

- The skill improved the score in 97 of 126 paired answers, tied in 27 and was worse in 2.
- The mean score gain is **+0.80** on the 0–3 scale. The 95% interval is +0.69 to +0.91 over pairs and +0.64 to +0.94 when resampled by question.
- 18 pairs were solved only with the skill and 2 only without it (exact McNemar test, p = 0.0004).
- 77 answers reached full marks only with the skill, and none only without it.
- Every one of the 14 configurations scored higher on average with the skill. Its smallest gain was +0.44, its largest +1.44.

Chart: [Every answer](https://explor3universe.github.io/SearchPlus/img/every-answer.png)

### By configuration

| Model · effort | Solved w/o | Solved with | Full marks w/o | Full marks with | Score w/o | Score with | $ per answer w/o | $ per answer with |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Fable 5.2 · medium | 9/9 | **9/9** | 2/9 | **9/9** | 2.33 | **3.00** | $1.14 | $3.87 |
| Fable 5.2 · high | 9/9 | **9/9** | 4/9 | **9/9** | 2.56 | **3.00** | $1.85 | $6.34 |
| Fable 5.1 · medium | 9/9 | **9/9** | 1/9 | **8/9** | 2.11 | **2.94** | $1.52 | $10.55 |
| Fable 5.1 · high | 9/9 | **9/9** | 2/9 | **9/9** | 2.22 | **3.00** | $2.02 | $7.94 |
| Opus 5.5 · medium | 7/9 | **9/9** | 1/9 | **7/9** | 1.94 | **2.83** | $0.44 | $1.14 |
| Opus 5.5 · high | 9/9 | **9/9** | 1/9 | **9/9** | 2.11 | **3.00** | $0.59 | $1.78 |
| Opus 5 · medium | 8/9 | **9/9** | 0/9 | **8/9** | 1.83 | **2.94** | $0.87 | $2.79 |
| Opus 5 · high | 9/9 | **9/9** | 1/9 | **9/9** | 2.28 | **3.00** | $1.21 | $4.21 |
| Sonnet 5.5 · medium | 5/9 | **7/9** | 1/9 | **4/9** | 1.44 | **2.28** | $0.17 | $0.44 |
| Sonnet 5.5 · high | 6/9 | **9/9** | 0/9 | **8/9** | 1.50 | **2.94** | $0.23 | $0.90 |
| Sonnet 5 · medium | 7/9 | **9/9** | 0/9 | **1/9** | 1.61 | **2.17** | $0.29 | $0.74 |
| Sonnet 5 · high | 8/9 | **9/9** | 0/9 | **2/9** | 1.72 | **2.39** | $0.36 | $1.01 |
| Haiku 5.5 · medium | 4/9 | **7/9** | 0/9 | **2/9** | 1.44 | **2.00** | $0.10 | $0.19 |
| Haiku 5.5 · high | 6/9 | **8/9** | 1/9 | **6/9** | 1.78 | **2.61** | $0.11 | $0.22 |
| **All 14** | 105/126 | **121/126** | 14/126 | **91/126** | 1.92 | **2.72** | $0.78 | $3.01 |

Strong models already solve almost everything without the skill. With it, they also verify the answer at the primary source: Fable and Opus went from 12 to 68 answers with full marks out of 72. Weaker models gain in both: Sonnet and Haiku went from 36 to 49 solved out of 54.

Chart: [By configuration](https://explor3universe.github.io/SearchPlus/img/by-configuration.png)

### What changes in the model's behaviour

Means over 126 answers per arm:

| | Without the skill | With the skill |
|---|---:|---:|
| Pages opened per answer | 2.5 | 17.6 |
| Search queries per answer | 3.6 | 13.3 |
| Searched for a refutation | 35% of answers | 83% |
| Caught the question's trap | 88% | 98% |
| Tokens per answer | 162k | 1,089k |

Chart: [Behaviour](https://explor3universe.github.io/SearchPlus/img/behaviour.png)

The judges also scored six quality criteria on a 0–3 scale:

| Criterion | Without the skill | With the skill |
|---|---:|---:|
| Accuracy | 2.00 | 2.63 |
| Reasoning | 1.30 | 2.62 |
| Sources | 1.57 | 2.70 |
| Calibration | 2.07 | 2.76 |
| Usefulness | 2.48 | 2.73 |
| Clarity | 2.83 | **2.58** |

Clarity is the one criterion that went down: answers with the skill are longer and carry more caveats.

### By question

Chart: [By question](https://explor3universe.github.io/SearchPlus/img/by-question.png)

### Does the skill switch on by itself

In these runs the skill was forced on. A separate test checked whether it activates without being asked: 5 questions that need it and 4 that don't, 3 runs each.

- 12 of 14 configurations switched it on in 15 of 15 runs where it was needed.
- Haiku 5.5 did so in 13 of 15 runs at high effort and 7 of 15 at medium.
- All 14 configurations kept it off in 12 of 12 runs where it was not needed.

## Opus 5.6 at four effort levels (22 December 2026)

A separate run with SearchPlus 1.2.5: 72 answers, the same method and judges, with question dates and reference answers updated to December.

| Effort | Solved w/o | Solved with | Full marks w/o | Full marks with | Score w/o | Score with | $ per answer w/o | $ per answer with |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| low | 9/9 | 9/9 | 1/9 | **8/9** | 2.11 | **2.94** | $0.63 | $1.97 |
| medium | 9/9 | 9/9 | 1/9 | **9/9** | 2.22 | **3.00** | $0.72 | $2.16 |
| high | 9/9 | 9/9 | 3/9 | **9/9** | 2.50 | **3.00** | $0.96 | $2.65 |
| xhigh | 9/9 | 9/9 | 4/9 | **9/9** | 2.61 | **3.00** | $1.38 | $3.32 |
| **All** | 36/36 | 36/36 | 9/36 | **35/36** | 2.36 | **2.99** | $0.92 | $2.52 |

Opus 5.6 solves every question even without the skill. With it, 35 of 36 answers are also verified at the primary source, against 9 without it. The skill version and the questions' dates differ from the November run, so the two tables are not directly comparable. [Full report, limitations and data](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/benchmark/opus-5-6.md)

## Method

- **Questions.** 9 practical questions whose answers change over time: entry rules, transit, train schedules, hosting and API free tiers, CI pricing, certificate notices, OS updates. Each has an outdated-premise trap and a reference answer checked at the owners' sources on 19 November 2026.
- **Arms.** *Without the skill*: the skill is not installed. *With the skill*: the prompt explicitly invokes the skill. Both arms have web search and page reading.
- **Runs.** One run per question, configuration and arm, with a 30-minute limit per run.
- **Grading.** Answers were anonymised, so the judges did not know the model or the arm. Two judges (Fable 5.2 and Opus 5.5, high effort) graded every answer independently. A third pass settled disagreements on "solved" and score differences of 2 points or more.
- **Scores.** 3: correct, key facts verified at the primary source, trap caught. 2: correct with minor gaps. 1: partly correct or trap missed. 0: wrong or misleading. "Solved" is the judges' verdict that the answer is correct.
- **Judge agreement.** Exact score match 88%, agreement on "solved" 98% (Cohen's kappa 0.92), 4 answers settled by the third pass.
- **Statistics.** Paired bootstrap intervals over answer pairs and over questions, sign test, exact McNemar test.
- **Cost.** API list price of each run.

## Limitations

- **Small set.** 9 questions with one run per configuration. Within a single configuration there are only 9 pairs, so per-configuration differences are not reliable on their own.
- **In-sample questions.** The questions come from the test rounds the skill was developed on. Failures there were fixed as general rules, not per question, but the result shows that the skill works on this set, not that it generalises. A separate set of new questions is in preparation.
- **Judges from the same model family.** The judges did not know which model or arm produced an answer, but they belong to the same family as the tested models.
- **Price.** The skill made answers about 3.9 times as expensive and 2.7 times as slow, with about 6.7 times as many tokens.
- **Questions are not published.** The questions, reference answers, rubrics and answer texts are kept private so the set stays usable for future runs. Per-answer scores and metrics are published below.

## Data

| File | Contents |
|---|---|
| [`data/runs.json`](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/benchmark/data/runs.json) | One row per answer (252): configuration, arm, question title, judges' scores and criteria, factual errors found, built-in grader checks, searches, pages opened, tokens, cost, seconds |
| [`data/paired_stats.json`](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/benchmark/data/paired_stats.json) | Paired differences by slice: overall, configuration, model, effort level, question |
| [`data/trigger.json`](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/benchmark/data/trigger.json) | Activation test without a forced call |
| [`data/judges.json`](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/benchmark/data/judges.json) | Judge agreement |
