# ClearBid Eval — Verification Harness for Legally Consequential Document Reasoning

Keya AI Lab · ClearBid

ClearBid helps bid teams in China find the clauses that can get a bid disqualified. This repository describes the evaluation harness we use to test whether a frontier model can be trusted with that work. It contains no real tender documents and no customer data; examples are synthetic or de-identified.

## The problem

A tender document can run to hundreds of pages. The requirements that matter are scattered across qualification conditions, starred clauses, pricing rules, and amendments that override earlier sections. The output a bid team needs is a deviation table: every requirement answered, with traceable evidence.

A model that is accurate in the usual sense can still be unusable here. If it misses one clause whose wording says the bid would otherwise be invalid, or cites the wrong page as evidence, a human reviewer must re-read the whole document — and the automation has saved nothing.

## What the harness scores

- **Recall of disqualifying and starred clauses** — the product gate is 100% recall on the held-out set before release.
- **Deviation-detection accuracy** — does the system flag where a bid response deviates from a requirement?
- **Evidence-span exactness** — does each answer cite the exact clause and page a reviewer would accept?
- **Correct abstention** — when a clause needs human confirmation, does the system ask instead of guessing?
- **Review time saved** — measured against manual review of the same document.

Scoring is deterministic: a frozen golden set, fixed scoring scripts, and a failure taxonomy that separates missed clauses, superseded-text errors, wrong evidence, and overconfident answers.

## Why this is a hard test for frontier models

- Requirements are often stated indirectly, or only become disqualifying in combination with another section.
- Amendments supersede earlier text; treating superseded text as current is a common failure.
- The cost asymmetry is extreme: a false alarm costs minutes, a missed disqualifying clause costs the bid.
- The documents are long, adversarial, and in Chinese, with legal consequences attached to single sentences.

## What we can share with research partners

- Structured failure telemetry and long-horizon execution logs from evaluation runs.
- De-identified evaluation cases under appropriate confidentiality.
- Domain review: which failures actually kill a bid, and which are noise.

## Related open work

- Frame Studio — AI video/image generation workbench with an extensive validation suite: https://github.com/ledondev520/frame-studio
- Agent Chat Bridge — multi-agent collaboration bridge for coding agents: https://github.com/ledondev520/agent-chat-bridge

## Contact

Keya AI Lab — ai-lab@withkeya.com
