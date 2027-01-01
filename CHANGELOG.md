# Changelog

All notable changes to this dossier are documented in this file.

## [v2.1.14] - 2027-01-01
### Added
- Logged the December 30 Bitcoin Waystone three-BIP draft PR wave in `BitcoinWaystone/bips` (PR #1 Wayscript, PR #2 Waystone P2MR replacing BIP-360, PR #3 secp521r1 Schnorr) introducing the standalone `secp256k1` spending-path compromise while ruling out coin freezing and deferring activation parameters.
- Logged OpenAI's December 31 `openai/math` PR #12 expansion (commit `a2bbc6f`, 821 manuscripts across 386 families, ~42% Lean-formalized), headlined by Family 389 ("The arithmetic tensor curve", Papers I-XXIX claiming Grand RH, Generalized Ramanujan, global Langlands for GL_n, and Bloch-Kato) plus January 1 MIT Lean verification files, with zero finite-field ECDLP impact.
- Logged Ethereum's December 31-January 1 overhaul of Core Standards Track Draft `EIP-8394` ("Post-Quantum Deposit System Contract", commits `13161a6`, `4ef5bd4`, and `77f1e26`) defining a registry-backed execution-layer PQ validator/builder deposit contract with two dedicated `EIP-7685` execution request types.

### Changed
- Updated the Q1 2027 timeline era pill from `Q1 2027 Cutoffs` to `Q1 2027 Sprint & Cutoffs` for `2027-01+` milestones, refreshed verification badges and static fallback counts (`59` events, `21` graded claims, verified `Jan 1, 2027`), and consolidated `llms.txt` in place.

## [v2.1.13] - 2026-12-31
### Added
- Logged the December 30 five-agency U.S. Government Follow-Up Joint Statement (ODNI, ONCD, NSA, CISA, NIST) naming priority at-risk algorithms (DSA, deprecated DH groups 22-24, pairing-based ECC, and prime-field elliptic curves other than P-384/P-521 including ECDH/ECDSA P-256 and Ed25519).
- Logged NIST's December 30 Accelerated Cryptographic Algorithm Transition Timelines superseding SP 800-131A and NIST IR 8547: immediate deprecation of elliptic curves under 384 bits (disallowed after Dec 31, 2027), immediate disallowance of FIPS 186 finite-field DH/MQV, deprecation of RSA and P-384+ after Dec 31, 2028, and general disallowance of quantum-vulnerable public-key algorithms after Dec 31, 2032.

### Changed
- Upgraded the `LEDGER_CLAIMS` ECC/P-256 target entry from `UNVERIFIED` to `CONFIRMED` following the December 30 five-agency statement, updated the leaf P-256 ledger note with NIST's December 31, 2027 cutoff, refreshed verification badges and static fallback counts (`56` events, `21` graded claims, verified `Dec 31, 2026`), and consolidated `llms.txt` in place.

## [v2.1.12] - 2026-12-29
### Added
- Logged Ethereum's December 28 (22:29-22:32 UTC) four-EIP Post-Quantum Standards Track Draft merge wave: Core `EIP-8581` (in-place validator XMSS and VRF key rotation), Core `EIP-8585` (codeless post-quantum EOAs, protocol keystore rotation, and `ecrecover` compatibility), Core `EIP-8586` (`0xef0102` application-code delegation for `EIP-8141` PQ keyed accounts), and Networking `EIP-8576` (XMSS-based PQ light-client verification under PQ Orbit `EIP-8558`).

### Changed
- Refreshed verification badges and static fallback counts (`55` events, `21` graded claims, verified `Dec 29, 2026`) and consolidated the December 28 Ethereum PQ EIP wave in `llms.txt` in place.

## [v2.1.11] - 2026-12-28
### Added
- Logged OpenAI's December 25 (merged December 27) `openai/math` PR #11 expansion (Family 387, eight model-generated manuscripts and Lean formalizations claiming the full strong Birch and Swinnerton-Dyer conjecture for elliptic curves over Q and abelian varieties over number fields; 764 manuscripts across 382 families; zero finite-field ECDLP impact).
- Logged Ethereum's December 27-28 merge of Core Standards Track Draft `EIP-8588` ("Disable Post-Quantum Material Registration", commit `61e1cfd`), specifying timestamp-triggered system calls to inhibit `EIP-8483` validator/builder PQ registration contracts and end per-block dequeue calls ahead of Ethereum's post-quantum fork.

### Changed
- Updated the existing `LEDGER_CLAIMS` BSD entry in place to cover both Family 386 (Dec 19) and Family 387 (Dec 25/27), synced static fallback counts (`54` events, `21` graded claims, verified `Dec 28, 2026`), and consolidated `llms.txt` in place.

## [v2.1.10] - 2026-12-27
### Added
- Logged Google DeepMind's December 27 update to its Generative AI Prohibited Use Policy (explicitly prohibiting reducing the security of widely used cryptography) and rollout of dedicated cryptanalysis safeguards on its latest Gemini models (Carbon and Neon) while preserving defensive PQC porting, Fairwind Program support, textbook study, and formal proof checking (AlphaProof Code).

### Changed
- Refreshed verification badges, static fallback counts (`52` events, `21` graded claims, verified `Dec 27, 2026`), and `llms.txt` primary-source summary and index.

## [v2.1.9] - 2026-12-24
### Added
- Logged Anthropic's December 22 publication of `anthropics/crypto-notes` (222 rough, unreviewed Claude-authored cryptography and complexity notes, MIT/CC0-1.0), including Lean-proved constant-time `P-384`/`P-521` implementations 3.4x-5.3x faster than AWS-LC on AVX-512 IFMA cores (Note `000002`), threshold `ML-DSA` handshakes (Note `000001`), and a 17-chapter review of Bitcoin's December 7 `P-521` + SHRINCS draft proposal (Note `000011`).
- Logged the December 22 bipartisan U.S. House Intelligence and Financial Services Committees letter urging financial institutions to treat PQC migration as a "cryptographic sprint" (non-statutory; indexed in NIST's NCCoE PQC FAQ on December 23).
- Added an `UNVERIFIED` epistemic ledger entry clarifying that `anthropics/crypto-notes` theoretical proofs and experimental signers lack independent human peer review and report zero break in live Bitcoin `secp256k1`.

### Changed
- Refreshed verification badges, static fallback counts (`51` events, `21` graded claims, verified `Dec 24, 2026`), and `llms.txt` primary-source summary and index.

## [v2.1.8] - 2026-12-22
### Added
- Logged OpenAI's December 21 launch of `GPT-6.2 Cyber` for vetted Daybreak Red defenders, confirmation of model-wide safeguards blocking misuse against widely used modern and post-quantum cryptography, and the `Daybreak for Cryptography` trusted-access pilot for mathematical and security researchers.

### Changed
- Refreshed verification badges, static fallback counts (`49` events, `20` graded claims, verified `Dec 22, 2026`), and `llms.txt` primary-source summary and index.

## [v2.1.7] - 2026-12-21
### Added
- Logged Google Trust Services' December 18 production cutover to NIST P-384 ECDSA issuing intermediates (`WE6`-`WE9`, replacing P-256 `WE1`-`WE5`, restoring 90-day validity, and dropping the P-256 `GlobalSign ECC Root CA - R4` chain) alongside opt-in 4096-bit RSA intermediates (`WR6`-`WR9`, defaulting January 2027).
- Logged Meta Engineering's December 21 post-quantum migration acceleration to end of 2027, including the start of WhatsApp end-to-end encryption (E2EE) hybrid PQC rollout for 1-to-1 chats on mobile and web (expanding H1 2027), hybrid `ML-KEM`/`ML-DSA` defaults for new internal asymmetric keys, and `P-256` to `P-384` hardening.

### Changed
- Updated `TRIAGE_CAS` for Google Trust Services from transitioning (60-day cap) to migrated (`WE6` P-384 live), synced `LIFE_ITEMS` messaging coverage to include WhatsApp's Dec 21 hybrid PQC E2EE rollout, consolidated `llms.txt` in place, and refreshed verification badges and static fallback counts (`48` events, `20` graded claims, verified `Dec 21, 2026`).

## [v2.1.6] - 2026-12-20
### Added
- Logged ZeroSSL's December 14 ECDSA P-384 CA cutover (retiring `ZeroSSL ECC DV SSL CA 2` P-256 in favor of `CA 3` P-384) alongside Sectigo's December 14 P-384 migration across `TIMELINE_EVENTS`, `TRIAGE_CAS`, and `llms.txt`.

### Changed
- Pruned 8 duplicate `CONFIRMED` vendor announcement rows from `LEDGER_CLAIMS` (28 -> 20 graded claims) so the Rumor vs. Reality ledger focuses strictly on contested rumors, preprints, misconceptions, and foundational statutory/protocol proofs while keeping full release chronology in `TIMELINE_EVENTS`.
- Consolidated superseded December 14 pre-launch Circle PQ Registry text and updated visitor PQC share to 73% (Cloudflare December 16 Radar Year in Review) across `index.html`, `PQC_RADAR_SERIES`, and `llms.txt`.
- Normalized all `CHANGELOG.md` entries to 1-byte ASCII `-` hyphens for clean GitHub Release notes.

### Fixed
- Resolved `TRIAGE_CAS` status contradiction where Sectigo still appeared as unmigrated after its December 14 P-384 cutover, splitting `Sectigo / ZeroSSL` (migrated P-384 chains) from `AWS ACM / Legacy P-256 CAs` (manual action required before March 15, 2027).
- Replaced hardcoded `Dec 8-17` timeline era pill with a dynamic December range label (`Dec 8-19`), sorted `TIMELINE_EVENTS` chronologically by `date` (fixing 2 out-of-order pairs plus runtime sort), updated stale `Dec 17, 2026` copy to `Dec 20, 2026`, and auto-hydrated hero proof chips (`46` events, `20` graded claims).

## [v2.1.5] - 2026-12-20
### Added
- Logged OpenAI's public `openai/math` family 386 release (Dec 19-20, commit `25d68c0`): four model-generated manuscripts and Lean 4 formalizations claiming proofs of the weak Birch and Swinnerton-Dyer (BSD) rank conjecture for elliptic curves over Q (leading-coefficient formula remains open) and finiteness of Tate-Shafarevich groups, alongside MIT mathematician Andrew Sutherland's Dec 20 independent verification passing 48 of 48 Lean kernel and comparator checks across 6 challenges (19,775 modules, standard axioms only; human peer review and Clay Institute evaluation pending).
- Added a `FALSE` epistemic ledger entry clarifying that OpenAI's BSD elliptic-curve proof concerns rational curves over Q - not finite-field ECDLP (`P-256` / `secp256k1`) - and poses zero attack on TLS or Bitcoin keys.

## [v2.1.4] - 2026-12-19
### Added
- Logged Microsoft's two-year post-quantum timeline acceleration (Dec 18): pulled its target for transitioning critical Microsoft products and services to hybrid cryptography with PQC forward from 2029 to the end of 2027, citing frontier-AI cryptanalysis advances alongside MDASH source-code crypto discovery and Windows 11 / Server 2025 / Windows 365 PQC support.
- Logged Binance's Post-Quantum Roadmap (Dec 17-18): set January 31, 2027 to complete 100% of planned NIST `ML-KEM` hybrid TLS and `ML-DSA` upgrades across API gateways, CDN, and backend KMS (~80% complete as of Dec 17), targeted end of March 2027 to transition eligible Bitcoin and major-coin cold wallets to single-use addresses (mitigation only; users need not move funds), and committed at least $10M with 57 listed projects engaged.

## [v2.1.3] - 2026-12-18
### Added
- Logged Bitcoin Core developer Pieter Wuille's "Waystone" cryptography upgrade proposal on Delving Bitcoin (Dec 17): proposes P2MR-based SegWit v2 `bc1z` outputs pairing `secp521r1` (P-521, optionally hybridized with `secp256k1`) and SHRINCS (`BIP-0363`), drops the "Tripwire" P-521 disabling mechanism after community pushback, makes backup SHRINCS branches optional, and defers ML-DSA due to lattice youth.
- Logged Circle's on-chain PQ Registry launch (Dec 17): deployed immutable, admin-free `PQRegistry` smart contracts across 27 EVM chains (including Ethereum, Arbitrum, Base, OP Mainnet, Polygon PoS, Avalanche, ZKsync Era, and Arc) plus `PQSignatureLog` on Arc for non-EVM and cold-wallet commit-and-reveal ownership records (records pre-compromise key associations only; does not move funds or make USDC quantum-resistant by itself).

### Changed
- Synchronized `CHANGELOG.md` and `llms.txt` SemVer metadata with the live v2.1.2 editorial dossier redesign (`v2.1.3`, verified `2026-12-18`).

## [v1.3.5] - 2026-12-17
### Added
- Logged Kaiyi Zhang's Codex-assisted classical ECDLP preprint ("Elliptic Curve Discrete Logarithms in L[1/2] Time", Dec 15-16): weaker existence theorem (unspecified constant) passed Lean 4 machine checking, while the sharper constant bound (sqrt(12)) awaits human review; even the headline estimate (~2^151 operations on 256-bit curves, >2^2000 per Tim Ruffing) is worse than Pollard's rho (2^128) with zero practical threat today, and any link to OpenAI/Anthropic's private Dec 5 findings remains unverified.
- Logged UK NCSC's four-part PQC migration roadmap (Dec 16): early-2027 "no regret" TLS 1.3 PQC and supplier-inventory guidance, February 2027 IPsec/PKI/TLS technical guidance updates, and Cyber Assessment Framework (CAF) commentary tied to UK CNI 2031 deadlines.
- Logged Chrome Certificate Transparency Log Policy enforcement (effective Dec 15): Pending, Qualified, and Usable Chrome-recognized CT logs now reject X.509 submissions containing non-RSA/ECDSA keys or signatures (including ML-DSA, SLH-DSA, and composite keys), locking public web PQC authentication onto Merkle Tree Certificates (MTCs).
- Logged Ethereum post-quantum escalation (Dec 16-17): Ethereum launched its first joint PQ testnet (second targeted Dec 18; Hegotá Q1 2027 / PQ Ethereum H1 2027 target) while EF researcher Justin Drake urged Tornado Cash BN254 users (>$362M remaining) to withdraw within days.

## [v1.3.4] - 2026-12-16
### Added
- Logged Mozilla's Post-Quantum Transition Policy Agenda (Dec 16): disclosed that 52% of Firefox-initiated secure connections now use post-quantum key exchange and urged governments to enforce public-sector PQC deadlines, reject encryption backdoors, establish coordinated disclosure for AI cryptanalysis, and protect independent researcher access.
- Logged Cloudflare's 2026 Radar Year in Review (Dec 16): confirmed 73% of HTTPS connections to Cloudflare are now protected by post-quantum encryption (up from ~60% at the start of 2026).
- Logged Let's Encrypt's ACME post-quantum rollout (Dec 14-15): enabled `ML-DSA-44` ACME account keys in production and enabled hybrid `mlkem768x25519` TLS key exchange on its staging API (targeting early January 2027 for production).
- Logged Bitcoin `bitcoin/bips` formal assignment of BIP 363 (Dec 15, PR #2407) to SHRINCS (Shrunken SPHINCS), a SHA-256 hash-based semi-stateful post-quantum signature scheme (unmerged draft; cryptography spec only, no consensus/activation timeline).

## [v1.3.3] - 2026-12-15
### Added
- Logged Sectigo's ECC P-256 CA cutover (Dec 14): switched new certificates, renewals, and reissues of affected public ECC TLS and S/MIME certs to new P-384 issuing CAs ahead of the Dec 15 90-day renewal trap, and targeted February 2027 for Merkle Tree Certificates (subject to Chrome approval) alongside an active private ML-DSA PKI pilot.
- Logged Cloudflare's post-quantum TLS client detection launch (Dec 15): exposed `request.cf.tlsClientKeyExchangeGroup` in Workers, `cf.tls_client_key_exchange_group` in Rules, and `ClientTLSKeyExchangeGroup` in Logpush (`X25519MLKEM768` vs. classical `X25519`/`P-256`) for per-path enforcement and browser upgrade notices.

## [v1.3.2] - 2026-12-14
### Added
- Logged Circle's Post-Quantum Readiness Targets (Dec 14): March 31, 2027 target to harden core administration, minting, and custody keys across USDC, EURC, Arc, CCTP, Gateway, Circle Mint, cirBTC, and USYC; Arc mainnet on-chain NIST `SLH-DSA-SHA2-128s` (`FIPS 205`) verification with planned `ML-DSA-65` (`FIPS 204`), `EIP-8141`, and `EIP-8151` support; and an open PQ Key Registry launching later this week for pre-recorded wallet recovery proofs.
- Logged Chainalysis Bitcoin on-chain migration telemetry (Dec 11) and Dec 13 Bitcoin SHRINCS + P-521 momentum: over $30 billion in BTC left quantum-vulnerable addresses across 610,000+ transactions (reducing exposed supply from 35.9% to 33%), while Blockstream CEO Adam Back backed pairing hash-based SHRINCS signatures with P-521 ahead of a late-January 2027 developer proposal target.

### Fixed
- Synchronized `BRIEFING_META` (`v1.3.2`, `2026-12-14 10:25 EST`) with visible dossier headers and preserved Wave 3's Two-Layer Plain-English `README.md`.

## [v1.3.1] - 2026-12-13
### Added
- Logged NY Public Service Commission utility order (Dec 12) targeting NIST PQC for critical electric, gas, and steam systems by March 15, 2027 with 60-day manual-operation contingency reporting.
- Logged Delving Bitcoin technical analysis (Dec 12) by libsecp256k1 maintainer Tim Ruffing urging urgent migration off `secp256k1` and detailing one-time precomputation vs. per-key attack economics.
- Logged 200+ academic cryptographers' open letter (Dec 12) requesting controlled frontier-model access to test and design replacement cryptosystems.

## [v1.3.0] - 2026-12-12
### Added
- Live Q1 2027 countdown strip (`Jan 15`, `Feb 23`, `Mar 15`) and compact 1-sentence hero hook above KPIs on Executive Analysis.
- Interactive hover/keyboard crosshair scrubbing, shaded 42.2 pp origin-lag band, and live monthly readout on the promoted Post-Quantum TLS Adoption chart.
- Dual-Coding grayscale-safe SVG schematics and TL;DR-first progressive disclosures on Pillars A-D (auto-expanded on print).
- Visual vertical timeline spine, sticky era jump pills, and 1-tap Domain/Grade filter pills with live counts on Master Chronology.
- Interactive 4-node horizontal Crisis Severity Track, 2-column Impact Stat Rails, and visual Risk-Meter bars on Leak Crisis Timeline.
- Clickable stacked Verdict Ratio Bar and 1-tap Debunked Rumors filter on Claims & Sources Ledger.
- Interactive 10-second "Am I Exposed?" Stack Triage widget with live command highlighting and Days-Left badges on 2027 Readiness Playbook.
- Ambient `2px` top scroll-progress bar respecting `prefers-reduced-motion`.

## [v1.2.1] - 2026-12-12

### Added
- Added `Ctrl+K` / `Cmd+K` quick-jump Command Palette across all sections, actions, 28 chronology milestones, and 18 graded claims, plus full site-wide WCAG 2.2 SC 1.4.13 tooltips on section tabs, epistemic badges, table headers, and filter controls.

### Fixed
- Moved the Executive Hero and scannable 4-row Latest Shifts feed inside View 1 (`#panel-analysis`) with a compact deadline context bar on Tabs 2-5 so tab navigation renders target sections immediately above the fold.
- Enforced closed-tooltip `pointer-events: none` safety, dynamic `scroll-margin-top` focus clearance (WCAG 2.2 SC 2.4.11), `>= 44x44px` coarse-pointer touch targets, and a slim mobile sticky tab bar reclaiming 137px of vertical reading room on `390x844` screens.
- Flattened nested card-inside-card containers on the Hero KPI strip and CLI Command Builder, raised metadata pills to a `12px` minimum floor, and updated stale KPI/callout/clipboard summary labels to match four-browser March 15 convergence.

## [v1.2.0] - 2026-12-12

### Added
- Added Apple Root Program Policy v2.1 (Section 1.7.1: Jan 15, 2027 ban on P-256 CA signing of subscriber certs; Mar 15, 2027 block across all Trust Purposes) and Mozilla Firefox's March 15, 2027 P-256 CA distrust alignment to the chronology, platform cutoff table, claims ledger, and `llms.txt`.
- Added Cloudflare's December 11 operational rollout (reissuing 100M+ managed edge certs to P-384 chains and leaf keys by Jan 15, 2027; 14x faster P-384 BoringSSL optimizations; Jan-Feb 2027 PQ Tunnel and private ML-DSA Origin CA certs) and Google Trust Services' 60-day lifetime reduction for P-256 intermediates.

### Changed
- Updated top KPI callout and March 15, 2027 cutoff summary to reflect universal four-browser convergence (Chrome, Edge/WebView2, Apple, and Firefox).

## [v1.1.0] - 2026-12-11

### Added
- Added Google's December 10, 2026 Android PQC roadmap (aligning Android with Chrome's March 15, 2027 ECDSA P-256 CA timeline, advising developers to drop certificate pinning, and detailing Android 17 / Pixel 11 hardware-backed `ML-DSA`, Keystore `ML-KEM`, and Merkle Tree Certificates) to the chronology, platform cutoff table, claims ledger, and `llms.txt`.
- Added Let's Encrypt's December 10, 2026 Executive Director update confirming its €1M Sovereign Tech Agency-backed Merkle Tree Certificates build remains on track for early-2027 public availability.

### Changed
- Improved dark-theme contrast on muted metadata and unselected tab shortcut pills (`--text-muted` lightness raised from `0.640` to `0.675`).

## [v1.0.0] - 2026-12-08

### Added
- Initial public release of the interactive single-file dossier (`index.html`) with URL hash deep-linking (`#analysis`, `#chronology`, `#crisis`, `#ledger`, `#playbook`, `#all`), OKLCH dark-first theme, light-paper toggle, and black-toner `@media print` stylesheet.
- Coverage through December 8, 2026 evening EST, including Anthropic's universal `Claude Opus 5.5` / `Fable 5.2` / `Mythos 5.2` cryptanalysis safeguard update and OpenAI's `Daybreak` coordinated vulnerability response post.
- Interactive Cloudflare Radar visitor (`72.7%`) vs. origin (`30.5%`) post-quantum adoption chart, 22-milestone filterable chronology, 3-phase conditional leak crisis model, 16-claim primary-source ledger, and read-only OpenSSL 3.5+ / PowerShell 7 self-audit command builder.
- Machine-readable `llms.txt` companion and `1200x630` OpenGraph preview card (`assets/og-preview.png`).
