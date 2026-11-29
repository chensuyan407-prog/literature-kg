---
name: literature-kg
description: Build an evidence-bound knowledge graph from one or more scientific papers (JATS/JSON paragraphs, XML, Markdown or PDF), with every node and edge tied to source_id + paragraph_id + verbatim quote, cross-paper alias alignment that records merge basis and refused merges, conflict records, executed graph queries, and exported graph files (JSON, CSV, GraphML, Mermaid, DOT, HTML, SVG/PNG). Use for 文献知识图谱构建 / entity-relation extraction / evidence binding / graph query / incremental update tasks.
---

# literature-kg — 文献知识图谱构建 (evidence-bound)

You read the papers and extract entities, relations, cross-paper decisions, and queries. The scripts
flatten inputs into paragraphs with organiser IDs, verify every quote against its cited paragraph,
enforce the relation schema, align aliases under fixed rules, run queries, export, and self-check.
Nothing enters the graph without a verbatim quote found in the cited paragraph.

## 1. Main Pipeline Commands (cross-shell single-line `python`)

Use `python` (or `python3` if `python` is absent) with the skill scripts directory (`/skills/weekly-skill/scripts`, `/app/submission/scripts`, or `submission/scripts`):

- **Step A (Ingest)**:
  `python /skills/weekly-skill/scripts/ingest.py --input /input --work /app/work`
- **Step B (Incremental chunked extract via `kg_add.py`, recommended to save tokens)**:
  `python /skills/weekly-skill/scripts/kg_add.py --work /app/work --source <source_id> --data @/app/work/chunk.json`
- **Step C (Full pipeline: build + query + export + check)**:
  `python /skills/weekly-skill/scripts/run_all.py --input /input --work /app/work --out /app/output`
- **Incremental update**: add `--previous <old>/graph/graph.json` to `run_all.py`.
- **Quote lookup helper**:
  `python /skills/weekly-skill/scripts/find_text.py --work /app/work --source <source_id> "<phrase>"`

## 2. Workflow & Chunking Rules (CRITICAL: keep every reply < 6k tokens)

1. **Ingest**: Run Step A. Check `/app/work/corpus/ingest_report.json` (`sources[].corpus_file`, `location_kind`, `warnings`). Organiser JSON/JATS IDs (`p-0012`) are **not PDF pages**. PDF text layers give `p<page>-para<n>` (real pages); `.md`/`.txt` give `selfmade-mdNNN`. Root DOI/title/authors in `case.json` belong to the **primary** paper only.
2. **Chunked Extract (MANDATORY: `<=12` entities + `<=12` relations per call, `<6k` tokens per reply)**:
   - **Query first**: turn `task.md` into 3–5 answerable questions. For each, capture the minimum entities, relations, values, units, conditions, and evidence needed; then expand to supporting context. Prioritise at least one non-author relation per paper and three queries that return results.
   - Read `/app/work/corpus/<safe_source_id>.txt` (`[paragraph_id] (section) text`).
   - **Never** put large JSON on the command line. Write chunks to a UTF-8 JSON file and pass `--data @/path/to/chunk.json`; use `paragraph_id` + a distinctive `anchor` from the evidence sentence. `kg_add.py` expands the anchor to a verbatim quote and stops the chunk if the anchor cannot be matched.
   - For large papers (>30 entities/relations), split into `.part1.json`, `.part2.json`, etc. via `--out /app/work/extract/<safe_source_id>.part2.json`.
   - Write primary paper first and run Step C once for an early honest partial result.
3. **Cross-paper & Conflicts** (optional `/app/work/extract/alignment_overrides.json`):
   `{"merge": [["A","B","reason"]], "split": [["A","B","reason"]], "conflicts": [{"kind":"interpretation_conflict","about":[...],"reason":"...","evidence":[{"source_id","paragraph_id","quote"},...]}]}`.
   Never write an edge whose subject and object come from different papers.
4. **Queries** (`/app/work/queries.json`, `>= 3` real questions from `task.md`):
   ops: `find NAME` · `neighbors NAME` · `path A B` · `type TYPE` · `predicate P1,P2` · `shared` · `uncertain` · `evidence ID`.
   (`shared`, `type Measurement`, `uncertain` are also added automatically).
5. **Run & Fix**: Run Step C. Review `status_detail`, `check_report.json`, `ingest_report.json`, and rejections grouped by reason. Use `find_text.py` to batch-locate anchors, then repair high-value rejected items that affect task answers, reported values, or conditions; leave other rejected items honestly listed. Avoid repeated one-item repair cycles. Optional: `/app/work/contract_fill.json` for non-graph `output_contract` fields; `/app/work/notes.json` (`{"uncertainty":[...],"not_reported":[...]}`).

## 3. Extract Schema & Minimal Example

### Entity & Relation Fields
- **Entity**: `key` (short id), `name` (full name), `type` (see below), `aliases` (list), `attributes` (dict, e.g. `{"value": "334.45", "unit": "mg/g"}`), `mentions` (`[{"paragraph_id": "...", "anchor": "first 6 words..."}]` or `"quote": "verbatim 12-300 chars"`).
- **Relation**: `subject` (key/name), `predicate` (see table), `object` (key/name), `paragraph_id`, `anchor` (or `quote`), `conditions` (dict, optional), `strength` (`direct|indirect|hedged|cited`), `attribution` (`author|cited`).

```json
{"source_id": "paper-A",
 "entities": [
  {"key": "MGO", "name": "magnetically modified graphene oxide composite", "type": "Sample", "aliases": ["MGO"],
   "mentions": [{"paragraph_id": "p-0001", "anchor": "using a magnetically modified graphene oxide"}]},
  {"key": "qmax", "name": "qmax for lactic acid", "type": "Measurement", "attributes": {"value": "334.45", "unit": "mg/g"},
   "mentions": [{"paragraph_id": "p-0055", "anchor": "The maximum adsorption capacity of MGO"}]}],
 "relations": [
  {"subject": "MGO", "predicate": "HAS_RESULT", "object": "qmax", "conditions": {"T": "25 °C"},
   "paragraph_id": "p-0055", "anchor": "The maximum adsorption capacity of MGO", "strength": "direct"}],
 "not_reported": [{"item": "BET surface area", "note": "not measured (p-0104)"}]}
```

## 4. Entity Types & Predicate Constraints (Self-Contained Reference)

- **Concept Types** (cross-paper mergeable on equal normalised **full name**): `Material, Method, Task, Metric, Instrument, Mechanism, Researcher`.
- **Instance Types** (paper-scoped, never merged across papers): `Sample, Measurement, Conclusion, Dataset, Model, Condition, Paper`.
- Authors come from manifest automatically (`Researcher -AUTHOR_OF-> Paper`). Only extract entities named in the paper.

| Predicate | Allowed Subject Types | Allowed Object Types | Meaning |
| :--- | :--- | :--- | :--- |
| `AUTHOR_OF` | `Researcher` | `Paper` | researcher wrote paper |
| `STUDIES` | `Paper, Method, Sample, Model` | `Task, Material` | addresses task / studies material |
| `USES` | `Paper, Method, Sample, Model, Task, Measurement` | `Method, Material, Dataset, Instrument, Model, Metric` | uses method/material/dataset/instrument |
| `PREPARED_FROM` | `Sample, Material` | `Material, Sample` | made from / modified with |
| `INSTANCE_OF` | `Sample, Model, Dataset` | `Material, Method, Dataset` | paper-specific instance of concept |
| `CHARACTERIZED_BY` | `Sample, Material, Model` | `Method, Instrument` | characterised / analysed with |
| `HAS_RESULT` | `Sample, Material, Method, Model, Paper` | `Measurement` | reported value / observation |
| `MEASURED_BY` | `Measurement` | `Metric, Method, Instrument` | quantity / method of value |
| `UNDER_CONDITION` | `Measurement, Conclusion, Sample` | `Condition` | holds under this condition |
| `FITS` | `Method, Model` | `Measurement, Sample` | model describes the data |
| `OUTPERFORMS` | `ANY - {Researcher, Paper}` | `ANY - {Researcher, Paper}` | subject better than object |
| `COMPARED_WITH` | `ANY - {Researcher}` | `ANY - {Researcher}` | explicit comparison without winner |
| `SUPPORTS` | `Measurement, Conclusion, Method, Sample` | `Conclusion` | evidence supports claim |
| `CONTRADICTS` | `Measurement, Conclusion` | `Conclusion, Measurement` | evidence contradicts claim |
| `CONCLUDES` | `Paper` | `Conclusion` | paper states this conclusion |
| `PART_OF` | `ANY` | `ANY` | component / sub-step of |
| `TESTED_ON` | `Sample, Material, Method, Model` | `Material, Sample, Dataset, Task` | tested with target/dataset/task |
| `ATTRIBUTED_TO` | `Measurement, Conclusion, Sample` | `Mechanism, Conclusion, Material, Metric` | explained by mechanism / cause |
| `INVOLVES` | `Sample, Material, Method, Conclusion` | `Mechanism` | process involves mechanism |
| `APPLIED_TO` | `Method, Material, Sample, Model` | `Task, Material, Sample, Dataset` | applied to target / task |

### `REJECTED` reasons (exact strings written by `build_graph.py`; grep `rejected[].reason`)
- `no mention quote found in the cited paragraph`: no entity `mentions` quote is verbatim in its `paragraph_id` (fix with `find_text.py`, or give `anchor`).
- `relation quote not found in the cited paragraph`: relation `quote` / `anchor` does not match its `paragraph_id`.
- `predicate '<X>' not in vocabulary [...]`: predicate not in the table above.
- `<PRED> does not allow <TypeA> -> <TypeB>`: subject or object type violates the predicate table.
- `subject/object key not found among accepted entities of <source>`: `subject`/`object` must be a `key` or `name` declared in `entities` of the same paper (its entity may itself have been rejected).
- `missing name or unknown type`: entity without `name` or with a type outside the list.
- Not rejections: `entity_not_mentioned`-style cases become `flags` / `needs_review` on the edge (visible in `uncertainty`); approximate quotes are accepted and listed in `uncertainty`.
- `anchor` (first ~6 words) is expanded to a verbatim quote by `build_graph.py` as well as by `kg_add.py`.

## 5. Outputs & Failure Handling

- `result.json` aligns `case_id`, `status` (`success|partial|failed`), `status_reason`, `output_contract` fields, inline `graph.nodes` / `graph.edges`, `queries`, `alignment`, `conflicts`, `rejected`, `rejection_by_source`, `not_reported`, `uncertainty`.
- `partial` is set for a missing paper's relations, fewer than 3 answered queries, unreadable input, or a required output field left null. Figure-only PDF pages (<=20% of a PDF) are a warning in `uncertainty`, not `partial`.
- If `ingest` is `partial` (missing text, scanned/encrypted PDF), never fabricate content; mark `status: partial` and explain in `notes.json`.
