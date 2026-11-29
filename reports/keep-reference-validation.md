# Independent CSV reference: KEEP-side handoff and validation

Historical checkpoint before the ETL mapping/precision feedback. For current-source validation and fresh sibling integration results, see [the compatibility correction](keep-reference-feedback-validation.md). The 42-check count and fingerprints below describe the earlier source snapshot.

Date: 2026-11-21. Implemented `keep_reference` against the corrected C-0014 goal: independently read common CSVs and expose all four boundaries for KEEP ETL. This session changed only the supplied KEEP checkout. No sibling project, Kaizen record, contribution status or Git setup was changed. No training or private data was run.

**42 checks passed**, with zero failures/errors/skips: 26 new reference checks and 16 existing nontraining preparation-contract checks. One legacy model test was deliberately deselected. Ruff, formatting verification and `git diff --check` passed. These are fresh results, separate from the historical 36-test preparation/training report. [Machine-readable evidence](keep-reference-validation.json) records the exact source/input/output fingerprints, matched settings and commands.

## Released producer audit

The inspected release is `89cb4823212d1a89cd57bb717731b68e7f10c789`. Its tracked Python files were searched for CSV reads, condition-occurrence/ancestor processing, roll-up and artifact loads, and the relevant consumers inspected. Absence findings apply to this tracked release, not unpublished author code.

| Raw boundary | Released computation actually present | New independent producer |
|---|---|---|
| OMOP history records | `cohorts_patients/create_cohort_sentence.py::load_data` reads already-rolled-up rows. `process_positive_cases` and `process_negative_cases` produce downstream prediction histories. No source-diagnosis reader was found. | `keep_reference.histories.read_histories`: raw CSV identity, canonical-ID precedence, ICD fallback, source times and mapping outcomes. |
| Ontology graphs | `trained_embeddings/our_embeddings/train_node2vec.py` loads a prepared hierarchy and vocabulary. `pretrained_embeddings/get_embeddings.py` reads concept descriptions and loads a prepared graph. `utils.py::Graph` is a generic container. | `keep_reference.ontology.load_ontology`: independently derives concept validity, closure depths, direct edges, retained nodes, overlays and ICD lookup from CSVs. |
| Ancestor targets | No released raw-input producer for the requested source-universe target mapping was found. The downstream projection does not supply it. | `keep_reference.rollup.source_universe`, `rollup_sources`, `rollup_histories`: full source statuses, identity/multi-parent targets and distinct diagnosis unions. |
| Raw counts | `trained_embeddings/our_embeddings/train_glove.py` loads a prepared matrix and enumerates positive entries for training. It does not aggregate source patient histories. | `keep_reference.counts.count_cooccurrence`: complete-history presence and integer patient pairs with explicit axes. |

All four new producers are labeled **`keep_reconstruction`**. The preserved PyHealth-backed exporter is not relabeled independent. The pinned author positive/control comparison remains a conditional downstream projection check, outside these four raw producer comparisons.

## Fixture derivation and observations

The expected values in [`tests/fixtures/reference_expected.toml`](../tests/fixtures/reference_expected.toml) were specified independently of either producer. Sharing public input generation does not share a reader, mapper, graph algorithm, roll-up, counter or produced axis. The reference build passes with third-party site packages disabled and with an explicit subprocess import block on PyHealth and the preparation package.

The retained native index is `(10,20,30,40,100,200,250,300)` for `N1,N2,N3,N4,B,Z,W,A`. The root-to-N4 chain branches to B and A, converging at depth-six X=900. `all_retained(X)` is `{10,20,30,40,100,300}`; `first_retained(X)` is `{100,300}`. Y=990 has only a closure parent Z: closure traversal yields `{10,20,30,40,200}`, while direct-only traversal yields `no_target`. Z and W remain direct-graph isolates. The retained graph has five direct edges; the uncut graph has eleven nodes and eight direct edges.

Patients 1 and 2 each establish the six X targets using two source diagnoses, spanning visits in one case and sharing a visit in another. Patient 3's one multi-target diagnosis plus a copied row establishes no condition. Patient 4's two Z diagnoses yield a diagonal count of one. Patient 5 has no diagnoses and remains an empty patient. Patient 6 exercises canonical precedence, datetime/date/missing-time handling and mapping/roll-up failures without establishing a condition.

The resulting fifteen unique diagnoses produce an 8×8 matrix: a six-target block of twos, Z's diagonal of one, a zero W row/column and 37 nonzero coordinates. Original IDs, source concepts, source values and times remain in the raw history boundary. Repeated paths or multiple ICD targets cannot supply the second occurrence for one diagnosis.

## Commands executed

```sh
.venv-preprocessing/bin/python -S -m keep_reference fixture --output .keep-work/common-csv
.venv-preprocessing/bin/python -S -m keep_reference build \
  --config examples/keep_reference.toml --output .keep-work/reference-v1
.venv-preprocessing/bin/python -S -m keep_reference validate .keep-work/reference-v1
.venv-preprocessing/bin/python -m pytest -q tests/test_reference.py tests/test_contracts.py \
  -k 'not released_glove_checkpoint' --junitxml=.keep-work/reference-tests.xml
.venv-preprocessing/bin/ruff check keep_reference keep_preprocessing tests scripts
.venv-preprocessing/bin/ruff format --check keep_reference keep_preprocessing tests scripts
git diff --check
```

A fresh `.venv-reference` with no installed packages also rebuilt the config into `.keep-work/reference-clean-venv`; its entire manifest matched the first build. The [setup and interface guide](../docs/keep-reference.md) gives portable setup commands. Existing destinations are refused; use fresh names when rerunning.

Tests check exact raw fields, patient membership, retained/uncut graphs, targets and every expected matrix coordinate. Honest independent permutations of both axes pass when values follow IDs. Wrong ID/value associations, missing axes, changed histories, removed edges, changed targets, altered presence and changed counts fail. Missing boundary execution is not success. Native status vocabulary survives through explicit semantic mappings. Row permutations and different process hash seeds preserve payload hashes; repeated identical inputs preserve the entire manifest. This path has no cache, preventing stale cached results.

## Handoff and claim limits

Invoke `python -S -m keep_reference build --config CONFIG --output NEW_DIRECTORY` in a subprocess rooted at the explicitly supplied KEEP checkout. Supply an absolute config path and an ETL-approved output directory. [`docs/keep-reference.md`](../docs/keep-reference.md) documents `keep-comparison-v1`, source guards and public stage APIs. Supplementary `rolled_histories.jsonl` supports conditional counter experiments without replacing raw `histories.jsonl`.

`load_bundle` and `validate_bundle` check integrity and consistency; they do not assert parity with PyHealth. Each side must derive its own universes and axes. ETL must compare full patient/source/node/axis coverage, align both matrix axes by ID, display differences and literally assert each boundary. Conditional runs must name their supplied inputs and producer.

Completed here: the KEEP-side reconstruction, CSV/stage APIs, provenance, generated sample bundle and tested ETL-facing contract. Still ETL-owned: its PyHealth adapter, two-side comparisons, coverage statuses, headless report and executed presentation notebook. The adapter must implement or report differences in the explicit date fallback and datetime precision contract. This work alone does not complete the corrected C-0014 notebook criteria.

Author graph/target/raw-count references remain `missing_reference`. Reconstruction fixtures do not establish unpublished author parity. No real-data correctness, large-release scalability, clinical benefit or published-result replication is claimed. The added reference CI job has not run remotely. Changes remain uncommitted and unpublished.
