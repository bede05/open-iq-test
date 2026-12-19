# Open IQ Test — a free, no-paywall IQ-style test

**[Take the test at openiqtest.org →](https://openiqtest.org)**

Open IQ Test is a free online IQ-*style* reasoning test with an honest, fixed price: your time.

- **42 original questions** across six reasoning areas (fluid, numerical, verbal, spatial, working memory, processing speed) — up to **30:00**.
- A disclosed **2:00 ad break** (six 15-second cards + one 30-second reel) before the result opens.
- A **free provisional result** — IQ-style estimate, 90% range, percentile, and domain breakdown.
- **No email, no account, no card field, no paywall.** Nothing is requested to start, and nothing is requested to see your score.

The whole deal is shown before the clock starts, and the timing is enforced server-side: blocking ads or letting them fail does not skip the break.

> **What it is not:** a clinical assessment. The score is a provisional IQ-*style* estimate from an original test scored with expert-set (not empirically calibrated) item parameters and no normative sample. It is not a WAIS, not diagnostic, and not suitable for school, work, diagnosis, or Mensa admissions. Read the full [methodology](https://openiqtest.org/methodology) and [what the science does and does not support](https://openiqtest.org/science).

## What this repository contains

This repo publishes the parts of the project that are meant to be reused and checked:

| Path | What it is | License |
| --- | --- | --- |
| [`data/practice-questions.json`](./data/practice-questions.json) | The **eight original warm-up questions** from <https://openiqtest.org/practice> — domains, difficulty, options, answers, and step-by-step explanations. | [CC BY 4.0](./data/LICENSE) |
| [`docs/transparency.md`](./docs/transparency.md) | Plain-language summary of the blueprint, timing, scoring, privacy model, and known limitations. | [CC BY 4.0](./docs/LICENSE) |

The **42 scored items and the answer key are not in this repository.** They stay server-side and unpublished so that a sitting stays fair. The practice questions are deliberately separate and are never used in a scored test.

## The eight practice questions

1. **Numerical** (warm-up) — number series: 2, 6, 12, 20, 30, ?
2. **Numerical** (moderate) — number series: 3, 4, 6, 9, 13, ?
3. **Verbal** (warm-up) — analogy: "Breeze is to gale as drizzle is to ___."
4. **Verbal** (moderate) — syllogistic deduction: which conclusion must be true?
5. **Spatial** (warm-up) — arrow rotation: 90° clockwise, then 180°
6. **Spatial** (moderate) — paper folding and hole punching
7. **Fluid** (moderate) — triangular-number series: 1, 3, 6, 10, 15, ?
8. **Working memory** (moderate) — hold and manipulate a chain of arithmetic steps

Each entry in the JSON includes the prompt, four options, the correct answer, and an explanation.

### Using the dataset

```js
import questions from './data/practice-questions.json' with { type: 'json' };

const warmups = questions.filter((q) => q.difficulty === 'Warm-up');
console.log(`${warmups.length} warm-up questions`);
```

Attribution: *Practice questions from Open IQ Test (https://openiqtest.org/practice), licensed CC BY 4.0.*

## Embed a question on your site

Open IQ Test offers a small, dependency-free embeddable widget with a practice question and a link back to the free test:

```html
<iframe
  src="https://openiqtest.org/embed/practice"
  title="Free IQ-style practice question from Open IQ Test"
  width="100%"
  height="430"
  style="border:0;max-width:520px"
  loading="lazy"
></iframe>
```

## Links

- **Website:** <https://openiqtest.org>
- **Free IQ test guide** (paywall traps, score reading, red flags): <https://openiqtest.org/free-iq-test-guide>
- **Practice questions:** <https://openiqtest.org/practice>
- **Methodology:** <https://openiqtest.org/methodology>
- **Press & media kit** (facts, founder story, assets, citation text): <https://openiqtest.org/press>
- **Mission** (why this exists): <https://openiqtest.org/mission>

## License

- Code, docs, and written content in this repository: MIT (see [`LICENSE`](./LICENSE)).
- Practice questions data and transparency doc: CC BY 4.0 (see [`data/LICENSE`](./data/LICENSE)).

The Open IQ Test name and logo are not licensed for reuse in a way that suggests endorsement.
