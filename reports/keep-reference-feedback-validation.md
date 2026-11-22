# KEEP compatibility fixes from the ETL review

Date: 2026-11-21. This correction uses the latest feedback in **Plan KEEP OG API and notebook**, including its explicitly generated review probes. Changes are confined to KEEP source, documentation and new synthetic outputs in this checkout. The ETL harness, pinned PyHealth checkout, existing notebooks, earlier probe results and Kaizen records were read-only. No training, private data, Git setup, commit or publication was performed.

## Feedback and fixes

| Review finding | KEEP correction | Fresh evidence |
|---|---|---|
| Retired ICD sources discarded valid mappings, changing raw histories and patient counts | Retain ICD9CM/ICD10CM sources even with `invalid_reason=D/U`; continue excluding invalid `Maps to` relationships | Both retired-source unit cases pass. The original ETL retired-source probe now reports exact equality at all four boundaries. |
| Raw mapping-target eligibility differed despite identical graph settings | Keep every positive target ID from a valid mapping relationship, including non-Condition, invalid, nonstandard, other-vocabulary and absent-metadata targets. Defer eligibility/classification to roll-up. | Raw histories expose all IDs and no false `empty_icd_mapping`; roll-up emits explicit failure statuses and excludes ineligible targets. The ETL non-Condition/invalid-target probe now passes histories as well as graph, roll-up and counts. |
| `.1234561` and `.1234569` silently became `.123456` | Reject textual precision beyond six fractional digits before `datetime.fromisoformat`; support dot/comma fractions and reject excess trailing zero digits too | Both reported examples fail explicitly; valid `.123456` is preserved. CSV builds reject unsupported precision without publishing a bundle. |

Graph construction remains governed by the active-standard-SNOMED-Condition profile. Raw mapper output is a different stage. Valid mapping links do not imply that their targets qualify for the graph or roll-up. The reference continues to compute these rules independently, without importing PyHealth.

New v1 manifests add `mapping_contract` (version `keep-reference-raw-mapping-v2`) and `timestamp_contract`. They declare the rules above without changing the settings keys, config schema, CLI, artifact headers or ETL's existing representation bridge. Earlier bundles missing these declarations retain their original metadata; their raw-mapping policy must not be inferred from the new defaults. The existing ETL bridge preserves the additional fields but does not yet negotiate these contracts separately, so source pinning and the executed probes remain part of the compatibility evidence.

## Results actually executed

**56 tests passed**, zero failures/errors/skips, with one legacy model test deliberately deselected: 40 reference checks and 16 affected nontraining preparation-contract checks. Seven targeted regressions first reproduced the reviewed failures before the fixes. Ruff, formatting verification and `git diff --check` passed. No new dependencies or training environment changes were needed.

The unchanged ETL harness then generated fresh common CSVs and independently ran both implementations for each scenario:

| Generated scenario | Histories | Retained/uncut graphs | Roll-up | Raw counts | Exit |
|---|---|---|---|---|---|
| Baseline | equal | equal | equal | equal | 0 |
| Retired ICD source with valid links | equal | equal | equal | equal | 0 |
| Additional non-Condition and invalid targets | equal | equal | equal | equal | 0 |

The PyHealth pin is `46261db82f68ecd5820c204f333f288a6720ce13`; KEEP remains an uncommitted working tree based on `89cb4823212d1a89cd57bb717731b68e7f10c789`. The [sanitized JSON evidence](keep-reference-feedback-validation.json) records exact executed KEEP source hashes, ETL harness hashes, input digests, runtime, boundary results and both additive contracts. Author-reference coverage remains explicitly missing. These are synthetic reconstruction comparisons, not author-artifact parity or published-result replication.

The timestamp probe is KEEP-only: two overprecision inputs are rejected, and a supported microsecond input is retained exactly. **The current ETL adapter still rejects fractional datetime input**, including valid microseconds. That adapter enhancement remains ETL-owned; this session does not claim fractional-second end-to-end parity or a freshly executed notebook.

## Reproduce without editing siblings

```sh
.venv-preprocessing/bin/python -m pytest -q tests/test_reference.py tests/test_contracts.py \
  -k 'not released_glove_checkpoint' --junitxml=.keep-work/reference-feedback-tests.xml
.venv-reference/bin/python scripts/check_reference_etl_compatibility.py \
  --etl-checkout ETL_CHECKOUT --etl-python ETL_PYTHON \
  --pyhealth-checkout PINNED_PYHEALTH_CHECKOUT \
  --keep-python .venv-reference/bin/python \
  --output .keep-work/etl-feedback-compatibility
```

The uppercase tokens denote explicit public sibling/interpreter locations; actual local paths are omitted from public evidence. The tested ETL interpreter belongs to the pinned PyHealth worktree, as documented by the ETL project. The helper requires fresh output directories and writes its generated CSVs, synthetic configs, Dask caches, logs and machine-readable summary only under `--output`. It does not run the earlier reproduction script in place or overwrite sibling outputs. PyHealth's local worker needs loopback sockets.

The [current API guide](../docs/keep-reference.md) describes the stage rules and the additive manifest fields. ETL can continue its existing invocation and inspect these declarations when checking a producer's assumptions. Its whole-second restriction remains visible rather than being hidden through timestamp truncation.
