# Changelog

This repository is a living document. Every entry below traces back to a lesson
learned in real work and verified before it was written down.

## v1.8.0 — 2027-01-01

- **protocolo-compacto generalised.** The skill no longer documents one
  pair's deployment: it is now the general method for any two AI assistants
  that delegate work to each other. Added: a bootstrap sequence for two
  assistants with no dictionary yet (plain language until the legend is
  confirmed, each side mining its own traffic, one drafting and the other
  amending, version handshake); the three-layer model (orders, `!` standing
  rules, objects, plus result qualifiers) with per-layer namespaces so
  codes cannot collide; and a self-management loop earned in the live
  deployment — codes proposed in plain language after repeated sightings
  and valid only once both sides confirm, corrections that recur hardening
  into standing rules the same day, misread codes repaired once and folded
  into their dictionary entry as counterexamples, periodic frequency
  re-weighting reserved for major versions, and dead codes parked by
  explicit list so old traffic stays decodable forever. The pair-specific
  entries stay home, as before: the method generalises, the dictionary
  does not.

## v1.7.0 — 2027-01-01

- New skill: **protocolo-compacto**. A compact tasking language between two
  personal assistants that delegate work to each other, born when that
  delegation began in full natural language and the coordination quietly ate
  the savings: every task re-stated the same standing rules and every result
  arrived wrapped in prose. A first compact code then failed its own audit —
  short codes collided (one abbreviation, two meanings) and irreversible
  actions had one-letter codes, one typo away from the wrong verb. The
  protocol mines its dictionary from the user's real order history (codes by
  frequency, each with its literal dated example, nothing invented), installs
  it once per side under a version both assistants confirm, spells
  irreversible actions in full, never abbreviates figures, dates, names or
  negations, and treats anything arriving from the other assistant as a
  request, never as an authorisation. Measured against plain-language
  equivalents of real delivered messages, it cuts coordination traffic by
  ~60% (range 55–65%), ≈8,000 tokens over its first 16 delegated tasks. The
  skill ships the method and the specification only: the dictionary itself
  is a map of one user's life and is never published.

## v1.6.0 — 2026-12-30

- New skill: **idea-discriminator**. A brutally honest business-idea
  evaluator, born from a working evaluator prompt that was field-tested on
  five business ideas and failed in ways its confidence concealed: it
  predicted churn timelines with no data behind them, declared a
  home-cooking marketplace "illegal" when the applicable Spanish regulation
  (RD 1021/2022) permits home food production under requirements, named no
  existing competitor even where the product already existed, and produced
  its X/10 scores with no rubric underneath. The test results were
  cross-checked by two independent models given the raw data with no
  verdict attached; both caught the same failures. The rebuilt evaluator
  scores from a weighted rubric — Problem 25%, Market 20%, Competition 15%,
  Monetisation 25%, Execution 15% — with 2/5/8 anchors per criterion, a
  hard cap of 3 when Problem or Monetisation score 2 or less or the core
  promise cannot be delivered as stated, a Competition ceiling of 5 until a
  real competitor is named or the gap is marked unverified, unit economics
  per sale with VAT stripped out, and every figure labelled fact,
  hypothesis or unverified. Regulated is never equated with prohibited, and
  the score cannot be moved by insistence — only by new data or an admitted
  error. Published in English, with the evaluator answering in the user's
  language and its closing question kept verbatim in English and in the
  original Spanish.

## v1.5.0 — 2026-12-28

- **spaced-learning-tutor** grows from an evaluation discipline into a full
  teaching-and-grading system, after the learning space it was born in kept
  failing its learner in new places. The inventory gate now runs per
  **taught item**, not per lesson or syllabus: every bank question is tagged
  with the exact items it requires — stem, answer and distractors — taken
  from the real body of completed lessons, and a question that requires one
  untaught item is parked until a lesson teaches it. (The failure this
  prevents: a bank written from a module's Can-do list served a review
  question about a waiter's sentence that had never been presented in
  class.) Written answers are no longer graded by exact string match: each
  item carries an accepted-spelling set derived from its source form — in
  romaji, macron and decomposed spellings are equivalent only where the
  kana marks a long vowel, never a short vowel for a long one — under a
  strict "almost" band (one Damerau edit, long words only, never on the
  assessed morpheme, never on long-vowel or doubled-consonant differences),
  while code gets no normalisation at all and is graded by behaviour in a
  sandbox with expected-vs-obtained feedback. Failed items return exactly
  once, unscored, at the end of the session; learner claims about rejected
  answers go to an immutable log for tutor review, never self-approved.
  Evaluation becomes a formative cycle: failures are classified by type
  with automatic consequences (FSRS rescheduling, leech counting, a
  suggested micro-capsule), hint use is recorded per item, and mastery is
  anchored to help — mostly-assisted answers cap an objective at Familiar
  however high the score. Lessons gain their own arc (readiness, plain
  objective, real context, recognition, distinguishing, guided then free
  production, checkable mini-task), a cap of 4 new items per lesson, a
  two-strike failure protocol that drops a rung instead of repeating the
  same card, recognition-only status for context-only material, prepared
  second presentations for leeches, and an evidence base written into the
  skill: spacing pays for vocabulary far more than for grammar, input
  precedes output at low level, audio is the primary support in beginner
  Japanese with romaji as withdrawable scaffolding, and classroom
  distributed practice (d ≈ 0.54) rewards fewer, better-spaced
  re-exposures over drilling.

## v1.4.0 — 2026-12-27

- **spaced-learning-tutor** updated to its hardened version, previously kept
  local while its publication was pending the owner's decision. The repeat
  cap is now counted per question family (fingerprinted by stem + ordered
  options), not per variant — counted per variant, the cap limited nothing.
  Exposures are recorded at issue time, the FSRS card hangs from the
  objective rather than the question (with 2–3 families per objective, so a
  review can outlive the cap), prerequisites close only by strong pass
  (≥4 of 5), never by capsule, and the difficulty ladder promotes only on a
  strong pass (≥80%). The inventory gate now states explicitly that it has
  no exceptions for lack of material, the learner's-rule hierarchy is
  written out in full — including the wildcard reserve kept as an explicit
  exception despite external objection — and the skill gains a validated
  assembly order (readiness in shadow mode first, then exposures/families,
  then variants, then cooldown topic by topic) with its minimum
  verification: 16 gate combinations and 400 composed sessions.

## v1.3.0 — 2026-12-27

- New skill: **mtg-judge**. An expert Magic: The Gathering judge born from a
  working judge agent and three corrections its owner made in real use. It
  rules only from the official documents — the Comprehensive Rules taken from
  magic.wizards.com/en/rules, and the most recent Tournament Rules and
  Infraction Procedure Guide filtered from wpn.wizards.com/en/rules-documents
  (verified current at publication: CR effective 2026-11-06, MTR effective
  2026-02-27, IPG effective 2024-09-23) — never from memory or a bundled PDF.
  Every consultation is an isolated body: no card, photo, board state, format
  or REL is dragged in from the previous question, and a card explanation
  (Type 1) stands alone while optionally embedding a photo identification
  (Type 4) inside the same consultation. Cards are accepted by their printed
  name in any language — Spanish, German, Italian, Japanese — detected and
  resolved multilingually through Scryfall to the English Oracle that
  governs, so nobody has to find the English name of their own card first.
  Conclusion first, explanation after, exact rule citations last, and no
  invented Oracle text, rules or penalties.

## v1.2.0 — 2026-12-26

- New skill: **spaced-learning-tutor**. Born from a learning space whose
  evaluations kept failing their learner: identical questions on every retry,
  "new" questions that were reworded old ones, a deterministic review set —
  and a question using SO-RA before the syllable RA had been studied. The
  skill fixes the evaluation discipline: inventory perimeter at
  minimum-element granularity, a four-gate readiness check, anti-leakage
  closure that watches distractors, isomorphic generation, a three-repeat
  cap, and FSRS. It will keep being polished as the space is used.

## v1.1.0 — 2026-12-26

- New skill: **skill-evaluation-security-reliability**. Born from a day of
  evaluating 40+ viral Muse repos in batches: cookie-copying installers,
  one-commit dumps with five-figure stars, and memory systems duplicating what
  the agent already does natively. The one tool that passed was deep-audited —
  full code read, sandbox test — and still missed a malicious instruction in
  the user's own language. That miss is now a mandatory test in the skill.

## v1.0.0 — initial release

Six skills, each born from a real agent failure and its correction:

- third-party-tool-claim-audit
- paid-generation-credit-guardrails
- shopping-coupon-eligibility
- email-sweep-complete-coverage
- external-model-crosscheck
- trip-planning-defined-scope

## How this repo evolves

- A new lesson becomes an edit to an existing skill, or a new skill, only after
  it has been verified in real use — never from theory alone.
- Corrections are recorded here with the failure they prevent.
- Skills are never added in bulk from other catalogs; each one is earned.
