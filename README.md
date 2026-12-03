# KV-Bench data

Frozen data for **KV-Bench**, a benchmark for agent memory over company records. A simulated B2B SaaS company over six months (Jan 5 – Jul 6, 2026) is rendered into ~4,800 documents per world (tickets, bugs, PRs, deploy logs, incident channels, postmortems, call notes, PRDs, …), with questions whose gold answers are programs over the simulator's fact ledger.

- Harness, generator and adapter: firstlanding `benchmarks/suites/kv2bench/` ([PR #19889](https://github.com/ArchAstro/firstlanding/pull/19889)).
- Writeup and results vs the current knowledge system: https://knowledge-v2.archastro.tryintern.dev

The harness, generator and writeup linked above live in ArchAstro's private systems, so those links (and the firstlanding PR links below) do not open for outside readers. This repo holds the data only.

**Why this repo exists:** only the simulation is reproducible from a seed. Document prose is written by an LLM from structured specs, and questions were authored by agents, so a regeneration produces different docs and questions. These files *are* the benchmark; every published number refers to them. Don't edit them in place: changes go in a new tagged version.

## Layout

```
worlds/
  world0.json              seed 0: entities, facts (valid time), docs with prose   (dev world)
  world0.docs-final.json   the exact world-0 docs ingested for the reported runs
  world1.json              seed 1 (test)
  world2.json              seed 2 (test)
  world3.json              seed 3 (held-out, added in v2; used, see rule 3)
  world4.json              seed 4 (held-out, added in v3)
  world5.json              seed 5 with epics/projects and priority pools (held-out, added in v4)
questions/
  questions_world0.dev.jsonl       474  tuning only
  questions_world0.dev160.jsonl    162  stratified dev subset (agentic tuning)
  questions_world0.holdout.jsonl   483  one check per adopted change
  questions_world0.final.jsonl     957  dev + holdout
  questions_world1.final.jsonl     886  TEST
  questions_world2.final.jsonl     888  TEST
  questions_world3.final.jsonl     906  HELD-OUT (v2)
  questions_world4.final.jsonl     930  HELD-OUT (v3)
  questions_world5.final.jsonl    1235  HELD-OUT (v4)
  questions_world0.f67.jsonl       243  tuning slice: all world-0 F6/F7 (dev + holdout)
  questions_world0.f678_12.jsonl   389  tuning slice: all world-0 F6/F7/F8/F12 (dev + holdout)
  pre-ambiguity/                   the same sets before ambiguous questions were dropped (provenance)
MANIFEST.sha256
```

Verify with `shasum -a 256 -c MANIFEST.sha256`.

## Rules for use

1. **Worlds 1 and 2 are the test set.** Never tune on them. Report on them once per final configuration.
2. Tune on `world0.dev`; confirm adopted changes on `world0.holdout`.
3. **World 3 is a held-out world** generated after v1 with the unchanged generator and frozen before any system ran on it.
   It has been used once (four arms in firstlanding PR #20240) and again by that PR's reproduction, so it is no longer held out.
   Use it for diagnosis, not for held-out claims.
4. **World 4 is a held-out world**, generated with the fixed generator (see v3) and frozen before any system ran on it.
   Don't tune on it. **World 5** (v4) is the newest held-out world and the only one with epics, projects and the F13
   priority-pool questions. Don't tune on it either.
5. The `world0.f67` / `world0.f678_12` slices mix dev and holdout questions: they spend the world-0 holdout for those families.
6. Ingest docs in `reference_time` order with their `type` as `doc_type`.
7. The standard comparison is the same reader and judge for every arm, with a 4,000-token context budget for static arms; see the harness for prompts and grading (±1 day for intervals, lists need full recall).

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

## Question families (test worlds 1 / 2, held-out worlds 3 / 4)

| Family | What it tests | w1 | w2 | w3 | w4 |
|---|---|---|---|---|---|
| F1 lookup | a field stated in one doc | 71 | 72 | 71 | 78 |
| F2 current | latest value after several changes | 85 | 80 | 80 | 95 |
| F3 as-of | value valid at a past time | 111 | 120 | 120 | 120 |
| F4 as-known | what the team believed at a time | 29 | 34 | 29 | 34 |
| F5 corrections | final value after an explicit correction | 40 | 40 | 40 | 34 |
| F6 joins | ticket → bug → PR → release → regional deploy | 163 | 164 | 167 | 167 |
| F7 aggregation | counts, lists, superlatives across docs | 113 | 95 | 110 | 140 |
| F8 intervals | time between facts; ordering; windows | 116 | 117 | 119 | 99 |
| F9 causal | why / downstream effects | 49 | 50 | 55 | 48 |
| F10 aliases | nicknames instead of ids | 11 | 12 | 18 | 24 |
| F11 supersession | which value replaced which | 58 | 64 | 57 | 51 |
| F12 abstention | answer not in the record | 40 | 40 | 40 | 40 |

## Versions

- `v1` (2026-10-23): the data behind the October 2026 Knowledge V2 vs V1 report. Question files are post-ambiguity-filter; the preregistration's freeze hashes predate that filter and the pilot validity fixes (see `pre-ambiguity/`).
- `v2` (2026-10-26): adds held-out **world 3** (seed 3, 4,750 docs, 906 questions; hashes match the freeze block in the
  preregistration; the ambiguity filter dropped nothing, so `pre-ambiguity/questions_world3.final.jsonl` is identical)
  and the two world-0 tuning slices. v1 files are unchanged.
  Known quirks, kept on purpose (the data is meant to be messy): many bugs share titles and aliases, some states
  (ticket `pending`, incident `resolved`) are never written in any doc, and a few docs are dated after a question's
  reference date. Findings and per-miss analysis: [firstlanding PR #20240](https://archdev.ai/ArchAstro/firstlanding/pull/20240).
- `v3` (2026-10-28): adds held-out **world 4** (seed 4, 4,812 docs, 930 questions; hashes match the world-4 freeze block
  in the preregistration). Generated at firstlanding `6b0daecc51` with four generator fixes found by reproducing PR #20240:
  `q.attr` reads at question time (#20515); documents state every status transition a gold depends on (#20517);
  questions whose text names a nickname shared by several entities are dropped (#20518); fix-live gold follows what
  release notes, deploy logs and stated docs say, and reverts end liveness (#20532). The ambiguity filter ran before
  the 40-per-type cap; `pre-ambiguity/questions_world4.authored.jsonl` holds all 1,294 reviewed questions before it
  (63 dropped). v1/v2 files are unchanged.
- `v4` (2026-11-17): adds held-out **world 5** (seed 5, `Sim(5, groups=True)`, 5,075 docs incl. 16 epics and 2 projects,
  1,235 questions; hashes match the world-5 freeze block in the preregistration). Plan and prose generated at firstlanding
  `57f95ad73d`, questions authored at `f9cd4e0dea` (pool questions at eight as-of dates, #24611), pool gold re-golded and
  frozen at `90ea3448f9` (#24638: a PR reverted before a `weekly_work` window is finished). New types: `group_members`,
  `group_status`, `group_nickname` and the four F13 pool types (`team_priorities`, `team_risks`, `person_priorities`,
  `weekly_work`), 40 each. Pool gold is `{tier1, tier2, excluded}` ids, not a single answer. Identity forms are off.
  `pre-ambiguity/questions_world5.authored.jsonl` holds all 1,766 reviewed questions from three passes before the
  ambiguity filter (67 dropped). v1–v3 files are unchanged.

## License

[MIT](LICENSE). All companies, people and records in these files are simulated.
