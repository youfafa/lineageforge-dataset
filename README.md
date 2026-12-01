# LineageForge Dataset

[![arXiv](https://img.shields.io/badge/arXiv-2611.37105-b31b1b.svg)](https://arxiv.org/abs/2611.37105)
[![Hugging Face Dataset](https://img.shields.io/badge/Hugging%20Face-Yuceee%2FLineageForge-ffd21e.svg)](https://huggingface.co/datasets/Yuceee/LineageForge)
[![Public Pairs](https://img.shields.io/badge/Public%20Pairs-495%20%2F%20994-blue.svg)](#downloads)
[![Foundry PoCs](https://img.shields.io/badge/Foundry%20PoCs-100%25%20Passing-brightgreen.svg)](#getting-started)
[![Language](https://img.shields.io/badge/Contracts-Solidity%20%28EVM%29-363636.svg)](#archive-layout)

> **Verifiable Solidity smart contract vulnerability dataset and benchmark** derived from real-world DeFi attacks, with paired protected (`S1`) and vulnerable (`S2`) multi-file contracts, executable Foundry PoCs, and self-contained execution environments for vulnerability detection, auditing, and LLM training/evaluation.

[Overview](#overview) · [Key features](#key-features--use-cases) · [Downloads](#downloads) · [Archive layout](#archive-layout) · [Getting started](#getting-started) · [Incident references](#incident-references) · [Citation](#citation) · [Paper (arXiv:2611.37105)](https://arxiv.org/abs/2611.37105) · [Dataset card](DATASET_CARD.md) · [Catalog](catalog.json)

| Scope | Dataset records | Quality breakdown (Strong / Acceptable / Weak) | Independent split groups | Lineages | Passing PoC executions |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Publicly released now** | **495** | **456 / 30 / 9** | **393** | **5** | **990** |
| **Full constructed dataset** | **994** | **907 / 60 / 27** | **689** | **8** | **1,988** |

**Release policy:** Our full LineageForge dataset currently comprises **994 verified records** across **8** real-world incident-derived lineages (3 Strong-50 lineages and 5 Strong-150 lineages). At this stage, we publicly release **5 lineages**—all three Strong-50 lineages (**GPU**, **MURE**, and **SorStaking**) together with two Strong-150 lineages (**Legendary** and **ODOS**), totaling **495 verified records** (**456 Strong**, **30 Acceptable**, **9 Weak**). The remaining three Strong-150 lineages (**BCBC**, **ByToken**, and **Carol**, totaling **499 records**) will be released in full upon paper acceptance.

## Overview

LineageForge is a framework for constructing verifiable smart contract vulnerability datasets at scale from vulnerabilities observed in real-world attacks, introduced in our preprint [*LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale*](https://arxiv.org/abs/2611.37105) (arXiv:2611.37105). Every released record provides a single unified representation that can be used directly for both **model training/evaluation** and **Foundry PoC execution**.

Each dataset record contains a **protected contract S1**, its corresponding **vulnerable contract S2**, executable **proof-of-concept (PoC) attacks**, and the execution environment. S2 is derived from S1 through targeted code changes, and the target contract sources in `s1/` and `s2/` are byte-identical to those executed in `poc/s1/` and `poc/s2/`. The corresponding PoCs execute equivalent attacker actions under relevant preconditions to verify that the intended exploit succeeds in S2 and is blocked in S1.

| Contract | Role | Intended attack outcome |
| :--- | :--- | :--- |
| **S1 — Protected contract** | Provides protection against the selected vulnerability | The intended exploit is blocked |
| **S2 — Vulnerable contract** | Derived from S1 through targeted code changes | The intended exploit succeeds |

### Key features & use cases

- **Real-world DeFi incident lineages:** Derived from 8 verified on-chain exploits across Ethereum, BSC, and Base (`GPU`, `Legendary`, `MURE`, `ODOS`, `SorStaking`, `BCBC`, `ByToken`, and `Carol`), transplanted onto real Sourcify-verified multi-file Solidity projects.
- **Paired protected (`S1`) vs. vulnerable (`S2`) contracts:** Targeted minimal diffs isolate the underlying vulnerability mechanism while keeping surrounding contract structure intact, enabling controlled evaluation and contrastive learning.
- **100% execution-verified with Foundry PoCs:** Every pair ships with self-contained `poc/s1/` and `poc/s2/` Foundry projects backed by freshly executed passing `forge test` runs (`990` passing runs across the `495` public pairs; `1,988` across the full `994`-pair benchmark).
- **Single directly trainable & executable format:** `s1/` and `s2/` are canonically formatted Solidity sources byte-identical to `poc/s1/` and `poc/s2/`, paired with `split_group_id` near-duplicate cluster labels in [catalog.json](catalog.json) for leakage-safe train/validation/test splitting.
- **Supported research tasks:** Smart contract vulnerability detection, LLM security auditing and agent evaluation, automated exploit/PoC generation, vulnerability localization, and supervised or contrastive model fine-tuning.

### How the records are constructed

1. **Prepare the lineage specification.** Incident evidence, local reference contracts, and their PoCs specify the discovery requirements, permitted code changes, and expected attack outcomes.
2. **Discover compatible contracts.** Incident-Guided Discovery identifies source-verified contracts with the required business logic and collects compiler-backed source evidence to guide construction.
3. **Construct and validate the contracts.** Evidence-Grounded Contract Construction constructs S1 and S2, adapts their PoCs, and validates both sides through compilation, paired Foundry execution, and independent source and PoC review.

## Downloads

Each ZIP archive contains one complete lineage with its directly usable `s1/` and `s2/` contract sources, executable `poc/s1/` and `poc/s2/` Foundry projects, and record metadata. Download the public archives you need together with [catalog.json](catalog.json), then extract them beside the catalog while retaining the directory structure.

| Lineage | Tier | Selected vulnerability | Strong | Acceptable | Weak | Records | Split groups | Release status | Size | Archive |
| :--- | :---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- | ---: | :--- |
| **GPU** | Strong-50 | Balance inflation through self-transfer | 50 | 0 | 0 | **50** | 35 | Public | 0.68 MiB | [GPU.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/GPU.zip) |
| **Legendary** | Strong-150 | Signature bypass through zero-address recovery | 154 | 10 | 0 | **164** | 128 | Public | 6.46 MiB | [Legendary.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/Legendary.zip) |
| **MURE** | Strong-50 | Signature validation with an attacker-selected signer | 50 | 1 | 2 | **53** | 45 | Public | 4.68 MiB | [MURE.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/MURE.zip) |
| **ODOS** | Strong-150 | Side-effecting calls during signature validation | 151 | 10 | 0 | **161** | 133 | Public | 9.94 MiB | [ODOS.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/ODOS.zip) |
| **SorStaking** | Strong-50 | Repeated withdrawal of rewards that remain claimable | 51 | 9 | 7 | **67** | 52 | Public | 4.00 MiB | [SorStaking.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/SorStaking.zip) |
| *Public subtotal* | *5 lineages* | *3 Strong-50 + 2 Strong-150* | **456** | **30** | **9** | **495** | **393** | *Available now* | **25.76 MiB** | |
| **BCBC** | Strong-150 | Missing authorization for token minting or reward operations | 150 | 23 | 8 | **181** | 57 | Upon acceptance | — | *Pending paper acceptance* |
| **ByToken** | Strong-150 | Unauthorized token burning or reserve maintenance | 151 | 4 | 10 | **165** | 107 | Upon acceptance | — | *Pending paper acceptance* |
| **Carol** | Strong-150 | Reserve read after external callback during settlement | 150 | 3 | 0 | **153** | 132 | Upon acceptance | — | *Pending paper acceptance* |
| **Full dataset total** | **8 lineages** | **3 Strong-50 + 5 Strong-150** | **907** | **60** | **27** | **994** | **689** | *5 public / 3 held* | | |

## Archive layout

The `path` field in [catalog.json](catalog.json) locates each record after extraction. Archive directories use the full lineage identifiers rather than the short names in the table above:

- `GPU` → `gpu_self_transfer_balance_inflation` *(public)*
- `Legendary` → `legendarymoneymonnft_ecrecover_zero_signature_bypass` *(public)*
- `MURE` → `muredistribution_erc1271_arbitrary_signer_bypass` *(public)*
- `ODOS` → `odos_isvalidsigimpl_erc6492_side_effect_call` *(public)*
- `SorStaking` → `sorstaking_withdraw_reward_not_consumed` *(public)*
- `BCBC` → `bsc_bcbc_setreward_reward_authority` *(upon paper acceptance)*
- `ByToken` → `bytoken_public_triggerautoburn_pool_reserve_shift` *(upon paper acceptance)*
- `Carol` → `carolprotocol_sell_accounting_lag` *(upon paper acceptance)*

```text
<lineage_identifier>/
└── <historical_quality>/<case_id>/
    ├── s1/                    Protected contract source files (ready for training and evaluation)
    ├── s2/                    Vulnerable contract source files (ready for training and evaluation)
    ├── poc/
    │   ├── s1/                Protected-side Foundry PoC project and execution records
    │   └── s2/                Vulnerable-side Foundry PoC project and execution records
    ├── components.json        Rewritten component spans and original S0 snapshots
    ├── manifest.json          File SHA-256 digests, test paths, and execution configuration
    └── cleaning_report.json   Source preprocessing metadata
```

**S0** denotes the original source contract used for construction. The `components.json` file stores original source component snapshots alongside the corresponding code in `s1/` and `s2/`. The [dataset card](DATASET_CARD.md) documents source formatting, archive checksums, execution records, and splitting metadata.

## Getting started

1. **Select a record.** Use `lineage`, `case_id`, and `path` in [catalog.json](catalog.json) to locate a case in an extracted archive. For model training and evaluation, split train/validation/test sets by `split_group_id` to prevent near-duplicate contract leakage across splits, and feed `s1/` (label `0`, protected) and `s2/` (label `1`, vulnerable) directly.
2. **Inspect the contracts.** Compare `s1/` and `s2/`, using `components.json` to inspect the rewritten components and their original S0 snapshots.
3. **Prepare the execution environment.** Install Foundry with the Forge version recorded in the case's `manifest.json` (`forge 1.5.1-stable`). Retain the PoC project's configuration and dependencies.
4. **Run both PoCs.** Enter `poc/s1/` and run the command stored in its `result.json` or on the first line of `forge.log`. Repeat with the command recorded in `poc/s2/`.

For example, run the following command from `poc/s1/` and `poc/s2/` of the Legendary record `c_010e469512a8`:

```sh
forge test --root . --match-path __lfa_test/MigrationHarness.t.sol -vvvv
```

**Both test runs are expected to pass.** The S2 test checks that the exploit succeeds, and the S1 test checks that it is blocked. The assertions and traces in `forge.log` show the behavior checked by each PoC.

### Execution records and quality labels

The **5 publicly released lineages** include **990 freshly executed passing Foundry PoC runs** (`1,787` passed test assertions, zero skipped or failed tests) across all **495** public records (**1,988** passing PoC runs and `3,565` passed assertions across the full 8-lineage dataset of **994** records).

The catalog records pipeline quality tiers corresponding to the directory names `strong_replay`, `acceptable_replay`, and `weak_replay` (**456 Strong**, **30 Acceptable**, and **9 Weak** in the 5 public lineages; **907 Strong**, **60 Acceptable**, and **27 Weak** across all 8 lineages). Any prior audit annotation is stored separately in `prior_audit_flag` (`1` record in the 5 public lineages).

## Incident references

The following real-world incidents provide the vulnerability sources for all eight lineages. Each row links to the verified incident contract and the attack transaction.

| Lineage | Release status | Chain | Incident entry | Incident contract | Attack evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GPU** | Public | BSC | `transfer` | [Contract source](https://bscscan.com/address/0xf51CBf9F8E089Ca48e454EB79731037a405972ce#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/bsc/0x2c0ada695a507d7a03f4f308f545c7db4847b2b2c82de79e702d655d8c95dadb) |
| **Legendary** | Public | BSC | `cliamRewred` | [Contract source](https://bscscan.com/address/0x92D60629FF5d53a0098B51E9b1D59546D1D8e5B6#code) | [Attack transaction](https://bscscan.com/tx/0x15c835c070672948b3487d35254bce96831bec9f5212f78b04e683fed74bf4a2) |
| **MURE** | Public | Ethereum | `distribute` | [Contract source](https://etherscan.io/address/0x365083717eFB17F3895290BA38f20F568C7A4D8a#code) | [Attack transaction](https://etherscan.io/tx/0xb83040361a0ec72fa2d06ad69493226518a5f8b5d96c19b400626248f9c5b798) |
| **ODOS** | Public | Base | `isValidSigImpl` | [Contract source](https://basescan.org/address/0xB6333E994Fd02a9255E794C177EfBDEB1FE779C7#code) | [Attack transaction](https://basescan.org/tx/0xd10faa5b33ddb501b1dc6430896c966048271f2510ff9ed681dd6d510c5df9f6) |
| **SorStaking** | Public | Ethereum | `withdraw` | [Contract source](https://etherscan.io/address/0x5d16b8Ba2a9a4ECA6126635a6FFbF05b52727d50#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/eth/0x6439d63cc57fb68a32ea8ffd8f02496e8abad67292be94904c0b47a4d14ce90d) |
| **BCBC** | Upon acceptance | BSC | `setReward` | [Contract source](https://bscscan.com/address/0xbCbCb0e7E28414e084c4a40C1cCC30B75629a7DE#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/bsc/0xe15d6f7fa891c2626819209edf2d5ded6948310eaada067b400062aa022ce718) |
| **ByToken** | Upon acceptance | BSC | `triggerAutoBurn` | [Contract source](https://bscscan.com/address/0x6f50cffEcd4e00EcF7E442774C08c089450B62Ca#code) | [Attack transaction](https://bscscan.com/tx/0xe31c681eee764fb94b1b6bda3bbb0e4f25acb129c19040b9f58ad30541980979) |
| **Carol** | Upon acceptance | Base | `sell` | [Contract source](https://basescan.org/address/0x26fe408bbd7a490feb056da8e2d1e007938e5685#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/base/0xd962d397a7f8b3aadce1622e705b9e33b430e86e0d306d6fb8ccbc5957b4185c) |

## Source and attribution

The source contract corpus comes from [Sourcify](https://docs.sourcify.dev/docs/repository/download-dataset/). LineageForge provides the constructed S1/S2 contracts, their corresponding executable Foundry PoCs, and dataset organization. Existing copyright and licence notices are retained in the source files. Licence declarations for the target source files are indexed in [catalog.json](catalog.json).

## Citation

If you use the LineageForge dataset in your research, please cite our arXiv preprint:

> Yucheng Huang, Jinbo Wen, Jiawen Kang, Tenghui Huang, Ming Li, Chengjun Cai, Hongfa Ding, and Shuyuan Lin. **LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale**. arXiv preprint [arXiv:2611.37105](https://arxiv.org/abs/2611.37105), 2026.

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
