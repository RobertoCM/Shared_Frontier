# AI-use disclosure standard, draft v0.1

Draft from the Shared Frontier project, 18 December 2026. Everything here is open to change.

## Purpose and scope

A disclosure statement lets a reader judge an AI-assisted result without repeating the work. It records which models did what, who checked the output, and what the work cost.

The standard applies to any result presented as a finding: a proof, a dataset, an analysis, a paper, a benchmark claim. It applies whenever AI materially shaped the result, meaning it changed the content of a claim, not only the spelling or layout.

A named human or group signs every statement and remains accountable for every claim in it, whatever the AI contributed.

## What to disclose

A full statement has ten fields. Each one answers a question a reader would otherwise have to ask.

| Field | What to state | Example |
| --- | --- | --- |
| Accountable people | Who signs and answers for the claims | Group name, lead author |
| Models and versions | Exact model names, versions and dates used | Model X, version 3, run in March 2026 |
| Role of each model | What it did: ideas, proofs, code, analysis, writing, review | Proposed the proof strategy |
| Human input | Which steps people designed, chose or rewrote | Chose the lemma order, rewrote the final proof |
| Human checks | What people verified and how | Every step checked by hand |
| Independent verification | Who outside the group checked, and with what | Formal proof checker, second group |
| Compute | Compute used, including failed and discarded runs | GPU-hours, number of runs |
| Energy estimate | Estimated energy and the method used to estimate it | kWh, with the method named |
| Access | Where prompts, code, data and outputs can be found | Repository link, or a reason for restriction |
| Overlap | Other groups known to work on the same problem, and whether work was coordinated | Registry entry, or none known |

Failed attempts and negative results count as part of the record. A statement that lists only the run that worked is incomplete.

## Disclosure levels

Three levels keep the burden proportional to the stakes, so that people will fill the statement in.

| Level | Use it for | Fields required |
| --- | --- | --- |
| Minimal | Low-stakes work, early drafts, internal notes | Accountable people, models and versions, role of each model |
| Standard | Any result released as a finding | All of Minimal, plus human input, human checks, compute and access |
| Full | Claims on open problems, claims that affect health or safety, benchmark records | All ten fields |

A reader can ask for a higher level than the authors chose. If the authors decline, that is stated next to the result.

## Machine-readable format

The statement is also a short structured record, so registries and search tools can read it. Each field above maps to one key. The record below is fictional and uses the Full level.

```json
{
  "standard": "ai-use-disclosure/0.1",
  "level": "full",
  "accountable": ["Example Group"],
  "models": [
    {"name": "Model X", "version": "3", "period": "2026-03",
     "role": "proposed proof strategy"}
  ],
  "human_input": "chose lemma order; rewrote final proof",
  "human_checks": "every step checked by hand",
  "independent_verification": "formal proof checker; second group",
  "compute": {"gpu_hours": 1200, "runs": 40, "discarded_runs": 31},
  "energy": {"kwh_estimate": 800, "method": "stated in the repository"},
  "access": "https://example.org/repository",
  "overlap": {"registry_entry": null, "coordinated": false}
}
```

The numbers are placeholders. Compute and energy are estimates, and the method behind them is part of the record.

## Worked example

This example is fictional. It shows how the same record reads as a statement a person would attach to a paper or a preprint.

> **AI-use disclosure (Full).** This result was produced by Example Group, who are accountable for all claims. Model X (version 3, March 2026) proposed the proof strategy. The group chose the order of the lemmas and rewrote the final proof. Every step was checked by hand and then by a formal proof checker, and a second group reproduced the check. The work used 1,200 GPU-hours over 40 runs; 31 runs were discarded and are listed in the repository. Estimated energy use was 800 kWh, with the method described in the repository. No other group working on this problem is known to us, and no coordination took place.

A reader can see in under a minute what the model did, what people did, and what was thrown away.

## Open questions

- Where is the line for "materially shaped"? Code completion, translation and literature search are unclear cases.
- How should energy be estimated when a model runs on shared infrastructure the group does not control?
- Should prompts and full transcripts always be public, or only on request? Some work involves sensitive data.
- Who checks that statements are true, and what happens when one is not?
- How do we keep the statement short enough that people fill it in, while keeping the ten fields useful?
- Do different disciplines, such as mathematics, biology and social science, need different levels?
