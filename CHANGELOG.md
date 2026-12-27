# Changelog

This repository is a living document. Every entry below traces back to a lesson
learned in real work and verified before it was written down.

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
