# Claim ledger

Every number smid states about itself in the README and `docs/` has a row
here: the claim, where it is stated, the evidence file, how it was produced,
the commit, and the hardware. If you add or change a number, add or update its
row in the same PR.

The paid GPU runs wrote one journal file per run. Those journals were moved out
of the working tree on 2026-11-10 ([ADR 0018](docs/adr/0018-research-testbed-restructure.md))
and are kept in git history. The links below are permalinks to commit
[`2044e41`](https://github.com/skelf-labs/smid/tree/2044e41/progress), the last
commit that has them; `git show 2044e41:<path>` prints any of them locally.

These runs needed a rented NVIDIA L4 and the optional `ops/` lab, so they
cannot be re-run on a CPU. Every journal records `spend_usd`, the vast.ai
instance, the model, the workload and the measured rows.

## Paired GPU results (Qwen2.5-7B-Instruct, one NVIDIA L4 24 GB, vLLM 0.25.1)

| Claim | Where stated | Evidence | Command | Commit | Hardware |
|---|---|---|---|---|---|
| Best retained batch-8 ratio **0.356×** tuned vLLM (`speedup_vs_baseline 0.356020`); smid 36.09 tok/s vs vLLM 101.37 tok/s; MMLU sentinel 100 / 100 | README headline; `docs/STATUS.md`; `docs/GOALS.md`, `docs/ECOSYSTEM.md`, `docs/EVALUATION.md`, ADR 0017 | [`progress/runs/2026-08-12T1045-750386cc-….md`](https://github.com/skelf-labs/smid/blob/2044e41/progress/runs/2026-08-12T1045-750386cc-25a4-474b-9005-fa9fa22bee61.md) | campaign `l4-splitk8-batch8-qwen7b-l4`, workload `throughput-batch-8`, split-K factor 8 | journal committed in `51d23db` | 1× NVIDIA L4 24 GB (vast.ai instance in the journal) |
| 36.09 tok/s is the median of three factor-8 runs (35.87, 36.09, 36.19; relative MAD 0.28%) | `docs/STATUS.md` ("split-K=8 median") | [`progress/iterations/2026-08-14T0040-splitk-policy-graduation.md`](https://github.com/skelf-labs/smid/blob/2044e41/progress/iterations/2026-08-14T0040-splitk-policy-graduation.md) | runs `750386cc`, `34aef56a` and `692b982e`; validated by `smid-lab telemetry promote-split-k` | `6bef5f3` | as above |
| vLLM "~101.4 tok/s" for that row | `docs/STATUS.md` | same run journal (101.37 tok/s) | as above | `51d23db` | as above |
| Batch-8 single-pass smid 33.54 tok/s (`5477…`), below the gate | `docs/STATUS.md` | [`progress/runs/2026-08-10T1103-5477afb3-….md`](https://github.com/skelf-labs/smid/blob/2044e41/progress/runs/2026-08-10T1103-5477afb3-0091-4cf5-9a25-a7470c559974.md) (vLLM 99.33 tok/s in the same run; ratio 0.337658) | workload `throughput-batch-8`, packed WMMA | `8be3555` | as above |
| Policy run (`187a…`): smid 33.57 tok/s, vLLM 101.47 tok/s, 0.331×, 100 / 100 | `docs/STATUS.md` | [`progress/runs/2026-08-14T1037-187a9f54-….md`](https://github.com/skelf-labs/smid/blob/2044e41/progress/runs/2026-08-14T1037-187a9f54-851b-478a-9d55-8b552ae6cdee.md) | campaign `l4-splitk8-policy-qwen7b-l4` ([`ops/campaigns/l4-splitk8-policy-qwen7b-l4.yaml`](ops/campaigns/l4-splitk8-policy-qwen7b-l4.yaml)) | `6714a35` | as above |
| "Batch 1 exact" (`b28a…`): smid 15.93 tok/s, vLLM 17.43 tok/s, 0.914×, matched | `docs/STATUS.md` | [`progress/runs/2026-08-06T1040-b28a454c-….md`](https://github.com/skelf-labs/smid/blob/2044e41/progress/runs/2026-08-06T1040-b28a454c-6cbd-4cbc-b20a-4ef709280fdd.md) (`speedup_vs_baseline 0.913998`) and the repeat [`progress/runs/2026-08-06T1314-2a03d160-….md`](https://github.com/skelf-labs/smid/blob/2044e41/progress/runs/2026-08-06T1314-2a03d160-e49d-48fe-b58c-df97aa642bf3.md) (rows 15.93 / 17.43 tok/s, 0.914159) | workload `chat-mixed` | `0c39110`, `f913b01` | as above |
| Gap to the old gate "about 4.8×" | `docs/STATUS.md`, `docs/OPTIMIZATION.md` | arithmetic: 1.7 / 0.356 = 4.78 | n/a | n/a | n/a |
| Historical gate ≥1.7× tuned vLLM | README, `docs/GOALS.md`, `docs/EVALUATION.md`, ADR 0012 | a target, not a measurement; every journal above prints `required 1.700000` | n/a | n/a | n/a |

## CPU tests and timings

| Claim | Where stated | Evidence | Command | Commit | Hardware |
|---|---|---|---|---|---|
| Unit tests for the 12 default-member crates: 432 passed, 0 failed, 7 ignored | README (screenshot and text) | [`docs/images/cargo-test.png`](docs/images/cargo-test.png) (per-crate counts) | `cargo test --lib` | screenshot taken in `2c688e5` (only its corner label changed since) | Local CPU, no GPU |
| First fresh-clone run of the library commands about 3 minutes; lab commands about 2 more; 15–20 minutes from a clean machine | README "Try it on a CPU"; `CONTRIBUTING.md` | maintainer timing, no saved log | the three library commands in `CONTRIBUTING.md` | `a079d82` | 24-core CPU |

## Method thresholds (rules, not results)

These are rules of the protocol, so they have no evidence file: attribute at
least 90% of end-to-end time before optimising (`docs/OPTIMIZATION.md`,
ADR 0015, `docs/GOALS.md`); `nvidia-smi` sampled every 100 ms; reject runs with
fewer than ten valid samples or more than 10% failed queries; three retained
pairs and relative MAD ≤ 3% for a gate claim (`docs/EVALUATION.md`).

## Third-party figures

[`docs/research/commercial-relevance-survey.md`](docs/research/commercial-relevance-survey.md)
quotes figures from other projects and vendors (MPK/Mirage speedups, GPU
prices, download counts) with a link to each source next to the number. Its
bandwidth-floor arithmetic (about 158 tok/s at batch 8) is marked in the text
as the author's own unchecked derivation.
