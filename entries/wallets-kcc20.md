# Wallets and KCC-20 (Kastle, Kaspire)

**Chip:** `catalog`. Third-party. **Not Kaspa core. Not a KIP. Not an endorsement.**
**Last checked:** 2026-10-09 (the 7 Oct P2SH wallet-support posts only; 8 Oct: kastle #372, #387, #388, #389 and releases; the rest is the latest dated read in the moved text, 4 Oct).

Moved from [STP-KAS/kaspa-master-file](https://github.com/STP-KAS/kaspa-master-file) main [`cf10a0f`](https://github.com/STP-KAS/kaspa-master-file/commit/cf10a0f53dc98279f12cd523be008879efff00fd) on 4 Oct 2026, branch `master/builders-split-2026-10-04`, under the master/builders split rule stp approved on 4 Oct 2026 (19:06 CEST). Text below is verbatim from the master; relative links were made absolute to that commit. Nothing here was re-checked on 4 Oct unless the text says so.

**The master keeps:** nothing; the whole row moved.

## What

Third-party wallet work on KCC-20: forbole/kastle KCC-20 UI merged into a feature branch, #372 into main closed unmerged on 6 Oct 07:21:22Z (head `84ebe285`); Kaspire KCC-20 swaps on TN10 Android and release v0.11.46 (extension 0.5.5). Not verified: swaps in the extension. No mainnet KCC-20 swap claimed.

## Moved text (verbatim)

### README Now row "Wallets and KCC-20" (whole row)

[forbole/kastle](https://github.com/forbole/kastle): [#369](https://github.com/forbole/kastle/pull/369) (KCC-20 UI surface) merged 1 Oct 13:48Z into the feature branch `feat/kron-token-ui`, **not main**. [#372](https://github.com/forbole/kastle/pull/372) KCC20-Integration into main is open, head [`ddfaf373`](https://github.com/forbole/kastle/commit/ddfaf373) (3 Oct 15:02Z, merge of main into the PR after UAT fix pulls #373–#375 and fee-model test pull #377, all merged 2 Oct). Only bot comments and reviews (CodeRabbit, Copilot); GitHub says `blocked`. [#357](https://github.com/forbole/kastle/pull/357) Stage 0 token display closed unmerged (1 Oct 13:44Z). On main, [#356](https://github.com/forbole/kastle/pull/356) KCC-12 provider prep landed as [`909bdf8c`](https://github.com/forbole/kastle/commit/909bdf8c02) (13:32Z) and was reverted by [`4bb38e01`](https://github.com/forbole/kastle/commit/4bb38e0184) (13:34Z). Per kaspirewallet post [2104215772717281321](https://x.com/kaspirewallet/status/2104215772717281321) (27 Sep; X not re-read on 2 Oct), KaspaRocket KCC-20 swaps are in the Kaspire Android app on TN10 only, with a testnet-only PSKT profile, and the Chrome extension update would follow "within the next days". Since then, Kaspire's GitHub [README L47](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/blob/505d70611fc6cbd264d5d1dc299988de928941ad/README.md#L47) lists TN10 among the extension networks (it already did at [`77d906f2`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/blob/77d906f20932da096406bac5928905f330af5335/README.md#L47), 28 Sep 13:57Z). Release [v0.11.46](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.46) (1 Oct 12:50Z) is "Kaspire Android 0.11.46 and Extension 0.5.5", with strict typed validation for known KCC20, KRON and Kaspire covenant flows. Not verified: whether KaspaRocket swaps run in the extension, and whether the Chrome Web Store serves 0.5.5. No KCC-20 swap is claimed on mainnet. Catalog.

### master.json now row "Wallets and KCC-20" (whole row; url https://github.com/forbole/kastle/pull/372; chip catalog)

forbole/kastle #369 KCC-20 UI surface merged 2026-10-01T13:48:30Z into feature branch feat/kron-token-ui, not main. #372 KCC20-Integration into main is open, head ddfaf373 (3 Oct 15:02Z, merge of main into the PR after UAT fix pulls #373-#375 and fee-model test pull #377, all merged 2 Oct). Only bot comments and reviews (CodeRabbit, Copilot); GitHub says blocked. #357 Stage 0 closed unmerged 1 Oct 13:44Z. On main #356 KCC-12 provider prep 909bdf8c (13:32Z) was reverted by 4bb38e01 (13:34Z). Per kaspirewallet post https://x.com/kaspirewallet/status/2104215772717281321 (27 Sep; X not re-read 2 Oct): KaspaRocket KCC-20 swaps in the Kaspire Android app on TN10 only, testnet-only PSKT profile; the Chrome extension update would follow within the next days. Since then the Kaspire GitHub README L47 lists TN10 among the extension networks (https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/blob/505d70611fc6cbd264d5d1dc299988de928941ad/README.md#L47; already at 77d906f2, 28 Sep 13:57Z), and release v0.11.46 (1 Oct 12:50Z, Kaspire Android 0.11.46 and Extension 0.5.5) keeps strict typed validation for known KCC20, KRON and Kaspire covenant flows (https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.46). Not verified: KaspaRocket swaps in the extension, and whether the Chrome Web Store serves 0.5.5. No KCC-20 swap claimed on mainnet.

## 5 Oct 2026 sweep

- kastle [#372](https://github.com/forbole/kastle/pull/372) still open at head `ddfaf373` (`blocked`, GET ~07:45 CEST). Kastle's new DOTK pulls #378/#379 (4 Oct) are on the [name-services](name-services.md) entry.

## 6 Oct 2026 sweep (GitHub reads ~07:45 CEST; not desk-checked)

- kastle [#372](https://github.com/forbole/kastle/pull/372) (KCC20-Integration, Stage 0) still open, head now `84ebe285` (5 Oct 16:27Z), `blocked`.
- [#387](https://github.com/forbole/kastle/pull/387) (open, head `3f5ab29b`, PR opened 5 Oct 19:49Z, base `KCC20-Integration`): KCC-20 transfers (Stage 1) through `@kronsdk/kron-sdk` 0.18.2; ADDRESS-owned pieces only, 3 token inputs per send, Ledger gated. The PR says a live mainnet transfer is still owed before merge.
- [#388](https://github.com/forbole/kastle/pull/388) (open, head `3a51a07b`, PR opened 5 Oct 22:05Z, stacked on #387): KCC-20 swaps (Stage 2) through the KRON bonding curve as a third swap provider, with a 0.75% Kastle fee (`KASTLE_SWAP_FEE_BPS`).
- Release [v2.61.0](https://github.com/forbole/kastle/releases/tag/v2.61.0) (5 Oct 16:22Z) ships swap + bridge (mobile parity) and gates Swap and Bridge for Ledger accounts; no KCC-20 code (#372, #387 and #388 are all unmerged).

## 8 Oct 2026 sweep (GitHub reads 8 Oct ~17:50 to 18:15 CEST; not desk-checked unless stated)

- **Correction to the 6 Oct notes:** the 19:49Z and 22:05Z times next to #387 and #388 are the PR open times, not head-commit times (now labelled so).
- [#372](https://github.com/forbole/kastle/pull/372), [#387](https://github.com/forbole/kastle/pull/387) and [#388](https://github.com/forbole/kastle/pull/388) were **closed unmerged** on 6 Oct at 07:21:22Z, 07:21:25Z and 07:21:29Z (heads `84ebe285`, `3f5ab29b`, `3a51a07b`). The 6 Oct reads (~05:45Z) were before that.
- They are replaced by [#389](https://github.com/forbole/kastle/pull/389) (opened 6 Oct 07:21:11Z, base `main`, open, head `fc7b6497`, 4 commits, 35 files): the whole KCC-20 feature in one PR, Stage 0 display, Stage 1 transfers through `@kronsdk/kron-sdk` (signs only the wallet's funding inputs) and Stage 2 KRON bonding-curve swaps with the 0.75% fee. The PR says Stage 1 and 2 passed review by "Fable" after fix rounds. Not merged; not in a release.
- Latest release still [v2.61.0](https://github.com/forbole/kastle/releases/tag/v2.61.0) (5 Oct). Kastle's dotK integration #381 merged on 7 Oct; see [name-services](name-services.md).

## 9 Oct 2026 sweep: P2SH wallet-support talk (talk only)

**Caveat: third-party, not audited, demo, not desk-tested. Talk only: no PR, no wallet release.** X posts of 7 Oct 17:22Z to 18:47Z, read by the desk on 8 Oct (no new X calls on 9 Oct).

- Michael Sutton [2107884393364595048](https://x.com/michaelsuttonil/status/2107884393364595048) (17:22:56Z): P2SH addresses are "very easy to implement in kaspa", the challenge is wide wallet support; KCC-20 has built-in support for hashed addresses (via KCC-2). [2107888723543146881](https://x.com/michaelsuttonil/status/2107888723543146881) (17:40:09Z): asks whether simple P2SH with hashed Schnorr addresses can go into kasvault, calling it "a 2-line silverscript contract".
- coderofstuff [2107890810205446625](https://x.com/coderofstuff_/status/2107890810205446625) (17:48:26Z): kasvault is only a web app; the real work is in the Ledger `app-kaspa` embedded app and would need work, maintenance and a security audit (per policy). [2107905753000652944](https://x.com/coderofstuff_/status/2107905753000652944) (18:47:49Z): it has to be implemented on the Ledger app itself before kasvault, Ledger Live or other clients can expose it, so it goes through a full feature process.
- Sutton [2107898108113809644](https://x.com/michaelsuttonil/status/2107898108113809644) (18:17:26Z) offers to put together a handoff for the task; [2107901954668249139](https://x.com/michaelsuttonil/status/2107901954668249139) (18:32:43Z) says the wallet section on kaspa.org should have this feature as a criterion.
- No PR, no code and no wallet release seen. Talk only.

## 20 to 21 Oct 2026: Kaspire P2SH accounts with KIP-22 addresses (release notes; GitHub read 21 Oct ~07:55 CEST; not desk-checked)

**Caveat: third-party, not audited, not desk-tested.** KIP-22 is an open Draft pull (kaspanet/kips #48); its number and derivation purpose are not assigned (see the master's KIPs and KCC-3/4/5 cells).

- [v0.11.53](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.53) "Kaspire Android 0.11.53 — P2SH accounts" and [extension-v0.5.11](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.11) "P2SH accounts and Covenant Vaults" (both published 20 Oct 12:37Z): a separate Mainnet P2SH account; "Receive KAS without publishing the spending public key. Spending reveals that key; fresh P2SH change avoids reusing it for new payments."; "Use KIP-22 derivation with a seed-based HD wallet."
- [v0.11.54](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.54) and [extension-v0.5.14](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.14) (20 Oct 21:10Z): "P2SH reliability" fixes.
- Main commit [`57f99426`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/57f99426) (21 Oct 00:02:44Z) "Release Android 0.11.56 and extension 0.5.18: KCC20 consolidation"; no matching release was listed at the read.
- This is the first wallet release seen here after the 9 Oct P2SH talk above. Release notes only; no address or spend checked.

## Sources (every link in the moved text)

- https://github.com/forbole/kastle
- https://github.com/forbole/kastle/pull/369
- https://github.com/forbole/kastle/pull/372
- https://github.com/forbole/kastle/commit/ddfaf373
- https://github.com/forbole/kastle/pull/357
- https://github.com/forbole/kastle/pull/356
- https://github.com/forbole/kastle/commit/909bdf8c02
- https://github.com/forbole/kastle/commit/4bb38e0184
- https://x.com/kaspirewallet/status/2104215772717281321
- https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/blob/505d70611fc6cbd264d5d1dc299988de928941ad/README.md#L47
- https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/blob/77d906f20932da096406bac5928905f330af5335/README.md#L47
- https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.46

## 21 Oct 2026 (r2 sweep): Kastle 2.61.2 and 2.61.3

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- [v2.61.2](https://github.com/forbole/kastle/releases/tag/v2.61.2) (07:12:54Z) carries [#397](https://github.com/forbole/kastle/pull/397) "fix: validate watched addresses, harden typed-data JSON parsing" (merged 06:42:25Z).
- [v2.61.3](https://github.com/forbole/kastle/releases/tag/v2.61.3) (09:32:29Z) carries [#401](https://github.com/forbole/kastle/pull/401) "fix(ci): read CWS upload result — upgrade submit to v2 API" (Chrome Web Store upload step; merged 09:31:10Z). main tip `5f1330f5`.
- The "Latest release still v2.61.0" line above is from 6 Oct; v2.61.1 followed on 14 Oct.

## 21 to 22 Oct 2026 (sweep): Kaspire KaspaRocket on Mainnet; Kastle #389 KRON curve rules

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- Kaspire [v0.11.58](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.58) "KaspaRocket Mainnet" (Android, 21 Oct 20:21:17Z) and [extension-v0.5.21](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.21) (21:19:21Z): KaspaRocket swaps on Mainnet ("bonding-curve, AMM and order-book routing"), listed before KRON; "Review token and pool covenant IDs ... before signing locally"; inputs checked "against Kaspire's own node"; signed swaps kept encrypted "for safe recovery without creating a second purchase". [v0.11.59](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.59) (20:38:55Z) is a "KaspaRocket recovery hotfix" for obsolete swaps saved by 0.11.58. Main tip `55f6784a`. Release notes only; no swap checked.
- Kastle [#389](https://github.com/forbole/kastle/pull/389) (KCC-20 display, transfer and swap; open, head `e07cfa8a`, 22 Oct 05:40:29Z): four commits on 22 Oct and the author's [comment](https://github.com/forbole/kastle/pull/389#issuecomment-6332395599) (04:04:00Z) align the KCC-20 curve submit with "KRON's confirmed production rules": mainnet sequencer `https://seq.kron.technology` (TN10 staging `seq.krontest.xyz`); resend, rebuild (max 3) or direct-to-node depending on whether the sequencer is reachable; curve trades capped at 2 token inputs because "A 3-piece curve sell exceeds the 500k compute-mass consensus cap" (his statement, not checked). Gate figures (287 to 296 e2e passed) are the author's. Not merged.

## 22 to 23 Oct 2026: Kastle 2.61.4 (GitHub read 23 Oct ~08:15 CEST)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- [v2.61.4](https://github.com/forbole/kastle/releases/tag/v2.61.4) (22 Oct 09:37:53Z) carries [#403](https://github.com/forbole/kastle/pull/403) "fix(analytics): rotate the PostHog project key" (leobragaz, merged 09:14:50Z as [`fbeb652e`](https://github.com/forbole/kastle/commit/fbeb652e1af69402fbeb809b46485680a326ccd1)). The PR body says it is the "Same project token as kastle-mobile (phc_9GNo…), exposed in the Oct 21 Railway breach and rotated in PostHog EU"; the author's statement, not checked. [#389](https://github.com/forbole/kastle/pull/389) (KCC-20 display, transfer and swap) is still open; its 12 commits were re-committed at 22 Oct 07:05:43Z and the head is now `1085a1d0` (was `e07cfa8a`). The author's [comment](https://github.com/forbole/kastle/pull/389#issuecomment-6333702503) (05:44:32Z) says that since `e07cfa8` a client abort or request timeout counts as "reachable", because it "says nothing about whether the sequencer already received the tx, so that route could create a second trade"; `ECONNRESET` and `socket hang up` are "Found, not fixed". His gate: "296 passed" (not run here).

## 23 to 24 Oct 2026: Kaspire Kasseal Mainnet (GitHub read 24 Oct ~07:45 CEST)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- Kaspire [v0.11.60](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.60) "Kasseal Mainnet" (Android, 23 Oct 13:11:35Z): "Mainnet Swap now lists KaspaRocket, Kasseal and KRON, in that order"; Kasseal curve and pool trades use "SDK 0.1.1, verified launch proofs, separately pinned Mainnet contracts, independent own-node input checks and local Rust script simulation"; curve trades use "exact 1,000-token lots"; "P2SH account history now paginates". Hotfixes [v0.11.61](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.61) "Rocket token transfer hotfix" (13:34:08Z), [v0.11.62](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.62) "Explorer link hotfix" (13:55:19Z, commit `e18adeeb` "correct KCC20 explorer links") and [v0.11.63](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.63) "Global Kasseal search" (23:35:35Z).
- [extension-v0.5.23](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.23) "Kasseal Mainnet and recovery" (24 Oct 00:34:32Z, main [`2f643211`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/2f64321139fbdab081c530cb9c6ec278c607a6e9)), covering 0.5.21 to 0.5.23: "Add Kasseal DEX to Mainnet Swap. The order is now KaspaRocket → Kasseal DEX → KRON"; "Verify launch proofs through the pinned SDK 0.1.1 unsigned planner"; "Execute the signed covenant scripts locally before returning signed transactions"; "Search the complete Kasseal catalogue by ticker or name".

## 24 Oct 2026: Kaspire Android 0.11.64 to 0.11.67, extension 0.5.27 (GitHub read 25 Oct ~07:50 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- Releases on [KaspaHUB21/Kaspire-Kaspa-Wallet](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases), all 24 Oct: [v0.11.64](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.64) "WalletConnect hotfix" (13:34:38Z; commit "recover WalletConnect requests and unblock KRC20 approvals"), [v0.11.65](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.65) "Progressive activity and reliable KAS history" (15:51:38Z), [v0.11.66](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.66) "Activity fixes and persistent token logos" (16:33:32Z), [v0.11.67](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.67) "Side Panel, Borrowed Receive and Activity" (19:35:36Z) and [extension-v0.5.27](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.27) "Side Panel, Borrowed Receive and reliable balances" (19:35:35Z). main [`2356935b`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/2356935b) (19:47:21Z), 5 commits in the window.

## 25 to 26 Oct 2026: Kaspire Android 0.11.68 and 0.11.69, Kastle KCC-20 standard draft (GitHub read 26 Oct ~07:45 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- Kaspire releases, both 25 Oct: [v0.11.68](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.68) "Kaspire Android 0.11.68 — Update options and Kasseal Browser" (16:33:37Z, target `de34219f`, Android build 211; "The browser extension remains **0.5.27**") and [v0.11.69](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.69) "Kaspire Android 0.11.69 — Sell presets and Kasseal market ranking" (17:00:34Z, build 212; "Add four theme-matched buttons in one row beneath the Sell amount field for **KaspaRocket, Kasseal and KRON**"). main [`6d54becc`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/6d54becc3cf2d264f6a04442f1f844adc598f304) "Release Android 0.11.69: sell presets and global Kasseal ranking".
- forbole/kastle draft [#406](https://github.com/forbole/kastle/pull/406) "feat(kcc20): KCC-20 standard read path and transfer builder" (leobragaz, 26 Oct 04:05:28Z, branch `feat/kcc20-standard`, base `feat/kcc20`, head `749e4322`, 64 files, +10911/−114): "Stacked on #389. Adds the finalized KCC-20 state layout (`kcc0020-112`) alongside the legacy 46-byte KRON layout"; "182 of 200 recent mainnet KCC-20 tokens use the standard layout. The current code reads only the legacy one, so those tokens are invisible"; "kascov used for **discovery only**"; "`kcc20_standard_enabled` flag, default **off**". Comments ([04:44:58Z](https://github.com/forbole/kastle/pull/406#issuecomment-6408434216), [04:54:31Z](https://github.com/forbole/kastle/pull/406#issuecomment-6408541953)): "Send wired in 210e98b"; "Ledger is out of scope per Leo"; send is "Now gated on `spendable > 0n`". Draft, not reviewed, not merged.

## 26 to 27 Oct 2026: Kastle KCC-20 standard merged, Kasseal launchpad and TN10 drafts; Kaspire Android 0.11.70 (GitHub read 27 Oct ~07:50 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle [#406](https://github.com/forbole/kastle/pull/406) "feat(kcc20): KCC-20 standard read path and transfer builder" (leobragaz) was merged by leobragaz into `main` at 27 Oct 02:51:35Z as [`2e554b15`](https://github.com/forbole/kastle/commit/2e554b1587183caf26b7f3d3eefa65a6426564d4) (base now `main`, head `98e1e2eb`, 70 files, +12023/−128). Its body keeps the `kcc20_standard_enabled` flag "default **off**" and, under "Not proven": "No on-chain spend. Testnet-10 confirmation is the gate before the flag goes on." Release pull [#407](https://github.com/forbole/kastle/pull/407) "chore(main): release 2.62.0" (release-please bot, 02:52:06Z) is open.
- [#411](https://github.com/forbole/kastle/pull/411) "feat: integrate the Kasseal launchpad" (leobragaz, 27 Oct 05:19:04Z, head `603542a2`, 35 files, +3447/−2), merged by leobragaz into `main` 27 Oct 07:00:38Z as `30c1addc`; its body: "the feature is behind `kasseal_enabled_extension`, which is off unless explicitly enabled. Do not enable it before a live testnet-10 trade succeeds." Two COMMENTED reviews by copilot-pull-request-reviewer[bot] (05:25:07Z, 06:13:27Z).
- [#412](https://github.com/forbole/kastle/pull/412) "feat: allow KCC-20 tokens on testnet-10" (leobragaz, 05:55:12Z, branch `feat/kcc20-ui`, head `26942d9f`, 31 files, +2149/−7), closed unmerged by leobragaz 27 Oct 06:57:37Z ("Superseded by #413."); its body: the P2SH address of a token cell "was hardcoded to mainnet, so a testnet cell encoded `kaspa:` and never matched a `kaspatest:` UTXO"; testnet-10 uses `idx.krontest.xyz` and `api.krontest.xyz`; e2e "195 passed, 2 failed" (`tests/krc721-grid-states.spec.ts:366` and `:457`, which the author says also fail on the base commit).
- KaspaHUB21/Kaspire-Kaspa-Wallet [v0.11.70](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.70) "Kaspire Android 0.11.70 — Kasseal 0.3.0 and TN10 integrations" (published 26 Oct 21:12:22Z, build 215): "Upgrade the unsigned Mainnet/TN10 planner to the pinned official SDK 0.3.0"; "New curve contracts protect the creator's first buy for 200 DAA (about 20 seconds)"; "The browser extension remains **0.5.27**".

## 27 to 28 Oct 2026: Kastle KCC-20 on testnet-10 and shared send screen merged; Kaspire Android 0.11.71 to 0.11.73 (Forge, TN10) (GitHub read 28 Oct ~07:50 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle [#413](https://github.com/forbole/kastle/pull/413) "feat: allow KCC-20 tokens on testnet-10 (extension)" (leobragaz, opened 27 Oct 06:57:05Z, head `4680c8ca`, 18 files, +472/−38) was merged into `main` at 06:59:32Z as [`894aae28`](https://github.com/forbole/kastle/commit/894aae2878c8b1b0f41f3fae154bc7acb66aac4d). Its body: "Lets the extension read, verify and send KCC-20 tokens on Kaspa testnet-10. `main` still gates every KCC-20 path to mainnet."; testnet-10 uses `idx.krontest.xyz` and `api.krontest.xyz`; "Swap and the KRON sequencer stay mainnet-only." It replaces #412.
- [#414](https://github.com/forbole/kastle/pull/414) "fix: KCC-20 send reuses the shared send screen" (leobragaz, opened 08:10:23Z, head `baec08d1`, 14 files, +1098/−515) was merged at 10:18:37Z as [`1658137d`](https://github.com/forbole/kastle/commit/1658137d); its body: "The KCC-20 logic is unchanged". A copilot-pull-request-reviewer[bot] review (08:16:16Z) listed open findings ("Submission races, blocked retries, inaccurate balance display, and test-server file exposure remain unresolved"); review fixes were pushed before the merge (`c0cb025c` "kcc20: fix review findings on the send reuse").
- Release pull [#407](https://github.com/forbole/kastle/pull/407) "chore(main): release 2.62.0" is still open, head `f35720b5` (27 Oct 10:19:13Z); its changelog lists #413, #411, #406 and #414.
- KaspaHUB21/Kaspire-Kaspa-Wallet [v0.11.71](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.71) "Kaspire Android 0.11.71 — Forge TN10 swaps and Rocket transfers" (published 27 Oct 19:51:04Z, build 216): "Enable buy/sell covenant orders for the pinned Forge 3.3 deployment profile"; [v0.11.72](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.72) "Kaspire Android 0.11.72 — Forge order submission hotfix" (20:08:57Z, build 217): "Remove the automatic direct-node deposit fallback after a Forge `/submit` rejection, timeout or malformed response."; [v0.11.73](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.73) "Kaspire Android 0.11.73 — Forge JSON compatibility and recovery" (20:37:42Z, build 218): "Supply the required top-level transaction `id` in signed SafeJSON sent to Forge." Each says Forge is Testnet 10 only and the extension stays 0.5.27.

## 28 to 29 Oct 2026: Kastle #415 (drops the Kasseal surface); Kaspire Android 0.11.76 (GitHub read 29 Oct ~07:45 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- leobragaz opened [forbole/kastle#415](https://github.com/forbole/kastle/pull/415) "fix(kcc20): tap opens token info, KCC-20 in the send picker, drop the Kasseal surface" (29 Oct 05:14:32Z, head `7ee85f2d`, base `main`, 23 files, +367/−1047), open. Its body lists "Three defects in the KCC-20 extension integration, reported from a desktop build of `2.61.4`": a token tap went straight to the send screen, KCC-20 was missing from the send picker (`AssetSelect`), and "#411 added `/kasseal` ... That surface was not requested. A launchpad belongs inside Swap." It removes the Kasseal screens and routes but "Keeps `lib/kasseal/` in full". A copilot-pull-request-reviewer[bot] review (05:18:03Z): "The asset detail page mislabels legacy KRON holdings as KCC-20, and the send picker omits the claimed-metadata warning for unverified tokens." A coderabbitai[bot] review (05:23:57Z) posted one actionable comment. Release pull [#407](https://github.com/forbole/kastle/pull/407) is still open at `f35720b5`.
- KaspaHUB21/Kaspire-Kaspa-Wallet [v0.11.76](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.76) "Kaspire Android 0.11.76 — Braid Mainnet and readable swap routes" (published 28 Oct 15:38:25Z, build 221; 0.11.74 and 0.11.75 were "private test builds" per its notes): "Add Braid to Android's Mainnet Swap selection alongside KaspaRocket, Kasseal and KRON", with pinned Mainnet tokens "THEN, GUZA, KRON, PEPE, IFWEN, ANSEM and KASCOV". "Extension **0.5.27**, Windows, iOS and their update channels are unchanged." Not checked here.

## 29 Oct 2026: Kastle #416 to #419 (GitHub read 30 Oct ~08:15 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- leobragaz opened four stacked pulls on [forbole/kastle](https://github.com/forbole/kastle) on 29 Oct, all open and none based on `main`: [#416](https://github.com/forbole/kastle/pull/416) "fix(assets): one top bar and one Send action on every token detail page" (07:15:41Z, base `fix/kcc20-parity-int`, head `fda79931`, 16 files, +931/−162), [#417](https://github.com/forbole/kastle/pull/417) "fix(kcc20): white hover border and fiat line on the dashboard row" (07:58:30Z, base `fix/asset-detail-cta-parity`, head `35c6915b`), [#418](https://github.com/forbole/kastle/pull/418) "fix(assets): render the top bar while the KCC-20 guard resolves" (08:18:58Z, base `fix/asset-detail-cta-parity`, head `a46915a9`) and [#419](https://github.com/forbole/kastle/pull/419) "fix(kcc20): the shared History | Token info control on the token page" (08:50:54Z, base `fix/asset-header-audit`, head `776887f7`).

## 30 to 31 Oct 2026: Kaspire Android 0.11.77 to 0.11.83 (GitHub read 31 Oct ~08:00 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- KaspaHUB21/Kaspire-Kaspa-Wallet published six Android releases (times UTC): [v0.11.77](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.77) "Kaspire Android 0.11.77 — Braid browser and DEX market metrics" (30 Oct 17:27:46Z, build 222; adds Braid at `https://app.braidswap.com/` to the in-app browser and USD market cap, KAS price and 24h KAS volume to the KaspaRocket and Kasseal swap lists), [v0.11.78](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.78) "Braid token selection hotfix" (17:47:58Z, build 223; Braid token balances read through `GET /merge-notes` instead of `/notes`, which "returned HTTP 405"), [v0.11.79](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.79) "Braid two-step swaps and recovery" (18:45:09Z, build 224; routes such as GUZA → KAS → THEN; "A two-step route uses one signed wallet deposit but **is not an atomic token-to-token exchange**", and if the second purchase fails "the recoverable asset is intermediate **KAS**"; "disclosed **1% partner fee** in KAS"), [v0.11.80](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.80) "Nexus Offers and Braid fixes" (19:24:30Z, build 225; the partner fee is checked against gross sale value; Nexus Offers login fix), [v0.11.82](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.82) "Braid swap reliability" (20:34:15Z, build 227; includes "the fixes first distributed separately in 0.11.81 and 0.11.82"; no v0.11.81 GitHub release) and [v0.11.83](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.83) "KRON recovery and Braid logo" (31 Oct 00:38:47Z commit, published 00:39:25Z, build 228; saved KRON swaps are rechecked for acceptance before any rebroadcast, and "A retry sends the identical stored bytes, not a newly signed purchase"). Each says the browser extension stays **0.5.27** and Windows and iOS are unchanged. main is [`5ec18402`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/5ec18402cae835c53170a00ddb8c6db10e91b2c6). The 0.11.78 notes report "872 tests passed" (the author's run, not a desk run). Not checked here.

## 31 Oct 2026: Kastle #389 closed, #406 merged (gh read 31 Oct)

- 31 Oct: [#389](https://github.com/forbole/kastle/pull/389) closed unmerged 26 Oct 09:07:19Z (head `1085a1d0`); [#406](https://github.com/forbole/kastle/pull/406) merged.

## 1 Nov 2026: Kastle #420 replaces #415 to #419; #421 Kasseal in Swap (GitHub read 1 Nov ~07:45 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- leobragaz opened [forbole/kastle#420](https://github.com/forbole/kastle/pull/420) "fix(kcc20): one branch for KCC-20 parity and asset detail consistency" (1 Nov 02:08:24Z, base `main`, head `fix/kcc20-parity-all` at [`00e92966`](https://github.com/forbole/kastle/commit/00e92966), 37 files, +1584/−1240). Its body: "Supersedes #415, #416, #417, #418 and #419. Merge this one, close those." and lists `npm run e2e` "478 passed". Open, not merged; reviews so far are bots only (Copilot and CodeRabbit, COMMENTED).
- [#415](https://github.com/forbole/kastle/pull/415), [#416](https://github.com/forbole/kastle/pull/416), [#417](https://github.com/forbole/kastle/pull/417), [#418](https://github.com/forbole/kastle/pull/418) and [#419](https://github.com/forbole/kastle/pull/419) were closed unmerged on 1 Nov, 02:08:33Z to 02:08:48Z, each with a "Superseded by #420" comment.
- [#421](https://github.com/forbole/kastle/pull/421) "feat(swap): Kasseal trades run through the existing swap screen" (03:05:00Z, base `fix/kcc20-parity-all` = #420's branch, head [`142300cc`](https://github.com/forbole/kastle/commit/142300cc), 6 files, +1829/−84), open. Its body: "A Kasseal token now behaves like any other token in Swap. ... No new route, screen, bottom bar or dashboard entry"; "Merge #420 first."

## 1 to 2 Nov 2026: Kaspire Android 0.11.84, 0.11.85, 0.11.87 (GitHub read 2 Nov ~19:25 CET)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- KaspaHUB21/Kaspire-Kaspa-Wallet releases (times UTC): [v0.11.84](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.84) "Faster KCC20 discovery and stable token identity" (1 Nov 17:02:02Z, commit `9428ba24` "address-scoped KCC20 discovery and stable token identity"), [v0.11.85](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.85) "Kasseal transfers and accurate KCC20 discovery status" (1 Nov 17:42:36Z, `7ea2421e`), [v0.11.87](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.87) "Jeetslab in Kaspire Browser" (2 Nov 15:52:15Z, `c34c838f`). No v0.11.86 release in the list.


## 3 to 5 Nov 2026: Kastle UTXO selection and consolidation (GitHub read 5 Nov; not desk-checked)

**Caveat: third-party, not audited, not desk-tested.**

- [#422](https://github.com/forbole/kastle/pull/422) merged as [`08e16332`](https://github.com/forbole/kastle/commit/08e163328ff6295107b32bdcf7136050dc5e9caf): app-side UTXO selection and real batch-fee pricing.
- [#424](https://github.com/forbole/kastle/pull/424) merged as [`259c0c55`](https://github.com/forbole/kastle/commit/259c0c55fb2560982a0f863c8605b79a13464152): consolidate small UTXOs for cheaper sends and Ledger. Current main is `259c0c55`. #423 closed superseded.
- [#420](https://github.com/forbole/kastle/pull/420) remains open at head `98683bbfa302737210938179e154b6b4a12d48dc`, 73 files. CodeRabbit reviewed on 5 Nov; bot findings are not maintainer review. #421 remains open on its branch.
- Release pull #407 remains open at `6e5481e1e4c455862a5a867c269cc2ee56fa8f59`; latest release remains v2.61.4.
- Separate wallet repo: kas-builder/KasSigner-iOS main [`074e8a00`](https://github.com/kas-builder/KasSigner-iOS/commit/074e8a00f7a60d1abd89a27881999fd50a7c894f), including a fee-estimate refresh when Send Max is disabled and transaction-entry fixes. Not desk-tested.

## 5 to 6 Nov 2026: Kastle #420/#426 merged; Kaspire 0.11.93–0.11.94 (GitHub read 6 Nov ~07:45 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-tested.**

- [#420](https://github.com/forbole/kastle/pull/420) "feat(kcc20): full KCC-20 parity with mobile in one branch" merged 6 Nov 06:32:39Z by leobragaz as [`3105c5b5`](https://github.com/forbole/kastle/commit/3105c5b5f6bd318574b83f3ba54ec18f215e4f5d) (head `d00ea5d2`). Reviews were CodeRabbit/Copilot only.
- [#426](https://github.com/forbole/kastle/pull/426) "fix(kcc20): resume stored Braid deposits without waiting for a Braid pair" merged 06:43:36Z as [`95cd39f4`](https://github.com/forbole/kastle/commit/95cd39f4083ea8abf9999dc7e553ebc8abfc1062) (the CodeRabbit finding from #420 that missed the merge). Current main is `95cd39f4`.
- [#421](https://github.com/forbole/kastle/pull/421) remains open at head `142300cc`, base `fix/kcc20-parity-all`, mergeable dirty.
- Release pull #407 remains open; latest release remains v2.61.4.
- Kaspire Android [v0.11.93](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.93) (5 Nov 18:50:12Z): KForge Mainnet swaps; Mainnet Swap venue order KaspaRocket, Kasseal, Braid, KForge, KRON; pinned v6 bonding-curve and pool paths on Mainnet and Testnet 10. [v0.11.94](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.94) (19:09:23Z): KForge independent-lookup hotfix (serialise node reads to avoid HTTP 503 treated as permanent failure). Main tip [`a1b70930`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/a1b70930bcc85206ad700bfde7151886aba298e5). Release notes only; not desk-checked.

## 6 to 7 Nov 2026: Kastle #421 closed unmerged (GitHub read 7 Nov ~07:50 CET; not desk-checked)

- [#421](https://github.com/forbole/kastle/pull/421) "feat(swap): Kasseal trades run through the existing swap screen" was **closed unmerged** 6 Nov 07:00:52Z (head [`142300cc`](https://github.com/forbole/kastle/commit/142300cc), base `fix/kcc20-parity-all`; `merged_at` null, no merge commit). Main remains [`95cd39f4`](https://github.com/forbole/kastle/commit/95cd39f4083ea8abf9999dc7e553ebc8abfc1062). Kaspire releases unchanged (latest v0.11.94).

## 7 to 8 Nov 2026: Kaspire Android 0.11.97 and 0.11.98 (GitHub read 8 Nov ~07:50 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- KaspaHUB21/Kaspire-Kaspa-Wallet [v0.11.97](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.97) published 7 Nov 18:27:49Z, "Kaspire Android 0.11.97 — KasForge Mainnet and browser dApps" (build 242). Notes say the changes are cumulative since 0.11.94 and include the separate 0.11.95 and 0.11.96 KasForge builds. KasForge is now at the end of Mainnet Swap: KaspaRocket, Kasseal, Braid, KForge, KRON, then KasForge. Mainnet order signing checks contract version 3.8 and the locally rebuilt buy-v5/sell-v4 templates. Browser adds KasForge, KasForge Vaults and ANTX Universe. Extension, iOS PWA and Windows channels are unchanged. No funded swap was executed during the author's release run.
- [v0.11.98](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.98) published 7 Nov 18:53:08Z, "Kaspire Android 0.11.98 — KCC20 discovery notice hotfix" (build 243). Kasvio is the primary standard-KCC20 holdings source; the blanket "Kascov exposes the top 100 holders" warning is removed from the asset overview. No changes to signing, local node checks, transfer limits, keys, backups or saved-swap recovery. Native signing libraries are unchanged from 0.11.97.
- Main tip [`5f34cff6`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/5f34cff6616e714f42776e15bf9e5de4280ba9b8) (7 Nov 18:52:37Z) "Release Android 0.11.98: prioritize Kasvio and fix KCC20 notices". Kastle main remains [`95cd39f4`](https://github.com/forbole/kastle/commit/95cd39f4083ea8abf9999dc7e553ebc8abfc1062); [#421](https://github.com/forbole/kastle/pull/421) stays closed unmerged; release pull #407 remains open; latest Kastle release remains v2.61.4. Release notes only; not desk-checked.

## 8 to 9 Nov 2026: Kaspire Android 0.11.99; KasSigner-iOS tip (GitHub/site read 9 Nov ~07:45 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- KaspaHUB21/Kaspire-Kaspa-Wallet [v0.11.99](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.99) published 8 Nov 14:43:21Z, "Kaspire Android 0.11.99 — KDOLLAR swap fee fix" (build 244). Notes: fixes KDOLLAR KaspaRocket swaps rejected with "Mainnet fee payout differs from reviewed terms"; KDOLLAR's deployed pool uses the KaspaDollar donation recipient for its treasury leg rather than KaspaRocket's ordinary treasury; adds a fixed recipient mapping restricted to KDOLLAR covenant `e5554a63a0fddf927fce200d55d7019e102d664c6d735063a7277936dc680a2c` and pool `2727d248acf34e81517afa28f58d5de023312e48ecdc5af8a1a7136ecbc4e0ce`; other pools keep the existing treasury pin; API-provided recipients are not accepted dynamically. The notes say no real-wallet signature, trade submission or payment was performed during verification.
- Main tip [`94d8d179`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/94d8d179b658c0075653f23e2fd09c296af9cd1b) (8 Nov 14:42:42Z) "Release Android 0.11.99: fix KDOLLAR swap fee validation". Kastle unchanged (main `95cd39f4`; #407 open; latest release v2.61.4).
- kas-builder/KasSigner-iOS main [`997a49a8`](https://github.com/kas-builder/KasSigner-iOS/commit/997a49a837d30686c8a4d7a73fe7d905d7c4929d) (9 Nov 02:14:02Z), 10 commits ahead of `074e8a00` (6–9 Nov, author titles): UTXO portfolio quick-add, KAS and portfolio chart sync and period checks, historical price autofill (`13e1d394`, 7 Nov), wallet-specific UTXO display sorting and KYC status filtering in the UTXO menu, and the app display name set to KasSigner-iOS. Not desk-tested.

## 9 to 10 Nov 2026: Kastle main `9b2dbf78` (GitHub/site read 10 Nov ~07:45 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle main [`9b2dbf78`](https://github.com/forbole/kastle/commit/9b2dbf78) (10 Nov 06:32:52Z), 9 commits ahead of `95cd39f4`: `c2d115fe` (#427, 9 Nov 09:19:10Z) "fix(qa): 2.61.5 — six QA defects on the KCC-20 parity line"; `40a558b3` (#429) "fix(currency): replace the dead exchange rates domain and cache rates for 10 min"; `8c49baed` (#430) "fix(qa7): received-leg USD, NACHO attribution, asset header with search"; `0e2db977` (#431); `9c32110b` (#432); `195572fe` (#433); `04dbb0b9` (#435); `3366683a` (#437) "fix(send): stop the false 'cannot be sent' flash and the Max-amount crash"; `9b2dbf78` (#438) "fix(hidden-tokens): land the hidden filter on main (#436 merged into a dead base)".
- Open [#434](https://github.com/forbole/kastle/pull/434) (10 Nov 04:57:29Z, head `462f23f3`) "fix(sign-broadcast): keep covenant binding on rebuilt change output"; its body says `applyP2SHFeeAdjustment()` rebuilt the change output as `new TransactionOutput(o.value - extraFee, o.scriptPublicKey)` with two arguments, while the constructor is `(value, script_public_key, covenant?)`, so a version-1 covenant transaction lost its binding.
- Release pull #407 "chore(main): release 2.62.0" open; latest GitHub release v2.61.4 (22 Oct). Kaspire unchanged since v0.11.99.

## 10 to 11 Nov 2026: Kastle 2.62.0/2.62.1; Kaspire 0.11.101/0.11.102 (GitHub/site read 11 Nov ~07:45 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle main [`39b04ee8`](https://github.com/forbole/kastle/commit/39b04ee8da9dbf48df85d0aca3ac61a2d26aa714) (11 Nov 02:18:23Z), 8 commits ahead of `9b2dbf78`: `87ae4bcd` (#434, 10 Nov 07:07:53Z) "fix(sign-broadcast): keep covenant binding on rebuilt change output"; `1a318b85` (#439) "fix(activity): dismissible warning panel, and KCC-20 links to kascov"; `b1527575` (#440) "feat(evm-history): in-app EVM and ERC-20 token history"; `5042dbc9` (#441); `0aa680e2` (#442) "fix(history): one shared history shell for every token family"; `80eb3a4a` (#407) "chore(main): release 2.62.0"; `53118929` (#444); `39b04ee8` (#445) "chore(main): release 2.62.1".
- Releases [v2.62.0](https://github.com/forbole/kastle/releases/tag/v2.62.0) (published 10 Nov 10:42:14Z) and [v2.62.1](https://github.com/forbole/kastle/releases/tag/v2.62.1) (11 Nov 02:18:40Z). v2.62.0 notes list features #406 (KCC-20 standard read path and transfer builder), #413 (KCC-20 on testnet-10, extension), #411 (Kasseal launchpad), #420 (full KCC-20 parity with mobile), #424 (consolidate small UTXOs), #440 (EVM history).
- Open issue [#446](https://github.com/forbole/kastle/issues/446) (RUSTWIRE, 11 Nov 05:34:47Z) "dApp signTx refuses covenant transactions since 2.62.0: request for a template allowlist": its body says `isCovenantTxJson` (added in #406) makes dApp `signTx` and `signAndBroadcastTx` refuse every transaction whose version is not 0 with `COVENANT_TX_UNSUPPORTED`; Kaspet (kaspet.app, described there as an on-chain pet game live on mainnet since 11 Nov, each pet a Toccata covenant UTXO) uses version-1 covenant transactions and removed Kastle for now. It asks for a template-hash allowlist or a decoded confirm screen.
- Open PR [#447](https://github.com/forbole/kastle/pull/447) (leobragaz, 11 Nov 05:55:53Z, head `1138f758`) "fix(kaspa): decode covenant dApp requests instead of refusing them": its body says KRON transactions are version-1 covenant transactions, KRON reported the 2.62 guard as a live regression, and the PR decodes the request against the wallet's node-verified KCC-20 pieces instead of refusing it.
- Kaspire main [`17d06cfe`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/17d06cfe717346c1b66600e5baee672a5b670227) (10 Nov 23:46:43Z). Releases: Android [v0.11.101](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.101) (build 246; Kasvio `/api/kcc20/v4` for Standard-KCC20 discovery, catalogue verified read-only at 580 tokens, Kascov per-read fallback, L2 QR fix from test-only 0.11.100; "Native signing support is not broadened"); [extension-v0.5.28](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.28) (Kasvio V4 primary, Kascov fallback, KCC20.info no longer used, DEX swap parity); Android [v0.11.102](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.102) (build 247) with iOS PWA 0.1.0-ios.24 (wallet-wide stale-indexer and unverifiable-holdings notices removed; transfer preparation, live-cell checks, authorization and signing unchanged per the notes).

## 11 to 12 Nov 2026: Kastle 2.62.2 and #453; Kaspire 0.11.104 (GitHub read 12 Nov ~07:45 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle main [`c6d5afa7`](https://github.com/forbole/kastle/commit/c6d5afa7582dca81162dc3f7ff26a719c6fa75b7) (12 Nov 05:50:25Z), 8 commits ahead of `39b04ee8`: `16f7cf13` (#447, 11 Nov 07:20:50Z) "fix(kaspa): decode covenant dApp requests instead of refusing them"; `ca4795fb` (#449) "fix(optimize): keep the node's reason, stop a dead round, and let the user copy a report"; `9f2e8444` (#448) "chore(main): release 2.62.2"; `ce9ce158` (#453, 12 Nov 02:27:21Z) "fix(optimize): only sweep UTXOs the wallet can sign, and never submit an unsigned batch"; `012e9110` (#443) "fix(ins): re-verify a resolved name before an EVM send signs"; `b644ada6` (#450), `3df6c526` (#452), `c6d5afa7` (#451) UI fixes per design.
- Release [v2.62.2](https://github.com/forbole/kastle/releases/tag/v2.62.2) (published 11 Nov 09:31:11Z): bug fixes #447 and #449. Release PR [#454](https://github.com/forbole/kastle/pull/454) "chore(main): release 2.62.3" open at the read.
- [#453](https://github.com/forbole/kastle/pull/453) body: a user report on 2.62.2, mainnet, hot wallet, `entriesBefore:11452`, 144 planned sweeps, the first signed transaction refused ("failed to verify empty signature script"); cause given there: the plan swept every entry the node returned for the address, and `signTransaction` leaves inputs it cannot sign with a 0-byte signature script without an error.
- Issue [#446](https://github.com/forbole/kastle/issues/446) still open after #447 merged.
- Kaspire main [`77094c5f`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/77094c5f79ab52427b7cce17cf65b7ccab7f801b) (12 Nov 01:42:02Z). Releases [extension-v0.5.29](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.29) (01:42:33Z) and Android [v0.11.104](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.104) (01:43:48Z, build 249): KRC20 tokens held in PSKT listings shown as a separate line (e.g. "+2,000 SOULS locked"), locked amounts read from the existing Kasplex address balance response or KRC20 mirror, Max and transfers exclude locked amounts; Android pull-to-refresh and a "Refresh wallet" button in the extension. Notes: "Android 0.11.103 (248) was a separate test APK"; Android "native signing cores are byte-identical to public 0.11.102"; the extension keeps the "unchanged released WASM signing core".

## 12 to 13 Nov 2026: Kastle #455 to #459; Kaspire 0.11.105 and 0.11.106 (GitHub read 13 Nov ~07:55 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle main [`2755e096`](https://github.com/forbole/kastle/commit/2755e096) (13 Nov 02:53:42Z), 5 commits ahead of `c6d5afa7`: `a82b5069` (#455) "fix: KCC-20 badge next to token name, verified tick in Security row only"; `1aca1b23` (#456) "fix: history detail sheet per mobile design"; `2996577d` (#457) "fix(extension): UAT v2 board items 4, 4b, 5, 12, 14, 16 (item 9 excluded)"; `1cac2912` (#458) "fix: show counterparty, date and unit on the token history row"; `2755e096` (#459) "feat: KRC-20 to KCC-20 migration guide before KAT Bridge".
- [#459](https://github.com/forbole/kastle/pull/459) body: step 1 explains "that the move happens on a separate website and is one-way, and the ~10 KAS fee estimate"; step 2 lists the 6 steps on KAT Bridge. leobragaz APPROVED 12 Nov 16:40:52Z; merged 13 Nov 02:53:43Z.
- No new Kastle release: latest is still v2.62.2. Release PR [#454](https://github.com/forbole/kastle/pull/454) now reads "chore(main): release 2.63.0" (head `908043b0`), open. [#460](https://github.com/forbole/kastle/pull/460) open (13 Nov 06:21:30Z).
- Kaspire main [`27dade9f`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/27dade9f51b6bd9b7c35a177c1a070ea3c756aa1) (13 Nov 04:13:08Z). Android [v0.11.105](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.105) (13 Nov 03:08:54Z, build 252): Kaspa News mobile connection enabled in the dApp browser ("No login or payment is performed automatically by this change"); Kaspa Vision and KasPass added. Android [v0.11.106](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.106) (04:04:30Z, build 254): "The old handler scanned the entire wallet and expected discovery results to already contain verified signing cells"; the new one "Resolves only the requested, pinned reference KCC20 covenant, verifies its token units and current spendable cells, and prepares the complete native transfer plan", and shows a cancellable preparation dialog; "Cancelling or rejecting does not sign or send tokens."

## 13 to 14 Nov 2026: Kastle #460 and #461; Kaspire 0.11.107 to 0.11.109 and extension 0.5.31 (GitHub read 14 Nov ~07:50 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle main [`e291ee79`](https://github.com/forbole/kastle/commit/e291ee7915056552329623a2d4fbf22964581233) (13 Nov 08:21:04Z), 1 commit ahead of `2755e096`: the merge of [#460](https://github.com/forbole/kastle/pull/460) (5 files, +327/−60). Per its body #460 adds a "KRC-20" pill on KRC-20 tokens, an optional "Migrate to KCC-20" button above Send ("hidden, never disabled, when migration is not possible") and KCC-20 Price and Value rows.
- [#461](https://github.com/forbole/kastle/pull/461) (base `fix/ext-krc20-token-page`, merged 07:44:22Z): per its body "Review found the component correct but unreachable", and it wires the shared token detail page so the badge, migrate button and Value row can appear in the shipped extension.
- No new Kastle release: latest is still v2.62.2. Release PR [#454](https://github.com/forbole/kastle/pull/454) "chore(main): release 2.63.0" open. [#462](https://github.com/forbole/kastle/pull/462) "fix: migration guide copy covers ERC-20" open.
- Kaspire main [`9f77f9fa`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/9f77f9fa77042fa1d9352a23011310b5fbc255c7) (13 Nov 23:41:24Z). Android [v0.11.107](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.107) (17:37:02Z, build 255) and [extension-v0.5.31](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.31) (16:13:35Z; notes cover 0.5.30 too): the rebuilt native core "accepts redeem scripts up to **64 KiB**, including the reported **56,899-byte** fee-holder unwrap size"; "`signPskt` is sign-only: it never submits a transaction for the dApp"; the regression fixture "is not KaspaCom's production contract". Android [v0.11.108](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.108) (23:22:52Z, build 256, unified biometric lockscreen) and [v0.11.109](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.109) (23:42:59Z, build 257, responsive fold-cover lockscreen).

## 14 Nov 2026: Kastle #462 merged; #463 and #464 opened (GitHub read 15 Nov ~07:45 CET; not desk-checked)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- forbole/kastle main [`fe813ad2`](https://github.com/forbole/kastle/commit/fe813ad2d323d018ffdfe0cfaf4600eaec74a4a6) (14 Nov 08:29:48Z), 1 commit ahead of `e291ee79`: the squash merge of [#462](https://github.com/forbole/kastle/pull/462) (6 files, +60/−40; leobragaz APPROVED 07:32:01Z and merged). Per its body the migration guide intro, KAT Bridge steps and Bridge row now say "KRC-20 and ERC-20" / "Migrate tokens to KCC-20", with the note "2 for KRC-20, 1 for ERC-20. Check the token and amount each time." leobragaz's comment (07:06:27Z): "Reach fix pushed as `2bd0387`, on top of the copy change. The guide no longer needs a holding."
- Opened by leobragaz: [#463](https://github.com/forbole/kastle/pull/463) "fix(history): USD value on every KCC-20, EVM KAS and ERC-20 row" (09:46:03Z, head `77d451f3`) and [#464](https://github.com/forbole/kastle/pull/464) "fix(ui): holding values keep 8 decimals instead of reading $0.00" (12:02:11Z, head `5a23cc20`); bot reviews only.
- No new Kastle release: latest is still v2.62.2. Release PR [#454](https://github.com/forbole/kastle/pull/454) "chore(main): release 2.63.0" open, head `8258c625`.
- Kaspire: no new release after v0.11.109; main still `9f77f9fa`.

## 24 Dec 2026 check

- **Kastle (`forbole/kastle`):** [v2.64.2](https://github.com/forbole/kastle/releases/tag/v2.64.2) published 23 Dec 04:39:38Z (bug fix [#526](https://github.com/forbole/kastle/pull/526): sweep submit stall). `main` at [`c1d6a1c1`](https://github.com/forbole/kastle/commit/c1d6a1c1) (23 Dec 07:06:37Z, [#523](https://github.com/forbole/kastle/pull/523) UTXO combining UI screens merged). Open PRs: [#530](https://github.com/forbole/kastle/pull/530) (release 2.65.0), [#531](https://github.com/forbole/kastle/pull/531) (wire UTXO combining), [#532](https://github.com/forbole/kastle/pull/532) (fix(evm)).
- **Kaspire (`KaspaHUB21/Kaspire-Kaspa-Wallet`):** 24 Dec releases [v0.11.163](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.163) (15:12:02Z, dot.k trading paused, ZKAS, TN10 OTS), [extension-v0.5.36](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/extension-v0.5.36) (15:29:11Z, empty release body; dot.k pause covered in v0.11.163 notes), [ios-v0.2.64](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/ios-v0.2.64) (16:00:18Z), [v0.11.164](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.164) (16:28:32Z, Android Build 312, ZKAS change display); `main` at [`168a58f7`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/168a58f7).
- **KasanovaWallet:** announced v0.9.4 on X ([2135859093973672325](https://x.com/KasanovaWallet/status/2135859093973672325), 23 Dec 22:04:25Z).
- Release notes only; not desk-tested.

## 28 Dec 2026 check

- **Kastle (`forbole/kastle`):** `main` at [`e66e8fc6`](https://github.com/forbole/kastle/commit/e66e8fc6) (28 Dec 06:22:00Z). Merged on 28 Dec by leobragaz: [#532](https://github.com/forbole/kastle/pull/532) "fix(evm): an unknown L2 balance is not shown or cached as 0" (04:22:04Z), [#533](https://github.com/forbole/kastle/pull/533) "feat(dotk): freeze dotK writes and split dotK flag into read and write" (05:58:47Z), [#531](https://github.com/forbole/kastle/pull/531) "feat(utxo): wire UTXO combining to wallet logic and retire Optimize funds" (06:03:35Z) and [#534](https://github.com/forbole/kastle/pull/534) "fix(dotk): re-check the write gate at node submission and keep the frozen copy clean" (06:22:01Z). Latest release remains [v2.64.2](https://github.com/forbole/kastle/releases/tag/v2.64.2) (23 Dec 04:39:38Z). Open: [#530](https://github.com/forbole/kastle/pull/530) "chore(main): release 2.65.0" and [#519](https://github.com/forbole/kastle/pull/519).
- **Kaspire:** `main` still [`168a58f7`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/168a58f7) (24 Dec 16:26:36Z); latest releases unchanged from the 24 Dec check.
- **kas-builder/KasSigner-iOS:** `main` [`20e5dc57`](https://github.com/kas-builder/KasSigner-iOS/commit/20e5dc57) (28 Dec 01:38:02Z, "Restore arrow navigation and QR tap to copy"), 20 commits ahead of [`997a49a8`](https://github.com/kas-builder/KasSigner-iOS/commit/997a49a8).
- Release notes and commit messages only; not desk-tested.


## 30 Dec 2026 check

- **Kastle (`forbole/kastle`):** `main` still at [`e66e8fc6`](https://github.com/forbole/kastle/commit/e66e8fc6) (28 Dec 06:22:00Z). Latest release remains [v2.64.2](https://github.com/forbole/kastle/releases/tag/v2.64.2) (23 Dec 04:39:38Z). Open since the 28 Dec check: [#535](https://github.com/forbole/kastle/pull/535) "fix: fade the Home tab row where tabs are cut off" (nicoletting, opened 29 Dec 13:54:54Z), [#536](https://github.com/forbole/kastle/pull/536) "fix: ZKas wallet service page, consent and send UI" (nicoletting, base `zkas/integration`, opened 30 Dec 08:37:26Z) and [#537](https://github.com/forbole/kastle/pull/537) "chore(deps): bump node-forge from 1.3.1 to 1.6.0" (dependabot, opened 30 Dec 09:58:14Z). [#530](https://github.com/forbole/kastle/pull/530) "chore(main): release 2.65.0" and [#519](https://github.com/forbole/kastle/pull/519) are still open.
- **kas-builder/KasSigner-iOS:** `main` [`c22f97de`](https://github.com/kas-builder/KasSigner-iOS/commit/c22f97de46275174e1f6da1afeccb01df786ff44) (29 Dec 03:10:17Z, "Polish KIP-22 account import and address navigation"), 24 commits ahead of [`997a49a8`](https://github.com/kas-builder/KasSigner-iOS/commit/997a49a8). Commits on main since [`20e5dc57`](https://github.com/kas-builder/KasSigner-iOS/commit/20e5dc57262b052e62c0d32f157dc83085e536fe): "Fix wallet confirmations and vault flows for 9.0" (28 Dec 17:10:28Z), "Restore KIP-22 Testnet 10 integration" (28 Dec 20:47:42Z), "Complete KIP-22 M5 sends on Mainnet and Testnet 10" (29 Dec 01:38:28Z) and `c22f97de`.
- **Kaspire:** `main` still [`168a58f7`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/168a58f7) (24 Dec 16:26:36Z). Issue [#3](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/issues/3) "Signing KCC-20 swaps: supported or planned?" (fingersllm) was closed by fingersllm on 28 Dec 17:26:55Z: "Thanks, your code already does this: 1 through `signPskt`, 2 with a warning, and 3 for kUSDT since 0.5.32. Closing."
- Release notes and commit messages only; not desk-tested.

## 31 Dec 2026 check

- **Kaspire:** Latest Kaspire Android release: [v0.11.178](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/releases/tag/v0.11.178) (30 Dec 15:02:17Z, tag at [`dc54ab3a`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/dc54ab3abeba89a99817df9d3317d5d8e230c789)); its notes describe experimental Genesis Zero (browse, mint, transfer and marketplace operations for supported NFTs) and DagDex (native tKAS buy and sell), both on Kaspa Testnet 10 only; "Genesis Zero is not enabled on Mainnet." and the browser extension, iOS PWA and Windows release channels are unchanged. Kaspire current main [`dc54ab3a`](https://github.com/KaspaHUB21/Kaspire-Kaspa-Wallet/commit/dc54ab3abeba89a99817df9d3317d5d8e230c789) (30 Dec 14:58:59Z).
- Release notes and commit messages only; not desk-tested. Third-party; not desk-checked.

## 1 Jan 2027 check

- kas-builder/KasSigner-iOS main [`d0f21c40`](https://github.com/kas-builder/KasSigner-iOS/commit/d0f21c40987196bd06b61335e51674944aba4205) (30 Dec 2026 00:36:56Z, "Link UTXO output addresses to the selected explorer"), [32 commits ahead](https://github.com/kas-builder/KasSigner-iOS/compare/997a49a837d30686c8a4d7a73fe7d905d7c4929d...d0f21c40987196bd06b61335e51674944aba4205) of [`997a49a8`](https://github.com/kas-builder/KasSigner-iOS/commit/997a49a837d30686c8a4d7a73fe7d905d7c4929d). The [8 commits after `c22f97de`](https://github.com/kas-builder/KasSigner-iOS/compare/c22f97de46275174e1f6da1afeccb01df786ff44...d0f21c40987196bd06b61335e51674944aba4205) (29 Dec 2026 18:59:48Z–30 Dec 2026 00:36:56Z) include `dcde20f5` "Set app version to 10.0" and commits showing the output type on UTXO cards and in UTXO selection titles.
- Commit messages only; not desk-tested. Third-party; not desk-checked.
