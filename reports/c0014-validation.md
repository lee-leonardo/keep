# C-0014 preprocessing validation

Date: 2026-11-21. All inputs in this report are generated synthetic data. The candidate is an uncommitted working tree based on KEEP `89cb4823212d1a89cd57bb717731b68e7f10c789`. The machine-readable [validation summary](c0014-validation.json) records the candidate preprocessing source fingerprint, input and payload fingerprints, runtime, comparison source hash, commands and consumer results. Nothing was committed or published.

The final evidence command completed with **36 passed, zero failures, zero errors, zero skips**. Ruff checks, Ruff formatting verification, dependency compatibility checks for both isolated environments, and `git diff --check` passed. The preprocessing runtime is Python 3.12.12 with PyHealth pinned to `46261db82f68ecd5820c204f333f288a6720ce13`. Both consumers completed on CPU with finite losses and vectors. Package versions and the exact measured smoke values are in the JSON summary.

## Claims, comparators and boundaries

| Claim | Reference | Expected check and evidence | Comparison boundary |
|---|---|---|---|
| Retained ontology membership follows the reconstructed graph contract | [Manuscript A.1.1](https://arxiv.org/html/2510.05049v1#A1.SS1.SSS1); hand-derived fixture | Exact seven IDs, depths, five direct edges and one isolate, checked in `test_exact_graph_rollup_and_raw_counts` | Root exclusion, active/standard filtering, direction and isolates are explicit reconstruction choices. Matched author graph unavailable. |
| Deep-source roll-up preserves multiple targets and convergent paths deduplicate | [Manuscript A.4](https://arxiv.org/html/2510.05049v1#A1.SS4); independent expected target sets | `X` maps to six targets under `all_retained` and two under `first_retained`; retained `A` maps to itself; Z's closure link does not become an exported direct edge | Exact author transitive-target policy remains unresolved. The selected `all_retained` profile is a reconstruction, not established author parity. |
| Whole-history patient counts and diagnosis identity are correct under the selected contract | Manuscript A.4; hand-written dense expected matrices | Exact 7×7 matrix and 3×3 narrow regression; cross-visit and same-visit diagnoses, mapping convergence, duplicated copies, zero rows and prevalence-one diagonal | Source diagnosis identity, post-roll-up thresholding, mirrored patient increments and prevalence diagonals are operational choices. Matched author count matrix unavailable. |
| Prediction-history membership and included labels agree on supported input | [Manuscript B.3.1](https://arxiv.org/html/2510.05049v1#A2.SS3.SSS1); untouched `process_positive_cases` and `process_negative_cases` from KEEP `89cb482` | Exact comparison on already-rolled-up unique diagnosis-to-target rows; strict censoring, included positive and control, excluded case, exact-cutoff second occurrence | Shared date-only input domain. Raw readers, diagnosis identities and sequence ordering are separate fork contracts. Outcome/cohort derivation and classifier training are outside this check. |
| Canonical artifacts repeat across execution conditions | Fresh Python processes and the same hand-derived expectations | Source rows permuted, `PYTHONHASHSEED` varied, OMOP/MIMIC warm caches, and changed vocabulary/policy cache namespaces | Payloads match across row permutations; input-file checksums legitimately change. Same-input warm rebuilds have identical entire manifests. |
| Consumers receive aligned, unchanged inputs | Bundle-backed released scripts; sentinel vectors and sparse/dense quantile comparison | Exact loaded edges/triples; numeric row-key lookup; rejected index permutations and stale graph fingerprints; seeded CPU Node2Vec→GloVe smoke runs | Compatibility and finite numerical execution. These runs do not reproduce paper embeddings, figures, tables or predictive performance. |

The [published paper record](https://proceedings.mlr.press/v287/elhussein25a.html) identifies the publication; appendix-specific checks cite manuscript v1 explicitly. The [released GloVe source](https://github.com/G2Lab/keep/blob/89cb4823212d1a89cd57bb717731b68e7f10c789/trained_embeddings/our_embeddings/train_glove.py) uses Adagrad and default cosine regularization, while the [manuscript algorithm](https://arxiv.org/html/2510.05049v1#A1) specifies AdamW and squared distance. The bundle path preserves the released objective and uses recorded deterministic sparse batches; this is not a claim of a matched training protocol.

## Worked diagnosis-to-count trace

The input graph is `Disease → N1 → N2 → N3 → N4`, with `N4 → B`, `N4 → A`, and both `B → X` and `A → X`. Root depth is zero. N1…N4 have depths one through four; B and A have depth five; X has depth six. Z has depth five in the closure with a separation-one N4→Z link, but no retained direct edge.

The shared index is `(N1=10, N2=20, N3=30, N4=40, B=100, Z=200, A=300)`. Root and X are excluded from this index. X remains available as a mapping source.

Patient 1 has distinct diagnoses `ICD9CM:0010` at admission 11 on January 1 and `ICD10CM:0010` at admission 12 on January 2. Both map to X. Each diagnosis's target set is `{10,20,30,40,100,300}`. Every target therefore has two qualifying diagnoses. Patient 2 has I214 and k.1 diagnoses in the same visit. k.1 maps to X and B, but B is included only once in that diagnosis's target union. Patient 2 establishes the same target set. Patient 3 has one k.1 diagnosis and an exact copied row, which collapse to one occurrence and establish no condition.

Consequently, raw `X[B,A] = 2`, and every entry in the six-target square block is two. Z's row and column remain zero. An extra patient with two distinct Z diagnoses changes only `X[Z,Z]` to one. This value remains in the raw bundle even when the GloVe training view drops count-one entries or diagonals.

Prediction histories are separate. With patient 1's index date at January 2, the second diagnosis lies exactly at the cutoff, so the condition set is excluded from that positive-case history. It still contributes to complete-history empirical counts. A fitting-patient selection can separately restrict which patients contribute to that matrix.

## Reproduce and inspect the results

Install the two locked Python 3.12 environments using [the setup guide](../docs/preprocessing.md). Then run:

```sh
.venv-preprocessing/bin/python scripts/validate_c0014.py \
  --training-python .venv/bin/python --output .keep-work/c0014-final-review
.venv-preprocessing/bin/ruff check keep_preprocessing tests scripts
.venv-preprocessing/bin/ruff format --check keep_preprocessing tests scripts
git diff --check
```

Use a fresh review directory when rerunning. `summary.json` is sanitized and suitable for comparison; its accompanying logs and JUnit file are local execution evidence. Fixture expectations are checked in at [`tests/fixtures/expected.json`](../tests/fixtures/expected.json). The CI workflow repeats these commands on a macOS CPU runner; remote CI execution has not been observed in this session.

## Evidence status and remaining dependencies

- **Paper behavior checked:** exact fixture results corroborate the explicitly reconstructed preprocessing behavior. This does not resolve choices absent from the paper.
- **Released code parity:** exact patient membership, concept sets and included labels are compared against both pinned author history functions on supported shared inputs. The candidate GloVe class also loads an original-class checkpoint and produces the same loss and regularization on a controlled CPU input.
- **Author artifact parity:** unavailable. Exact author graph, roll-up targets and pre-filter matrix require matched vocabulary, cohort, filtering and stage outputs.
- **Published result replication:** outside this contribution and not claimed.

Validation used a tiny synthetic vocabulary and cohort. Real Athena/MIMIC execution, large-data memory and runtime, and clinical validity have not been established. No private input paths were inspected or inferred. The fork accepts supplied labels and index dates; it does not recreate the paper's outcome definitions, random history truncation or held-out classifier evaluation.

During validation, the reader initially needed local-loopback access for Dask. A first evidence-runner pass also exposed a Python-venv symlink resolution error after its preprocessing assertions passed; the runner now preserves the environment entry point. The final command and suite result are recorded in the JSON summary, distinguishing completed validation from these development failures.
