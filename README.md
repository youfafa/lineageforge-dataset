# LineageForge Dataset

[![arXiv](https://img.shields.io/badge/arXiv-2611.37105-b31b1b.svg)](https://arxiv.org/abs/2611.37105)
[![Release](https://img.shields.io/badge/Release-v2.0%20Strong--200-0969da.svg)](https://github.com/youfafa/lineageforge-dataset/releases/latest)
[![Public Pairs](https://img.shields.io/badge/Public%20Pairs-617%20%28100%25%20Strong%29-1f883d.svg)](#downloads)
[![Foundry PoCs](https://img.shields.io/badge/Foundry%20PoCs-100%25%20Passing-brightgreen.svg)](#getting-started)
[![Audit Gates](https://img.shields.io/badge/Release%20Audit-6%2F6%20PASS-2da44e.svg)](#why-lineageforge)
[![Language](https://img.shields.io/badge/Contracts-Solidity%20%28EVM%29-363636.svg)](#archive-layout)

> **Execution-verified, counterfactual Solidity smart contract vulnerability benchmark (v2.0 Strong-200)** derived from real-world DeFi exploits. Every record pairs a **protected production contract (`S1`)** with its **minimally edited vulnerable counterpart (`S2`)**, backed by **self-contained passing Foundry PoCs**, enforced **near-duplicate cluster caps**, and **zero cross-lineage or cross-benchmark leakage**.

[Why LineageForge?](#why-lineageforge) · [What's new in v2.0](#whats-new-in-v20-strong-200) · [Real S1/S2 examples](#real-s1-vs-s2-counterfactual-examples) · [Downloads](#downloads) · [Archive layout](#archive-layout) · [Getting started](#getting-started) · [Incident references](#incident-references) · [Citation](#citation) · [Paper](https://arxiv.org/abs/2611.37105) · [Dataset card](DATASET_CARD.md) · [Catalog](catalog.json)

| Scope | Verified pairs | Quality tier (Strong / Acceptable / Weak) | Independent split groups | Max cluster | Passing PoC executions | Passed test assertions | Background negatives |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Publicly released now (v2.0)** | **617** | **617 / 0 / 0** (`100%` Strong) | **470** | **8** | **1,234** | **2,510** | — |
| **Full constructed benchmark (v2.0)** | **1,638** | **1,638 / 0 / 0** (`100%` Strong) | **1,310** | **8** | **3,276** | **7,054** | **1,700** (`maxC = 1`) |

**Release & continuous update policy:** LineageForge is an actively maintained, continuously expanding benchmark covering real-world EVM vulnerability classes—**not limited to the 8 lineages listed below**. In **v2.0 (Strong-200)**, we publicly release **3 orthogonal Strong-200 lineages**—**GPU** (`205` pairs, state-cache balance inflation), **Legendary** (`202` pairs, `ecrecover` zero-address signature bypass), and **BCBC** (`210` pairs, missing privileged authorization guard)—totaling **617 strictly verified `Strong` pairs** (**470** independent source families, **1,234** passing Foundry PoC executions, **0** Acceptable/Weak records). Upon paper acceptance, we will publicly release the remaining **5 Strong-200 lineages** (**BitBay**, **Carol**, **MURE**, **Odos**, and **SorStaking**, totaling **1,021** additional `Strong` pairs), the **1,700-contract zero-overlap compiled background negative pool**, and newly constructed incident lineages. **For early access to the full dataset prior to paper acceptance, please contact [seasonqiu.nn@gmail.com](mailto:seasonqiu.nn@gmail.com).**

---

## Why LineageForge?

Most smart contract vulnerability benchmarks suffer from heuristic/static-analyzer label noise, toy single-file snippets, uncontrolled ERC-20 clone leakage across splits, or formatting/comment shortcuts that let models score high without understanding contract semantics. **LineageForge v2.0** eliminates these failure modes by construction and passes **6/6 automated release audit gates**:

| Benchmark guarantee | Failure mode prevented | Verified v2.0 evidence |
| :--- | :--- | :--- |
| **100% Dual-Sided Foundry PoCs** | Heuristic labels & uncompilable snippets | **1,234** passing Forge runs (`2,510` assertions) in Public-3; **3,276** runs (`7,054` assertions) in Full-8. **0** skipped/failed tests; **100% strict `Strong`** (`0` Acceptable/Weak, `0` `prior_audit_flag`). |
| **Minimal Counterfactual Diffs (`S1` vs `S2`)** | Length, syntax, or boilerplate shortcuts | Median **`7` tokens** changed out of **`1,683`** tokens (**`0.42%`**) in Public-3; median **`11` / `1,939`** (**`0.57%`**) in Full-8, including **`180` zero-token-delta (`exact_token_symmetric`)** statement-reordering pairs. |
| **Real Production Multi-File Projects** | Toy-contract generalization gap | Transplanted onto Sourcify-verified production projects up to **`104` Solidity files/project** (`198` multi-file pairs / `13,748` `.sol` file instances in Public-3; `701` multi-file pairs / `46,010` `.sol` instances in Full-8). |
| **Enforced Source-Family Diversity & Split Cap** | ERC-20/DeFi clone leakage across splits | Incremental 8-token shingle clustering (`Jaccard >= 0.70`) caps every cluster at **`<= 8`** pairs (`470` independent groups in Public-3; `1,310` in Full-8). Every lineage supports group-disjoint `val40 / test40` splits with **`34–40` independent groups/split** and **`<= 15%`** max cluster share. |
| **Cross-Lineage & Cross-Benchmark Zero Overlap** | Multi-class head confusion & corpus leakage | **`0`** cross-lineage shingle-cluster collisions and **`0`** `sha256` collisions across all 8 lineages; **`0`** `sha256` overlap with external `DIVE` benchmarks. Full release adds **`1,700` `solc`-compiled, 100%-independent (`maxC = 1`), zero-overlap background negatives** for non-degenerate `FPR@1%` calibration. |
| **Unified Clean Format (`unified_clean_v1`)** | Comment/naming leakage & train–PoC drift | Deterministic zero-LLM cleaning (`model_calls = 0`): **`231,528`** ordinary comments removed (`952,614` in Full-8), **`1,056`** `@solidity` compiler directives preserved verbatim (`8,952` in Full-8), identical `forge fmt` across `S1`/`S2`, and `s1/` & `s2/` verified **byte-identical** to `poc/s1/` & `poc/s2/`. |

### Construction & verification pipeline

```mermaid
flowchart LR
    A["Real-World DeFi Exploit (Contract + Attack Tx)"] --> B["Incident-Guided Discovery (Sourcify + AST/IR Screen)"]
    B --> C["Counterfactual Construction (Minimal S1/S2 + Cluster Cap <= 8)"]
    C --> D["Dual-Sided Foundry PoCs (Benign Pass + S2 Exploit / S1 Blocked)"]
    D --> E["unified_clean_v1 + 6-Gate Audit (Byte-Identical + 0 Collisions)"]
```

### What's new in v2.0 (Strong-200)

- **100% strict `Strong` quality across every lineage:** Upgraded from the v1 snapshot (`495` mixed public / `994` mixed total) to **`617` strictly `Strong` public pairs** (`3` Strong-200 lineages) and **`1,638` strictly `Strong` total pairs** (`8` Strong-200 lineages)—eliminating all `Acceptable` and `Weak` tiers and all `prior_audit_flag` entries.
- **3.1×–4.1× scale and diversity leap on public lineages:** `GPU` scaled **4.1×** from `50` pairs (`35` groups) to **`205` Strong pairs (`144` groups)**; `BCBC` moved to public release and jumped **3.1×** in source-family diversity from `57` groups to **`179` independent groups (`210` Strong pairs)**; `Legendary` upgraded to **`202` 100%-Strong pairs (`147` groups)**.
- **Full cross-lineage orthogonality (`0` collisions):** Replaced `ByToken` (which overlapped with access-control clones under large-scale expansion) with **`BitBay`** (`UsdcDaiV4Vault` on Polygon, `206` Strong pairs, `187` independent groups), achieving **`0` cross-lineage collisions** across all 8 lineages.
- **Calibrated negative pool (`1,700` contracts):** Added a freshly `solc`-compiled, `100%` singleton (`maxC = 1`), zero-overlap background negative pool for realistic low-FPR evaluation in the full benchmark.

---

## Real S1 vs S2 counterfactual examples

Each pair isolates the exact root-cause mechanism inside a real multi-file production codebase—forcing detectors, static analyzers, and LLMs to reason about **control flow, data flow, and state invariants** rather than surface tokens.

<details open>
<summary><strong>1. GPU — Stale-cache balance inflation on self-transfer</strong> (<code>c_53412d9106a7</code> · <code>BlocksRewardsPool.sol</code> · 6-file project · 790 tokens · <code>abs_token_delta = 8</code>)</summary>

Caching `user0.amount` and `user.amount` into local variables before updating turns a self-transfer (`user0 == user`) into an arbitrary balance inflation bug:

```diff
--- s1/contracts/BlocksRewardsPool.sol
+++ s2/contracts/BlocksRewardsPool.sol
@@ -93,7 +93,9 @@
         UserInfo storage user0 = userInfo[_spaceId][msg.sender];
-        require(user0.amount >= _numberOfBlocksBought);
-        user0.amount = user0.amount - _numberOfBlocksBought;
-        user.amount = user.amount + _numberOfBlocksBought;
+        uint256 bal0 = user0.amount;
+        uint256 bal1 = user.amount;
+        require(bal0 >= _numberOfBlocksBought);
+        user0.amount = bal0 - _numberOfBlocksBought;
+        user.amount = bal1 + _numberOfBlocksBought;
         user0.lastRewardCalculatedBlock = block.number;
         user.lastRewardCalculatedBlock = block.number;
```

</details>

<details open>
<summary><strong>2. Legendary — Missing zero-address check on <code>ecrecover</code></strong> (<code>c_79219a2aa57e</code> · <code>contracts/SPCDust.sol</code> · 7-file project · 232 tokens · <code>abs_token_delta = 7</code>)</summary>

Removing the `!= address(0)` guard allows a malformed signature (for which `ecrecover` returns `address(0)`) to bypass verification whenever `signer` is unset or zero:

```diff
--- s1/contracts/SPCDust.sol
+++ s2/contracts/SPCDust.sol
@@ -22,5 +22,5 @@
         address recoveredSigner =
             recoverSigner(getEthSignedMessageHash(getMessageHash(tokensAmount, _nonce)), _signature);
-        require(recoveredSigner != address(0) && recoveredSigner == signer, "You are not verified.");
+        require(recoveredSigner == signer, "You are not verified.");
 
         _mint(msg.sender, tokensAmount);
```

</details>

<details open>
<summary><strong>3. BCBC — Missing privileged caller authorization guard</strong> (<code>c_2b07a9c490bf</code> · <code>contracts/SimpleStaking.sol</code> · 7-file project · 896 tokens · <code>abs_token_delta = 1</code>)</summary>

A **single-token** (`onlyOwner`) removal inside an 896-token multi-file staking contract exposes reward-rate configuration to any unprivileged caller:

```diff
--- s1/contracts/SimpleStaking.sol
+++ s2/contracts/SimpleStaking.sol
@@ -94,5 +94,5 @@
-    function notifyRewardAmount(uint256 reward) external onlyOwner updateReward(address(0)) {
+    function notifyRewardAmount(uint256 reward) external updateReward(address(0)) {
         if (block.timestamp >= periodFinish) {
             rewardRate = reward.div(rewardsDuration);
```

</details>

---

## Downloads

Each ZIP archive contains one complete **Strong-200** lineage with its directly trainable `s1/` and `s2/` Solidity sources, self-contained `poc/s1/` and `poc/s2/` Foundry projects, and cryptographic manifests. Download the public archives together with [catalog.json](catalog.json) and extract them alongside the catalog while preserving the directory structure.

### Publicly released now (3 Strong-200 lineages · 617 strict Strong pairs)

| Lineage | Vulnerability class | Strong pairs | Split groups | Max cluster | `val40` / `test40` groups (max share) | Size | Archive |
| :--- | :--- | ---: | ---: | ---: | :---: | ---: | :--- |
| **GPU** | State-cache balance inflation on self-transfer | **205** | 144 | 8 | 34 (`15%`) / 35 (`12%`) | 8.36 MiB | [GPU.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/GPU.zip) |
| **Legendary** | `ecrecover` zero-address signature bypass | **202** | 147 | 8 | 35 (`8%`) / 36 (`5%`) | 7.69 MiB | [Legendary.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/Legendary.zip) |
| **BCBC** | Missing privileged caller authorization guard | **210** | 179 | 8 | 40 (`2%`) / 40 (`2%`) | 6.60 MiB | [BCBC.zip](https://github.com/youfafa/lineageforge-dataset/releases/latest/download/BCBC.zip) |
| **Public subtotal** | **3 orthogonal Strong-200 lineages** | **617** | **470** | **8** | **34–40 groups (`<=15%`)** | **22.65 MiB** | [catalog.json](catalog.json) |

### Full constructed benchmark (released upon paper acceptance)

| Lineage / Pool | Vulnerability class / Role | Strong pairs | Split groups | Max cluster | `val40` / `test40` groups (max share) | Release status |
| :--- | :--- | ---: | ---: | ---: | :---: | :--- |
| **BitBay** | Full-vault withdrawal missing pro-rata share scaling | 206 | 187 | 6 | 40 (`2%`) / 40 (`2%`) | Upon acceptance |
| **Carol** | Settlement accounting lag across external callback | 203 | 167 | 8 | 38 (`5%`) / 38 (`5%`) | Upon acceptance |
| **MURE** | ERC-1271 / signature validation with arbitrary signer | 206 | 148 | 8 | 35 (`5%`) / 35 (`8%`) | Upon acceptance |
| **Odos** | Untrusted external side-effect call during signature check | 203 | 157 | 6 | 37 (`5%`) / 37 (`5%`) | Upon acceptance |
| **SorStaking** | Unconsumed reward entitlement allowing repeated draining | 203 | 181 | 7 | 40 (`2%`) / 40 (`2%`) | Upon acceptance |
| **Background negatives** | Clean `solc`-compiled, zero-overlap benign Solidity pool | *1,700 contracts* | *1,700* | *1* | *~106 / split / lineage* | Upon acceptance |
| **Additional lineages** | *New real-world EVM exploits under active construction* | — | — | — | — | Continuous updates |
| **Full v2.0 total** | **8 orthogonal Strong-200 lineages + 1,700 negatives** | **1,638** | **1,310** | **8** | **34–40 groups (`<=15%`)** | *All public upon acceptance* |

> **Early access to the full benchmark:** If you would like to use the complete 8-lineage dataset (`1,638` Strong pairs + `1,700` clean background negatives) before paper acceptance, please email **[seasonqiu.nn@gmail.com](mailto:seasonqiu.nn@gmail.com)**.
>
> **Supported research tasks:** Smart contract vulnerability detection, continual / zero-shot vulnerability learning, LLM security auditing and agent evaluation, automated Foundry exploit/PoC generation, vulnerability localization, and counterfactual / contrastive fine-tuning.

---

## Archive layout

The `path` field in [catalog.json](catalog.json) locates each record after extraction. Archive directories use full lineage identifiers:

- `GPU` → `gpu_self_transfer_balance_inflation` *(public)*
- `Legendary` → `legendarymoneymonnft_ecrecover_zero_signature_bypass` *(public)*
- `BCBC` → `bsc_bcbc_setreward_reward_authority` *(public)*
- `BitBay` → `bitbay_v4_vault_withdraw` *(upon paper acceptance)*
- `Carol` → `carolprotocol_sell_accounting_lag` *(upon paper acceptance)*
- `MURE` → `muredistribution_erc1271_arbitrary_signer_bypass` *(upon paper acceptance)*
- `Odos` → `odos_isvalidsigimpl_erc6492_side_effect_call` *(upon paper acceptance)*
- `SorStaking` → `sorstaking_withdraw_reward_not_consumed` *(upon paper acceptance)*

```text
<lineage_identifier>/
└── strong_replay/<case_id>/
    ├── s1/                    Protected contract sources (label 0, ready for training/evaluation)
    ├── s2/                    Vulnerable contract sources (label 1, byte-identical to poc/s2/)
    ├── poc/
    │   ├── s1/                Protected-side Foundry PoC project, result.json, and forge.log
    │   └── s2/                Vulnerable-side Foundry PoC project, result.json, and forge.log
    ├── components.json        Rewritten component spans and cleaned original S0 snapshots
    ├── manifest.json          File SHA-256 digests, Forge version, test paths, and replay recipes
    └── cleaning_report.json   Deterministic unified_clean_v1 preprocessing metadata
```

**S0** denotes the original Sourcify contract used as the host. Every target file in `s1/` and `s2/` is verified byte-identical to its counterpart in `poc/s1/` and `poc/s2/`. See [DATASET_CARD.md](DATASET_CARD.md) for archive SHA-256 checksums, audit report details, and SPDX licence summaries.

---

## Getting started

### 1. Download and extract public archives

```sh
curl -LO https://github.com/youfafa/lineageforge-dataset/releases/latest/download/GPU.zip
curl -LO https://github.com/youfafa/lineageforge-dataset/releases/latest/download/Legendary.zip
curl -LO https://github.com/youfafa/lineageforge-dataset/releases/latest/download/BCBC.zip
unzip -q GPU.zip && unzip -q Legendary.zip && unzip -q BCBC.zip
```

### 2. Leakage-safe train / validation / test splitting in Python

Always group records by `(lineage, split_group_id)` from [catalog.json](catalog.json) so near-duplicate contract families never cross split boundaries:

```python
import json
from collections import defaultdict

catalog = json.load(open("catalog.json", encoding="utf-8"))
groups = defaultdict(list)
for rec in catalog["records"]:
    groups[(rec["lineage"], rec["split_group_id"])].append(rec)

print(f"Loaded {len(catalog['records'])} strict-Strong pairs across {len(groups)} independent groups")
# Feed <path>/s1/ (label 0, protected) and <path>/s2/ (label 1, vulnerable) directly to your model/analyzer
```

### 3. Reproduce dual-sided Foundry PoCs offline

Install Foundry with the Forge version recorded in `manifest.json` (`forge 1.5.1-stable`), retain the PoC project's configuration and bundled dependencies, and run the recorded command from both `poc/s1/` and `poc/s2/`. For example, on Legendary record `c_010e469512a8`:

```sh
cd legendarymoneymonnft_ecrecover_zero_signature_bypass/strong_replay/c_010e469512a8/poc/s1
forge test --root . --match-path __lfa_test/MigrationHarness.t.sol -vvvv

cd ../s2
forge test --root . --match-path __lfa_test/MigrationHarness.t.sol -vvvv
```

**Both runs are expected to pass** (`test_ver_benign()` and `test_ver_differential()`): the `S2` test confirms the exploit succeeds while benign functionality works, and the `S1` test confirms benign functionality works while the exploit is blocked.

---

## Incident references

All eight lineages are derived from real-world on-chain DeFi exploits across **BSC**, **Ethereum**, **Base**, and **Polygon**:

| Lineage | Release status | Chain | Incident entry | Incident contract | Attack evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GPU** | **Public (v2.0)** | BSC | `transfer` | [Contract source](https://bscscan.com/address/0xf51CBf9F8E089Ca48e454EB79731037a405972ce#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/bsc/0x2c0ada695a507d7a03f4f308f545c7db4847b2b2c82de79e702d655d8c95dadb) |
| **Legendary** | **Public (v2.0)** | BSC | `cliamRewred` | [Contract source](https://bscscan.com/address/0x92D60629FF5d53a0098B51E9b1D59546D1D8e5B6#code) | [Attack transaction](https://bscscan.com/tx/0x15c835c070672948b3487d35254bce96831bec9f5212f78b04e683fed74bf4a2) |
| **BCBC** | **Public (v2.0)** | BSC | `setReward` | [Contract source](https://bscscan.com/address/0xbCbCb0e7E28414e084c4a40C1cCC30B75629a7DE#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/bsc/0xe15d6f7fa891c2626819209edf2d5ded6948310eaada067b400062aa022ce718) |
| **BitBay** | Upon acceptance | Polygon | `_withdraw` | [Contract source](https://polygonscan.com/address/0x048E88311ca84876aeA086125825492e2AF2e5A0#code) | [Attack transaction](https://polygonscan.com/tx/0x5b795dc5c5e1665b712c7ccf478c1d8c59a162d698f4e0bfb40bd303e04a7ff2) |
| **Carol** | Upon acceptance | Base | `sell` | [Contract source](https://basescan.org/address/0x26fe408bbd7a490feb056da8e2d1e007938e5685#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/base/0xd962d397a7f8b3aadce1622e705b9e33b430e86e0d306d6fb8ccbc5957b4185c) |
| **MURE** | Upon acceptance | Ethereum | `distribute` | [Contract source](https://etherscan.io/address/0x365083717eFB17F3895290BA38f20F568C7A4D8a#code) | [Attack transaction](https://etherscan.io/tx/0xb83040361a0ec72fa2d06ad69493226518a5f8b5d96c19b400626248f9c5b798) |
| **Odos** | Upon acceptance | Base | `isValidSigImpl` | [Contract source](https://basescan.org/address/0xB6333E994Fd02a9255E794C177EfBDEB1FE779C7#code) | [Attack transaction](https://basescan.org/tx/0xd10faa5b33ddb501b1dc6430896c966048271f2510ff9ed681dd6d510c5df9f6) |
| **SorStaking** | Upon acceptance | Ethereum | `withdraw` | [Contract source](https://etherscan.io/address/0x5d16b8Ba2a9a4ECA6126635a6FFbF05b52727d50#code) | [Attack transaction](https://app.blocksec.com/explorer/tx/eth/0x6439d63cc57fb68a32ea8ffd8f02496e8abad67292be94904c0b47a4d14ce90d) |

---

## Source and attribution

Host contract sources originate from the [Sourcify verified contract repository](https://docs.sourcify.dev/docs/repository/download-dataset/). LineageForge provides the counterfactual `S1`/`S2` pairs, self-contained executable Foundry PoCs, near-duplicate split clusters, and release audit verification. Original copyright and SPDX licence notices are preserved verbatim in the distributed Solidity files and indexed in [catalog.json](catalog.json).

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
