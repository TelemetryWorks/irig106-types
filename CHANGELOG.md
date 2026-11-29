# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## [0.2.0] - 2026-11-29

### Added

- `packet_facts::{PacketFacts, KnownDataType}`, also re-exported at the crate root: non-exhaustive Copy header observations with no payload ownership, allocation, parsing or validation policy. The frozen `PacketFacts::new_v1` requires all nine observations explicitly; DATA is passed separately as a borrowed slice.
- Raw routing codes and limited names for setup Format 1 (0x01) and time Formats 1/2 (0x11/0x12), plus mechanical packet-flag and checksum-width views. Unnamed codes and contradictory observations remain intact; no recording edition, trust or TMATS/time meaning is inferred.
- Target-size tests enforce `size_of::<PacketFacts>() <= 32` natively on x86_64/aarch64 and at compile time on wasm32. Optional serde covers the new values without adding validation; all nine current facts remain required. Future optional fields must default to absence, and unknown fields remain ignored in self-describing named-field formats.
- Complete public API contracts, standard citations, compiled guide examples, consumer map, constructor/size/serde evolution contract, and [0.2 migration notes](https://github.com/TelemetryWorks/irig106-types/blob/v0.2.0/docs/MIGRATING-0.2.md).
- Organization-standard Trusted Publishing qualification and PR dry runs, pre-approval provenance, CycloneDX SBOM, checksums, and permanent GitHub Release evidence. The next-release gate requires matching committed notes and a dated CHANGELOG; historical 0.1.0 is neither re-released nor retroactively attested.

### Changed

- Public 0.1.0 APIs and existing values remain unchanged. Edition 2024, MSRV 1.85, `no_std` without `alloc`, default `std`, optional `serde`, and no required dependencies are retained.
- Publish through `.github/workflows/trusted-publishing.yml` only, with owner approval in `crates-io`. The owner must verify the crates.io publisher registration before tagging. Never use a stored registry token or publish locally.
- Weekly OpenSSF Scorecard 2.6.0, workflow security linting, documentation enforcement and repository/package badges support release qualification. These controls do not claim a measured SLSA level or end-to-end allocation/throughput result.
- Owner release order is types 0.2 → core 0.3 → tmats 0.1. Types supplies the shared vocabulary; this crate does not implement the consumers' adapters, TMATS assembly or clock policy.

## [0.1.0] - 2026-11-15

0.1.0 is the first real release; 0.0.1 was a name placeholder. Releases are
published only through crates.io Trusted Publishing (OIDC) from the
environment-approved GitHub Actions workflow,
never a stored registry token or local publication.

### Fixed

- T-10: `Ch4BinaryTime::from_secondary_bytes` and `from_intra_packet_bytes` now read `[reserved, microseconds, low_order, high_order]` as little-endian 16-bit words (106-24R1 Figure 11-4). Previously high-order and microseconds were swapped. Signatures and raw field types are unchanged; all 32 high/low count bits are preserved, including low `0x8000` (327.68 s). Documented Chapter 4 §4.7 weighting, 106-24R1 microsecond leading zeros, and downstream adoption.
- T-5: `Ertc::to_nanos` counts 1 ns per tick, retaining its `u128` return type; RTC stays at 100 ns.
- T-6: source 3 decodes as `Reserved(3)`; removed the incorrect `TimeSource::Gps` variant. Renamed `InternalRtc` to `InternalFromRmm` for SRC 2, including the serde variant name. The SRC mapping applies from 106-05; 106-04 defines EXT bit 0 and reserves bits 3–1.
- T-7: FMT 0xF decodes as the new `TimeFormat::None` (payload invalid) from 106-05 onward; 106-04 reserves FMT 0x6–0xF. Edition handling remains in `irig106-time`.
- Corrected the archive evidence: 106-04 Chapter 10 is in the full PDF (§10.6.3.3, Figure 10-15); clarified that §11.2.1.1 e lists version codes and Table 11-4 gives each data type's current version.

### Added

- Shared transparent `i128` quantities `SignedNanos`, `SignedRtcTicks`, and `SignedUnixSeconds`, exported from `units` and the crate root, with optional serde. Signed ticks convert to nanoseconds with checked multiplication; signed duration magnitude/unsigned conversion and signed Unix unsigned conversion reject out-of-range results. Unsigned Unix seconds and durations widen exactly with `to_signed`.
- `TaiSeconds::to_signed_unix` retains exact signed results using widened arithmetic and a caller-supplied offset. The TAI epoch remains PTP 1970, not 1958; no historical offset is inferred.
- Tag-only release workflow with full verification, package dry run, and environment-approved crates.io Trusted Publishing; owner setup and release procedure in `docs/RELEASING.md`.
- Explicit README metadata and package allowlist retaining source, tests, LICENSE, README, and CHANGELOG while excluding CI and repository-only documentation.
- T-7: `IrigTimeSource` and `from_raw` for ITS values 0–7 and reserved values, with edition/format applicability documented.
- T-9: `version::Irig106Version`, re-exported at the crate root, with separate `from_setup_record` and `from_data_type_version` mappings. Reserved codes, including 0x0F and setup-record zero, remain `Unknown(raw)`; no invented 106-23 code.
- Standard-derived regression tests and a review/adoption record in `docs/STANDARD-VALUES-REVIEW.md`.
- `Rtc` (48-bit Relative Time Counter) and `Ertc` (64-bit Extended RTC), migrated from `irig106-time`.
- `Ch4BinaryTime` and `Ieee1588Time` wire-level time representations, migrated from `irig106-time`.
- `TimeSource`, `TimeFormat`, `DateFormat`, `SecHdrTimeFormat` enums, migrated from `irig106-time`.
- Unit/epoch newtypes: `UnixSeconds`, `TaiSeconds` (with `to_unix`), `TaiUtcOffset`, `NanosDuration`.
- `TypesError` with `BufferTooShort` and `OutOfRange` variants.
- `no_std` support, optional `std` and `serde` features. MSRV 1.85.

### Changed

- Changed since pre-release Git revision `48f1834` (used by `irig106-time`): `TaiSeconds::to_unix` returns `Option<UnixSeconds>` and rejects negative/out-of-`u64` results instead of saturating. No saturating compatibility API is retained.
- Changed since pre-release Git revision `48f1834` (used by `irig106-time`): `NanosDuration::from_secs`, `from_millis`, and `from_micros` return `Option<NanosDuration>`, rejecting scaling overflow with `None` rather than clamping. `new`/`get` and the explicitly truncating `as_rtc_ticks` are unchanged. Git consumers must handle `None`; `irig106-time` can replace its local signed wrappers with the shared definitions.
- Edition 2024 and MSRV 1.85, the same across the IRIG 106 ecosystem (owner, 2026-09-27); CI checks 1.85. Formatting follows the 2024 style edition.

[0.2.0]: https://github.com/TelemetryWorks/irig106-types/releases/tag/v0.2.0
[0.1.0]: https://github.com/TelemetryWorks/irig106-types/releases/tag/v0.1.0
