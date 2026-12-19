# Open IQ Test — transparency notes

*Living document. Last reviewed 2026-12-19. Canonical version: <https://openiqtest.org/methodology>.*

## What the test is

Open IQ Test is a free, ad-funded, online IQ-*style* reasoning test. It returns a **provisional estimate** with a 90% range, a percentile, and descriptive domain counts — free, with no email, no account, no card, and no paywall.

## What it is not

- Not a clinical or diagnostic instrument.
- Not the WAIS, Stanford–Binet, Raven's, or any other published test.
- Not normed on a representative sample; scores are not comparable to clinically normed IQ scores.
- Not suitable for school placement, employment screening, diagnosis, or Mensa admissions.

## Blueprint

42 original items, 7 in each of six areas:

| Area | Items | Timing |
| --- | --- | --- |
| Fluid reasoning | 7 | Overall 30:00 clock |
| Numerical reasoning | 7 | Overall 30:00 clock |
| Verbal reasoning | 7 | Overall 30:00 clock |
| Spatial reasoning | 7 | Overall 30:00 clock |
| Working memory | 7 | Item-level stimulus windows (5–8 s), then hidden |
| Processing speed | 7 | Per-item 10–12 s clock, auto-advance |

## The deal, stated up front

- Up to **30:00** for the 42 questions, one sitting.
- An enforced **2:00** ad break after submission: six 15-second cards and one 30-second reel.
- **$0.00.** No email, no account, no card field, no paywall.
- The ad break is enforced server-side by the Worker and cannot be skipped by blocking ads or by reloading.

## How the estimate is produced

- 3PL-style likelihood with a guessing floor `c = 1 / options`.
- MAP estimate with an `N(0, 1.6²)` prior, grid search to 0.001 precision.
- `IQ = clamp(round(100 + 15·θ), 55, 145)`.
- 90% range: `± 1.645 · 15 · SE(θ)`; percentile from the normal CDF.
- Item discrimination `a` (0.75–1.45) and difficulty `b` (−1.4 … +1.4) are **expert-set, not empirically calibrated**.
- The result is always labelled **Provisional**, and domain bars are descriptive counts out of 7 — not separate IQ scores.

## Score bands shown

The result page groups provisional estimates into descriptive bands: significantly below average (< 70), below average (70–79), low average (80–89), average (90–109), high average (110–119), very high (120–129), and exceptionally high (130+). Every result carries the reminder that it is a provisional online estimate — not a clinical IQ test — and that any single sitting has a wide margin of error; practice, sleep, device, and distraction all affect a score.

## Privacy model

- No accounts, no email addresses, no payment details, no advertising identifiers required to take the test.
- An attempt lives in session storage in the browser tab and in the server's key-value store with a 24-hour expiry.
- Results are not tied to an identity and are not shown on a public leaderboard.
- No analytics or ad scripts are required for the test to work; when no ad network is configured, house ads are shown.

## Known limitations

- No normative sample: the mapping from raw answers to the 55–145 estimate comes from expert-set item parameters, not population testing.
- Practice effects: repeating the test makes the result less informative.
- Device and environment: working-memory and speed items are sensitive to screen size, input latency, and interruptions.
- The score is for curiosity and self-reflection, not decisions about people.

## Corrections

Found an error in a question, key, or explanation? Email <hello@openiqtest.org>. Corrections are welcome and acted on.

## License

CC BY 4.0 — you may quote or adapt this document with attribution to Open IQ Test (<https://openiqtest.org>).
