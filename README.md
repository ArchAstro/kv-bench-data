# KV-Bench data

Frozen data for **KV-Bench**, a benchmark for agent memory over company records. A simulated B2B SaaS company over six months (Jan 5 – Jul 6, 2026) is rendered into ~4,800 documents per world (tickets, bugs, PRs, deploy logs, incident channels, postmortems, call notes, PRDs, …), with questions whose gold answers are programs over the simulator's fact ledger.

- Harness, generator and adapter: firstlanding `benchmarks/suites/kv2bench/` ([PR #19889](https://github.com/ArchAstro/firstlanding/pull/19889)).
- Writeup and results vs the current knowledge system: https://knowledge-v2.archastro.tryintern.dev

**Why this repo exists:** only the simulation is reproducible from a seed. Document prose is written by an LLM from structured specs, and questions were authored by agents, so a regeneration produces different docs and questions. These files *are* the benchmark; every published number refers to them. Don't edit them in place: changes go in a new tagged version.

## Layout

```
worlds/
  world0.json              seed 0: entities, facts (valid time), docs with prose   (dev world)
  world0.docs-final.json   the exact world-0 docs ingested for the reported runs
  world1.json              seed 1 (test)
  world2.json              seed 2 (test)
questions/
  questions_world0.dev.jsonl       474  tuning only
  questions_world0.dev160.jsonl    162  stratified dev subset (agentic tuning)
  questions_world0.holdout.jsonl   483  one check per adopted change
  questions_world0.final.jsonl     957  dev + holdout
  questions_world1.final.jsonl     886  TEST
  questions_world2.final.jsonl     888  TEST
  pre-ambiguity/                   the same sets before ambiguous questions were dropped (provenance)
MANIFEST.sha256
```

Verify with `shasum -a 256 -c MANIFEST.sha256`.

## Rules for use

1. **Worlds 1 and 2 are the test set.** Never tune on them. Report on them once per final configuration.
2. Tune on `world0.dev`; confirm adopted changes on `world0.holdout`.
3. Ingest docs in `reference_time` order with their `type` as `doc_type`.
4. The standard comparison is the same reader and judge for every arm, with a 4,000-token context budget for static arms; see the harness for prompts and grading (±1 day for intervals, lists need full recall).

## Formats

**World** (`worlds/world*.json`): `{seed, start, end, entities, facts, docs}`.
- `entities`: `{id, type, name, aliases, attrs}`. Types: ticket, bug, pr, release, customer, person, feature, incident, region.
- `facts`: `{id, subject, attr, value, valid_from, valid_until, kind, support}`, the ground-truth ledger.
- `docs`: `{id, type, reference_time, title, structured, prose_spec, prose, fact_ids, entity_ids, aliases_used, noise}`. Systems see `title`, `prose`, `type` and `reference_time` only. About 30% of docs are noise.

**Question** (`questions/*.jsonl`, one per line):

```json
{"type": "lookup_field", "family": "F1 lookup",
 "question": "What priority did Keystone's ticket T-20008 get when it was opened?",
 "gold_program": "q.state('ticket:T-20008', 'priority', at='2026-01-26T11:07:50Z')",
 "answer_type": "enum", "gold": "urgent",
 "facts": ["ticket:T-20008.priority=urgent [2026-01-26T11:07:50Z→now]"],
 "evidence_docs": ["d007052"], "dossier": "bug", "focus": "bug:BUG-732"}
```

`evidence_docs` lists the docs an oracle reader needs. Systems under test must not see `gold`, `gold_program`, `facts` or `evidence_docs`.

## Question families (test worlds 1 / 2)

| Family | What it tests | w1 | w2 |
|---|---|---|---|
| F1 lookup | a field stated in one doc | 71 | 72 |
| F2 current | latest value after several changes | 85 | 80 |
| F3 as-of | value valid at a past time | 111 | 120 |
| F4 as-known | what the team believed at a time | 29 | 34 |
| F5 corrections | final value after an explicit correction | 40 | 40 |
| F6 joins | ticket → bug → PR → release → regional deploy | 163 | 164 |
| F7 aggregation | counts, lists, superlatives across docs | 113 | 95 |
| F8 intervals | time between facts; ordering; windows | 116 | 117 |
| F9 causal | why / downstream effects | 49 | 50 |
| F10 aliases | nicknames instead of ids | 11 | 12 |
| F11 supersession | which value replaced which | 58 | 64 |
| F12 abstention | answer not in the record | 40 | 40 |

## Versions

- `v1` (2026-10-23): the data behind the October 2026 Knowledge V2 vs V1 report. Question files are post-ambiguity-filter; the preregistration's freeze hashes predate that filter and the pilot validity fixes (see `pre-ambiguity/`).
