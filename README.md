# TRU VET

Offline **claim stress-tester**. Paste a startup pitch, architecture claim, or whitepaper excerpt. Flags classic vaporware patterns (AI wrappers, offline contradictions, compute physics gaps, empty moat language). Generates the blunt questions an investor should ask. One-click plain-text due-diligence memo.

Single self-contained HTML. Zero network. Zero telemetry. A gap stays a gap.

**Live (after Pages is on, branch main / root):** https://splashdown1.github.io/tru-vet/

## What it does

| Lane | Behavior |
|---|---|
| Ingest | Paste any claim text. Nothing leaves the browser. |
| Pattern match | Deterministic rules for AI wrappers, local-first contradictions, real-time edge claims without budgets, security adjectives without threat models, moat language without substance. |
| Score | RED FLAG / INVESTIGATE / PASS (thin). Multiple high-severity hits escalate. |
| Questions | Auto-generates the exact diligence questions that follow from the gaps it found, plus two general ones. |
| Memo | One-click copy of a short plain-text risk summary. |

## Honest limits

- Rules are pattern-based, not a full semantic model. Clean language can still hide weak product.
- A PASS only means the common vaporware fingerprints were absent from the pasted text.
- It does not replace live technical diligence, code review, or financial underwriting.
- If a claim type is not in the packed rules, the engine does not invent a flag. That is a gap.

## Use

Open `index.html` in any browser. Works offline after the first load. Paste → Stress-Test → read flags and questions → Copy Memo.
