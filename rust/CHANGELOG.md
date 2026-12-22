# Changelog

All notable changes to bwipp-rs are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
adheres to [SemVer](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-22

Maintenance release: no API or barcode-output changes.

### Security
- Refreshed `Cargo.lock`, moving `serde_json` (a development-only dependency,
  via `wasm-bindgen-test`) to 1.0.157 to clear RUSTSEC-2026-0649,
  RUSTSEC-2026-0650 and RUSTSEC-2026-0659, and replacing the yanked
  `pin-project-lite` 0.2.17.

### Changed
- Updated the remaining locked dependencies to their latest compatible
  versions. `qrcode` (0.14.1), `datamatrix` (0.3.2) and `image` (0.25.9) are
  deliberately held; the MSRV stays at rust 1.85.
- Fixed two lints reported by clippy 1.100 (no behaviour change).

## [0.1.1] - 2026-05-30

### Fixed
- Constrained the `image` dependency to `>=0.25, <0.25.10`. image 0.25.10
  raised its MSRV to rust 1.88, which broke building bwipp-rs on its declared
  MSRV of rust 1.85; pinning to 0.25.9 keeps the crate buildable on 1.85 as
  documented.

## [0.1.0] - 2026-05-30

Initial public release.

bwipp-rs is an independent, pure-Rust port of BWIPP (Barcode Writer in Pure
PostScript). It renders barcodes to SVG and PNG with no Ghostscript, Node.js,
or other external runtime — a single library + CLI + WebAssembly bundle.

### Added
- 169 user-facing symbology IDs reachable through `Symbology::from_id`,
  spanning linear, retail / EAN / UPC, GS1, postal 4-state, 2D matrix,
  stacked, healthcare (HIBC), and colour (Ultracode) families. See
  [`PORT_STATUS.md`](PORT_STATUS.md) for the per-symbology verification table.
- SVG and PNG renderers, a `bwipp` CLI, and a `wasm32-unknown-unknown`
  binding exposing `renderSvg` / `renderPng` / `listSymbologies`.
- `#![forbid(unsafe_code)]` in the core library.

[0.1.2]: https://github.com/erdzan12/bwipp-rs/releases/tag/v0.1.2
[0.1.1]: https://github.com/erdzan12/bwipp-rs/releases/tag/v0.1.1
[0.1.0]: https://github.com/erdzan12/bwipp-rs/releases/tag/v0.1.0
