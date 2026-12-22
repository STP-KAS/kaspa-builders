# KasSigner (InKasWeRust): offline signer

**Chip:** `catalog`. Third-party. **Not Kaspa core. Not a KIP. Not an endorsement.**
**Last checked:** 2026-12-22 (GitHub release API read 22 Dec ~07:50 CET).

## 22 Dec 2026: release v1.1.3 (release notes only; not desk-tested, not audited)

**Caveat: third-party, not audited, not desk-checked; the authors' own words.**

- Repo [InKasWeRust/KasSigner](https://github.com/InKasWeRust/KasSigner): GPL-3.0, created 22 Mar 2026; description "Offline Signer, Seedmanager, Stego backup for Kaspa 100% RUST".
- [v1.1.3](https://github.com/InKasWeRust/KasSigner/releases/tag/v1.1.3) "KasSigner v1.1.3 - Rusty-Kaspa 2.3.0 plus the P4 rev 3.x add. Stateless by design": release created 21 Dec 20:58:06Z, published 22 Dec 00:00:30Z; tag `v1.1.3` points at [`d6ea736e`](https://github.com/InKasWeRust/KasSigner/commit/d6ea736ed5db05a85edb488d1c099ce88e46a09c), target branch `main`.
- Release notes: "On v1.1.2, a wipe left the seed's words and keys in the unit's memory until it was switched off; v1.1.3 clears them at once." "The wipe: on an unlocked unit those words and keys could be read over USB, and a delete also left the seed's public keys. Reported by @umqualquer85. Until you update, power the unit off after use."
- Also: the ESP32-P4 with chip revision 3.2 takes `p4v3` (`p4` stays for revision 1.3; revisions 3.0 and 3.1 not supported); a Signing Keys screen (Master, Kaspa, Account and Address keys, hidden until SHOW); code follows rusty-kaspa 2.3.0. Firmware files listed for M5Stack CoreS3 and Waveshare ESP32-S3-Touch-LCD-2 (fixed-focus and autofocus camera) units.
- Earlier mention: brt2412 posted a beginner guide on X ([2110857529890885892](https://x.com/brt2412/status/2110857529890885892), 15 Oct 22:17:07Z). The iOS companion kas-builder/KasSigner-iOS is tracked in [wallets-kcc20.md](wallets-kcc20.md).

## Limits and sources

Not built, flashed or run here. Sources: the GitHub release and repository API reads above (raw saved in the watch desk's 22 Dec raw directory).
