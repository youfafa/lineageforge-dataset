# LineageForge Dataset Card (v2.0 Strong-200)

## Dataset summary

**LineageForge** is a **continuously updated**, execution-verified counterfactual Solidity smart contract vulnerability benchmark accompanying our arXiv preprint [*LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale*](https://arxiv.org/abs/2611.37105) (`arXiv:2611.37105`).

In **v2.0 (Strong-200, released 2026-12-15)**, every lineage in the benchmark is scaled to **`>= 200` strictly verified `Strong` pairs** with **zero `Acceptable` or `Weak` records**, **zero `prior_audit_flag` entries**, enforced **near-duplicate cluster caps (`max_cluster <= 8`)**, and **zero cross-lineage or cross-benchmark collisions** across all **6 automated release audit gates (`6/6 PASS`)**:

- **Publicly released now (v2.0):** **3 orthogonal Strong-200 lineages** (**GPU**, **Legendary**, **BCBC**), totaling **617 strict `Strong` pairs** (**470** independent split groups, **1,234** passing Foundry PoC executions, **2,510** passed test assertions).
- **Full constructed benchmark (v2.0):** **8 orthogonal Strong-200 lineages** (**GPU**, **Legendary**, **BCBC**, **BitBay**, **Carol**, **MURE**, **Odos**, **SorStaking**), totaling **1,638 strict `Strong` pairs** (**1,310** independent split groups, **3,276** passing Foundry PoC executions, **7,054** passed test assertions), plus a dedicated **1,700-contract clean `solc`-compiled, zero-overlap background negative pool** (`groups = 1,700`, `max_cluster = 1`). The remaining 5 Strong-200 lineages and the background negative pool will be released in full upon paper acceptance. If you need access to the full dataset prior to acceptance, please contact **[seasonqiu.nn@gmail.com](mailto:seasonqiu.nn@gmail.com)**.

Each dataset record contains a **protected contract (`S1`)**, its corresponding **vulnerable contract (`S2`)** derived through a minimal targeted diff, executable **Foundry PoCs (`poc/s1/` and `poc/s2/`)**, and a self-contained execution environment. Every target source file in `s1/` and `s2/` is verified **byte-identical** to its counterpart executed inside `poc/s1/` and `poc/s2/`.

| Lineage | Directory identifier | Tier | Strong pairs | Split groups | Max cluster | `val40` groups (max share) | `test40` groups (max share) | Median token delta | Release status |
| :--- | :--- | :---: | ---: | ---: | ---: | :---: | :---: | ---: | :--- |
| **GPU** | `gpu_self_transfer_balance_inflation` | Strong-200 | **205** | 144 | 8 | 34 (`15%`) | 35 (`12%`) | 12 | **Public (v2.0)** |
| **Legendary** | `legendarymoneymonnft_ecrecover_zero_signature_bypass` | Strong-200 | **202** | 147 | 8 | 35 (`8%`) | 36 (`5%`) | 7 | **Public (v2.0)** |
| **BCBC** | `bsc_bcbc_setreward_reward_authority` | Strong-200 | **210** | 179 | 8 | 40 (`2%`) | 40 (`2%`) | 9 | **Public (v2.0)** |
| *Public subtotal* | *3 lineages* | *Strong-200* | **617** | **470** | **8** | **34–40 (`<=15%`)** | **35–40 (`<=12%`)** | **7** | *Available now* |
| **BitBay** | `bitbay_v4_vault_withdraw` | Strong-200 | 206 | 187 | 6 | 40 (`2%`) | 40 (`2%`) | 22 | Upon acceptance |
| **Carol** | `carolprotocol_sell_accounting_lag` | Strong-200 | 203 | 167 | 8 | 38 (`5%`) | 38 (`5%`) | 0 | Upon acceptance |
| **MURE** | `muredistribution_erc1271_arbitrary_signer_bypass` | Strong-200 | 206 | 148 | 8 | 35 (`5%`) | 35 (`8%`) | 2 | Upon acceptance |
| **Odos** | `odos_isvalidsigimpl_erc6492_side_effect_call` | Strong-200 | 203 | 157 | 6 | 37 (`5%`) | 37 (`5%`) | 12 | Upon acceptance |
| **SorStaking** | `sorstaking_withdraw_reward_not_consumed` | Strong-200 | 203 | 181 | 7 | 40 (`2%`) | 40 (`2%`) | 11 | Upon acceptance |
| **Background negatives** | `background_pool` | Clean negative | *1,700 contracts* | *1,700* | *1* | — | — | — | Upon acceptance |
| **Full v2.0 total** | **8 lineages + background pool** | **Strong-200** | **1,638** | **1,310** | **8** | **34–40 (`<=15%`)** | **35–40 (`<=12%`)** | **11** | *All public upon acceptance* |

> **Changelog from v1 (`2026-11-30`) to v2.0 (`2026-12-15`):** Scaled every lineage to `>= 200` strictly `Strong` pairs (eliminating all `Acceptable` and `Weak` tiers), enforced hard per-cluster caps (`max_cluster <= 8`) and cross-lineage zero collision (`0` shared shingle groups / `0` shared `sha256`), replaced `ByToken` with `BitBay` (`UsdcDaiV4Vault`, Polygon) to guarantee full cross-lineage orthogonality, and added a `1,700`-contract zero-overlap compiled background negative pool.

The [README](README.md) provides download links, real counterfactual diff examples, the archive layout, reproduction instructions, and incident references.

---

## Public archive checksums (SHA-256)

| Archive | Directory identifier | Strong pairs | Size (bytes) | Size | SHA-256 |
| :--- | :--- | ---: | ---: | ---: | :--- |
| [`GPU.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/GPU.zip) | `gpu_self_transfer_balance_inflation` | 205 | 8,768,550 | 8.36 MiB | `41b6708d1fdebff4e1193d66671eef7fca42a205749cae8b9f2eb0066ba2ad21` |
| [`Legendary.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/Legendary.zip) | `legendarymoneymonnft_ecrecover_zero_signature_bypass` | 202 | 8,062,848 | 7.69 MiB | `8aa52bcc823ae0b0e22341961d71a90210c3ef7c656b7d09ea4ca9a60d9d7380` |
| [`BCBC.zip`](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/BCBC.zip) | `bsc_bcbc_setreward_reward_authority` | 210 | 6,918,352 | 6.60 MiB | `ccb255c8dd8e8a0014f057e1994a273e4f45f72472c0f5ebb17f0330e555581c` |

---

## Six-gate automated release audit

Before release, the complete `LF-8 Strong-200` build passed all six automated verification gates (`6/6 PASS`):

1. **`1_scale_strong200` (`PASS`):** Every lineage reaches `Strong >= 200` (`202–210` pairs/lineage; `617` Public-3 / `1,638` Full-8).
2. **`2_within_lineage_diversity` (`PASS`):** Every lineage contains `>= 100` independent 8-token shingle groups at `Jaccard >= 0.70` (`144–187` groups/lineage) with hard cap `max_cluster <= 8` (`6–8`).
3. **`3_cross_lineage_zero_collision` (`PASS`):** Zero cross-lineage 8-token shingle cluster collisions (`0`) and zero contract `sha256` collisions (`0`) across all 8 lineages.
4. **`4_stratified_split_feasibility` (`PASS`):** Every lineage supports group-disjoint `val=40` and `test=40` splits with `34–40` independent groups per split (threshold `>= 15`) and max single-cluster share `2%–15%` (threshold `<= 25%`).
5. **`5_cross_track_zero_overlap` (`PASS`):** Zero `sha256` overlap against external `DIVE-7/8` benchmarks (`LF = 0`, `BG = 0`), and zero overlap between the `1,700`-contract clean background negative pool (`groups = 1,700`, `max_cluster = 1`) and any LF lineage (`lf_overlap = 0`).
6. **`6_compilation_and_purity` (`PASS`):** 100% dual-sided Foundry compilation and test pass (`3,276 / 3,276` sides), zero empty diffs, diffs strictly confined to target contracts, and byte-identical `s1/`/`s2/` vs `poc/s1/`/`poc/s2/`.

---

## Source processing & edit characteristics

Host source contracts originate from the [Sourcify verified contract corpus](https://docs.sourcify.dev/docs/repository/download-dataset/). All released records are normalized deterministically under `unified_clean_v1` (`model_calls = 0`):

- **Comment stripping & directive preservation:** Ordinary and NatSpec comments are stripped from Solidity files while preserving existing copyright/SPDX licence notices and `@solidity` compiler directive comments (such as `memory-safe-assembly`) verbatim.
  - **Public-3 (`617` pairs, `13,748` Solidity file instances):** **`231,528`** ordinary comments removed; **`1,056`** `@solidity` compiler directives preserved verbatim.
  - **Full-8 (`1,638` pairs, `46,010` Solidity file instances):** **`952,614`** ordinary comments removed; **`8,952`** `@solidity` compiler directives preserved verbatim.
- **Canonical formatting & byte-identity:** Line endings and `forge fmt` formatting are applied identically across `s1/` and `s2/`, and every target source file in `s1/` and `s2/` is verified byte-identical to its counterpart inside `poc/s1/` and `poc/s2/`.
- **Minimal counterfactual diffs & production realism:**
  - **Public-3:** Median target size **`1,683`** code tokens; median `abs_token_delta` = **`7` tokens** (IQR `7–12`, i.e., `0.42%` of contract tokens); **`198`** multi-file projects (up to `104` Solidity files per project); `609` `compact_edit`, `7` `large_asymmetric_rewrite`, `1` `exact_token_symmetric`.
  - **Full-8:** Median target size **`1,939`** code tokens; median `abs_token_delta` = **`11` tokens** (IQR `5–17`, i.e., `0.57%` of contract tokens); **`701`** multi-file projects (up to `104` Solidity files per project); `1,419` `compact_edit`, `39` `large_asymmetric_rewrite`, and **`180` `exact_token_symmetric`** (`abs_token_delta = 0`) pairs (`124` Carol, `54` MURE, `1` GPU, `1` SorStaking).

---

## PoC execution records

Every released record is backed by freshly executed passing Foundry runs on both `S1` and `S2` using **`forge 1.5.1-stable`**:

- **Public-3 (`617` pairs):** **1,234** passing PoC executions (**`2,510`** passed test occurrences, `0` skipped, `0` failed).
- **Full-8 (`1,638` pairs):** **3,276** passing PoC executions (**`7,054`** passed test occurrences, `0` skipped, `0` failed).

Each PoC project (`poc/s1/` and `poc/s2/`) includes `result.json` and `forge.log`. Each case's `manifest.json` records the exact Forge version, test path, replay recipe, and SHA-256 digests of every file in the package. To reproduce a run offline, install `forge 1.5.1-stable`, keep the bundled dependencies and `foundry.toml`, and execute the command recorded in `result.json` or the first line of `forge.log` inside `poc/s1/` and `poc/s2/`.

---

## Catalog schema, splitting metadata, and licensing

[catalog.json](catalog.json) (`schema_version = incident_inspired_archive_catalog_v2`, `release_version = v2.0-strong200-public3`, `dataset_content_policy = unified_clean_v1`) indexes all **617** publicly released `Strong` records (`GPU`, `Legendary`, `BCBC`), providing:

- `lineage`, `case_id`, `path`, `manifest_sha256`, and `fingerprint`
- `historical_replay_quality` (`strong_replay` for 100% of records) and `prior_audit_flag` (`0` flagged records)
- `split_group_id` and `near_duplicate_cluster_size` (computed via 8-token shingle Jaccard >= 0.70) for leakage-free train/validation/test partitioning
- `token_count_s1`, `token_count_s2`, `token_delta`, `abs_token_delta`, `edit_symmetry_class`, `total_project_sol_files`, and `passed_test_occurrences`
- `target_license_declarations` and `license_category`

**Per-case metadata files:**

- `components.json`: rewritten component spans and cleaned original `S0` component snapshots alongside `s1/` and `s2/`.
- `manifest.json`: cryptographic file inventory (SHA-256), test paths, and Foundry replay recipes.
- `cleaning_report.json`: per-file SHA-256 digests and deterministic comment/formatting counts.

**Upstream SPDX licences (Public-3, `617` pairs):** Existing copyright and SPDX licence headers are preserved verbatim in distributed Solidity files. Across the 617 publicly released target contracts: **`426`** permissive, **`41`** copyleft or source-available, **`8`** other, and **`142`** missing or unlicensed (**`54`** without an explicit SPDX identifier, **`82`** declaring `UNLICENSED`, and **`6`** declaring `NONE`).

---

## Citation

If you use the LineageForge dataset in your research, please cite our arXiv preprint ([arXiv:2611.37105](https://arxiv.org/abs/2611.37105)):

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
