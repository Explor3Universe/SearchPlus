<img width="1280" height="640" alt="SearchPlus" src="https://explor3universe.github.io/SearchPlus/img/banner.png" />

# SearchPlus

**English** | [Русский](README.ru.md) | [Українська](README.uk.md) | [עברית](README.he.md)

A skill that turns your AI agent into a master of search and information gathering and fixes the "dumb search" problem of modern AI. It gives your agent the ability to find even the rarest, most niche or little-known information on the internet — and to check whether it is still true.

The skill is based on in-depth research into the problems modern AI agents run into when searching the internet, and into their causes. To build it, a counter-methodology was developed: it fixes the problems of "dumb" search and builds, from scratch, an algorithm for deep search of rare, hard-to-find information on the web.

## Benchmark: with and without the skill

<img width="1240" alt="Every square is one answer: 126 answers without the skill and 126 with it, by model" src="https://explor3universe.github.io/SearchPlus/img/every-square.png" />

| Answers (out of 126) | Without the skill | With the skill |
|---|:-:|:-:|
| Correct and verified at the primary source | 14 | **91** |
| Correct, but not fully verified | 91 | 30 |
| Wrong or misleading | 21 | **5** |

Blind benchmark: 7 models at two effort levels, 252 graded answers. [Results, method and limitations](benchmark/README.md) · [interactive version](https://explor3universe.github.io/SearchPlus/)

## How it works: the basic principles

- **What is found is a claim, not an answer.** The model gets a direct ban on stopping early, even if it seems to it that the answer has been found.
- **Multi-variant search queries.** The agent reformulates the query many times and repeats the search in 2–3 languages, including the language of the place or of the information's owner.
- **The death query and the cause query.** The agent checks every finding with a search for "X closed / cancelled / no longer works + year" and finds out the cause of the change.
- **Weighing, not counting votes.** The main judge is the "state owner": a source that is updated when the thing itself changes. Ten copies of one text are one vote, not ten.
- **An answer for the user's situation.** All checks are made not "for now in general" but for the user's date and conditions.
- **Pages, not snippets.** A statement in the answer rests on a verbatim quote from the page.
- **Failure has to be proven.** The very fact that information does not exist has to be proven.
- **The final check of the answer.** Every fact, number and command must have a source. Everything unverified is labeled.

## Installation

Claude Code:

```
/plugin marketplace add Explor3Universe/SearchPlus
/plugin install searchplus@searchplus
```

Codex:

```bash
codex plugin marketplace add Explor3Universe/SearchPlus
codex plugin add searchplus@searchplus
```

Gemini CLI:

```bash
gemini extensions install https://github.com/Explor3Universe/SearchPlus
```

The skill switches on by itself for suitable questions. Other ways to install are in [Installation](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.md#installation).

## Read more

- [Diagnosis: the main problems of AI agents' search](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.md#diagnosis-the-main-problems)
- [The full methodology and how the problems were solved](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.md#the-new-methodology-and-how-the-problems-were-solved)
- [Example from the tests](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.md#example-from-the-tests)
- [Test results](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.md#test-results)
- [Blind benchmark: 7 models, 252 answers](benchmark/README.md) · [interactive version](https://explor3universe.github.io/SearchPlus/)
- [Limitations](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.md#limitations)
- [Changelog](CHANGELOG.md)

## License

[Apache License 2.0](LICENSE)
