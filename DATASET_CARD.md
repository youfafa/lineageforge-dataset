# LineageForge Dataset Card

## Dataset

The full LineageForge benchmark accompanies our arXiv preprint [*LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale*](https://arxiv.org/abs/2611.37105) (`arXiv:2611.37105`) and comprises **994 verified dataset records** (**907 Strong**, **60 Acceptable**, and **27 Weak**; **689** independent split groups) constructed from vulnerabilities observed in **8** real-world smart contract attacks (3 Strong-50 lineages and 5 Strong-150 lineages).

**Public release scope (2026-11-30):** We currently publicly release **5 lineages**—all three Strong-50 lineages (**GPU**, **MURE**, and **SorStaking**) and two Strong-150 lineages (**Legendary** and **ODOS**), totaling **495 verified records** (**456 Strong**, **30 Acceptable**, **9 Weak**; **393** independent split groups). The remaining three Strong-150 lineages (**BCBC**, **ByToken**, and **Carol**, totaling **499 records**) will be released in full upon paper acceptance.

Each dataset record contains a **protected contract S1**, its corresponding **vulnerable contract S2**, executable **proof-of-concept (PoC) attacks**, and the execution environment. Every record is distributed in a single unified format directly usable for both model training/evaluation and Foundry PoC replay: `s1/` and `s2/` are byte-identical to the target contracts executed in `poc/s1/` and `poc/s2/`.

| Lineage | Directory identifier | Tier | Strong | Acceptable | Weak | Records | Split groups | Release status |
| :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **GPU** | `gpu_self_transfer_balance_inflation` | Strong-50 | 50 | 0 | 0 | **50** | 35 | Public |
| **Legendary** | `legendarymoneymonnft_ecrecover_zero_signature_bypass` | Strong-150 | 154 | 10 | 0 | **164** | 128 | Public |
| **MURE** | `muredistribution_erc1271_arbitrary_signer_bypass` | Strong-50 | 50 | 1 | 2 | **53** | 45 | Public |
| **ODOS** | `odos_isvalidsigimpl_erc6492_side_effect_call` | Strong-150 | 151 | 10 | 0 | **161** | 133 | Public |
| **SorStaking** | `sorstaking_withdraw_reward_not_consumed` | Strong-50 | 51 | 9 | 7 | **67** | 52 | Public |
| *Public subtotal* | *5 lineages* | *3 Strong-50 + 2 Strong-150* | **456** | **30** | **9** | **495** | **393** | *Available now* |
| **BCBC** | `bsc_bcbc_setreward_reward_authority` | Strong-150 | 150 | 23 | 8 | **181** | 57 | Upon acceptance |
| **ByToken** | `bytoken_public_triggerautoburn_pool_reserve_shift` | Strong-150 | 151 | 4 | 10 | **165** | 107 | Upon acceptance |
| **Carol** | `carolprotocol_sell_accounting_lag` | Strong-150 | 150 | 3 | 0 | **153** | 132 | Upon acceptance |
| **Full dataset total** | **8 lineages** | **3 Strong-50 + 5 Strong-150** | **907** | **60** | **27** | **994** | **689** | *5 public / 3 held* |

The [README](README.md) provides download links, the archive layout, a Foundry reproduction example, and incident references.

### Public archive checksums (SHA-256)

| Archive | Directory identifier | Pairs | Size (bytes) | SHA-256 |
| :--- | :--- | ---: | ---: | :--- |
| [`GPU.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/GPU.zip) | `gpu_self_transfer_balance_inflation` | 50 | 712,217 | `fc4a27932704bbeafd26a7becaa7cae21b97b0048378c27ebb6a9c9c2030a9de` |
| [`Legendary.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/Legendary.zip) | `legendarymoneymonnft_ecrecover_zero_signature_bypass` | 164 | 6,778,111 | `03e3321dc332cc0f9692db96be626ad12b724d083f6b60f1e3201fa3841cd151` |
| [`MURE.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/MURE.zip) | `muredistribution_erc1271_arbitrary_signer_bypass` | 53 | 4,903,069 | `76fa5e88eff9da69532e25334ca7b0f637809eac9df3cfface6ec60a9ad65d93` |
| [`ODOS.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/ODOS.zip) | `odos_isvalidsigimpl_erc6492_side_effect_call` | 161 | 10,418,346 | `0c97558cdbf30e025cafc29d8979f6ab70c1d7f80f58aeb71c29beffeea9fb7b` |
| [`SorStaking.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/SorStaking.zip) | `sorstaking_withdraw_reward_not_consumed` | 67 | 4,195,785 | `a9201517119cf1f500681b31dc59e0919d636f9ac7426537a8a185cc5a467068` |

## Source processing

The source contracts come from the [Sourcify verified contract corpus](https://docs.sourcify.dev/docs/repository/download-dataset/). LineageForge identifies compatible contracts, constructs S1 and S2, and adapts the corresponding PoCs. The [incident references](README.md#incident-references) list the verified source incident contracts and attack transactions for all eight lineages.

All released records are normalized under `unified_clean_v1` (`model_calls = 0`):

- Ordinary and NatSpec comments are removed from Solidity files while preserving existing copyright/SPDX licence notices and `@solidity` compiler directive comments (such as `memory-safe-assembly`).
- Line endings and formatting are canonically standardized identically across `s1/` and `s2/`, and every target source file in `s1/` and `s2/` is verified byte-identical to its counterpart in `poc/s1/` and `poc/s2/`.
- Across the **5 publicly released lineages** (**495** records, **18,586** Solidity file instances), **238,932** ordinary comments were removed and **3,198** `@solidity` compiler directive comments were preserved verbatim. Each case's `cleaning_report.json` records file-level SHA-256 digests and preprocessing counts.

## PoC execution records

Every publicly released record is backed by freshly executed passing Foundry runs on both sides: **990 passing PoC executions** (`1,787` passed test occurrences, zero skipped or failed tests) across the **495** public records (**1,988** passing executions and `3,565` passed test occurrences across the full **994**-record dataset).

Each PoC project (`poc/s1/` and `poc/s2/`) includes `result.json` and `forge.log`. The case's `manifest.json` records the Forge version (`forge 1.5.1-stable`), test path, replay recipe, and SHA-256 digests of all package files.

To reproduce a recorded execution, install the Forge version specified in `manifest.json`, retain the project's configuration and dependencies, and run the command stored in `result.json` or on the first line of `forge.log` from `poc/s1/` and `poc/s2/`. Both test runs are expected to pass: the S2 test checks that the exploit succeeds, and the S1 test checks that it is blocked.

## Labels, splitting metadata, and catalog

The catalog records pipeline quality tiers corresponding to the directory names `strong_replay`, `acceptable_replay`, and `weak_replay`:

- **Publicly released (5 lineages, 495 records):** **456 Strong**, **30 Acceptable**, **9 Weak**; **393** independent near-duplicate split groups; **1** record carrying a `prior_audit_flag` (`MURE/c_417426fcc0ce`).
- **Full benchmark (8 lineages, 994 records):** **907 Strong**, **60 Acceptable**, **27 Weak**; **689** independent near-duplicate split groups; **2** records carrying a `prior_audit_flag`.

[catalog.json](catalog.json) (`schema_version = incident_inspired_archive_catalog_v2`, `dataset_content_policy = unified_clean_v1`) indexes each record's lineage, `case_id`, relative `path`, package SHA-256 digests, quality label, target licence declarations, `license_category`, `edit_symmetry_class`, `abs_token_delta`, and near-duplicate grouping metadata (`split_group_id` and `near_duplicate_cluster_size`, computed via 8-token shingle Jaccard >= 0.70) for leakage-safe train/validation/test splitting.

## File metadata and licensing

**S0** denotes the original source contract used for construction. Each record includes:

- `components.json`: rewritten component spans and original S0 component snapshots alongside `s1/` and `s2/`.
- `manifest.json`: file inventory with SHA-256 digests, test paths, and Foundry replay recipes.
- `cleaning_report.json`: per-file preprocessing digests and comment statistics.

Existing copyright and licence notices are retained in the distributed source files. Licence declarations for target source files are indexed in [catalog.json](catalog.json) (within the 5 publicly released lineages: **36** records have target files without an explicit SPDX licence identifier, and **51** records declare `UNLICENSED`).

## Citation

If you use this dataset, please cite our arXiv preprint ([arXiv:2611.37105](https://arxiv.org/abs/2611.37105)):

```bibtex
@misc{huang2026lineageforge,
  title         = {LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale},
  author        = {Yucheng Huang and Jinbo Wen and Jiawen Kang and Tenghui Huang and Ming Li and Chengjun Cai and Hongfa Ding and Shuyuan Lin},
  year          = {2026},
  eprint        = {2611.37105},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CR},
  url           = {https://arxiv.org/abs/2611.37105}
}
```
