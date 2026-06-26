# bicport-anchor-sdk

**Open, chain-agnostic anchoring + verification SDK for BicPort device identity (`did:bp`) and signed-at-source
evidence.** Apache-2.0.

> This repository is the **open layer** of BicPort — the public good. It lets any project **anchor** a device's
> `did:bp` identity and a tamper-evident evidence root on a public ledger, and **verify** a device-data record's
> signature and provenance with **zero trust in BicPort** ("don't trust us, verify"). Chain-agnostic by design
> (`CHAIN=peaq|solana|hedera`).

## What this is (and what it is not)
**In this repo (OPEN, Apache-2.0):** the chain-agnostic anchoring SDK, the anchoring smart-contracts, the verification
tooling, and the API to the resolution layer.
**NOT in this repo (stays closed — BicPort's IP):** the device TrustZone-M firmware, the own-sensing algorithms,
silicon control/manufacturing, and keys. The open SDK never needs them — it works against signed records and public
anchors.

## Why it exists
DePIN, RWA and verifiable-AI rest on data from physical devices, yet that data is unverifiable at the source. BicPort
gives each device a **self-certifying identity** (`did:bp` — id = SHA-256(genesis); the genesis is private; the public
record leaks no manufacturer or serial) and signs its evidence **in firmware, at the source**. This SDK is the open
tooling that lets anyone anchor and verify that on a chain they already use — the hardware-trust link DePIN data lacks.

## Already live on mainnet (real tx — re-verify on the explorer)
- **peaq** (chainId 3338, `peaq.subscan.io`): Merkle-root anchor
  [`0xc10e071c…920cd`](https://peaq.subscan.io/tx/0xc10e071cb78357ed8afeeba61ce0e7c5a9c251c2fe3c2372efb4e5f9b89920cd)
  (`RootAnchored`; 8 readings → 1 root → 1 tx) · `did:bp` ↔ peaq-ID bind
  [`0x7910db0a…263c5`](https://peaq.subscan.io/tx/0x7910db0a6ae9d9f95ff24fa95fe7781eb767875919270eec6206f4916e6263c5)
  (peaq native DID precompile).
- **Solana** (`solscan.io`): Memo-root anchor
  [`5bwPSJtV…VpqWU`](https://solscan.io/tx/5bwPSJtVKodL3y4Jc6pgon7yU7rMoR1WRBLZoi4JkD3xTKT5sF3kfScLPWkXm8Z7qw12cqNKSokLbbjQ6rXVpqWU)
  (no rent, sub-cent).
- **Hedera** (HCS): compliance anchor.

A device record is COSE_Sign1-signed (NIST P-256 = ES256); many records batch into one Merkle **root**; only that
32-byte root is written on-chain (no telemetry, no serial numbers — privacy/GDPR by construction). The device never
signs a chain transaction.

## Standards (we reuse, we do not roll our own)
EDHOC (RFC 9528) · OSCORE (RFC 8613) · COSE (RFC 9052/9053) · CBOR (RFC 8949) · CoAP (RFC 7252) · ECDSA P-256 =
COSE ES256 (RFC 6979) · AES-CCM-16-64-128 · HKDF-SHA-256 — behind the Arm PSA Crypto API.

## Status
🚧 **Public SDK release in progress** — shipped as a funded milestone (anchoring SDK + verifier + demos + docs). The
live mainnet evidence above is real today; the core protocol is verified in emulation (KAT 40/40; golden vectors
38/38 byte-identical across C / Python / Kotlin). Watch/star for the SDK drop.

## Roadmap (the open deliverable)
- **M1** — anchoring + verification spec (chain-agnostic).
- **M2** — open SDK + working demo (anchor + resolve on peaq / Solana / EVM) + this repo populated.
- **M3** — end-to-end provenance verification (signed device record → anchored → verified) + integration docs.

## License
Apache-2.0.

## Links
- BicPort — bicport@bicport.com
- `did:bp` method (identity) — [link]
- Built in part with support from peaq / Solana ecosystem grants (in progress).

---
*Open layer of BicPort. The trust/identity firmware, own-sensing and silicon are separate, closed IP — not required to
use or verify this SDK.*
