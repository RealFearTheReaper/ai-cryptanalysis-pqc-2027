# Changelog

All notable changes to this dossier are documented in this file.

## [v1.2.0] - 2026-12-12

### Added
- Added Apple Root Program Policy v2.1 (Section 1.7.1: Jan 15, 2027 ban on P-256 CA signing of subscriber certs; Mar 15, 2027 block across all Trust Purposes) and Mozilla Firefox's March 15, 2027 P-256 CA distrust alignment to the chronology, platform cutoff table, claims ledger, and `llms.txt`.
- Added Cloudflare's December 11 operational rollout (reissuing 100M+ managed edge certs to P-384 chains and leaf keys by Jan 15, 2027; 14x faster P-384 BoringSSL optimizations; Jan–Feb 2027 PQ Tunnel and private ML-DSA Origin CA certs) and Google Trust Services' 60-day lifetime reduction for P-256 intermediates.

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
