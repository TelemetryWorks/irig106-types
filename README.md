# irig106-types

[![CI](https://github.com/TelemetryWorks/irig106-types/actions/workflows/ci.yml/badge.svg)](https://github.com/TelemetryWorks/irig106-types/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/TelemetryWorks/irig106-types/badge)](https://scorecard.dev/viewer/?uri=github.com/TelemetryWorks/irig106-types)
[![crates.io](https://img.shields.io/crates/v/irig106-types.svg)](https://crates.io/crates/irig106-types)
[![docs.rs](https://docs.rs/irig106-types/badge.svg)](https://docs.rs/irig106-types)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/TelemetryWorks/irig106-types/blob/main/LICENSE)

Zero-cost abstractions and foundational types for IRIG 106 telemetry.

`irig106-types` is intended as the shared vocabulary of the TelemetryWorks
IRIG 106 crate ecosystem. Consumers include the published `irig106-core`
(re-exports `Rtc` and returns it from `Header::rtc()`) and the rebuilt
`irig106-time` through its repository dependency. As of 2026-11-23,
`irig106-core` is the only reverse dependency on crates.io. `irig106-tmats`
is a planned consumer of PacketFacts; decode and cli describe intended roles.

The crate defines counters, wire-level time representations,
time-related enumerations, and unit/epoch newtypes, and nothing else: no I/O,
no parsing of whole packets, no correlation.

- `#![no_std]`, no `alloc`, no required dependencies
- Edition 2024, MSRV: Rust 1.85 (the same across the IRIG 106 ecosystem)
- License: Apache-2.0

## Contents

| Module | Types | Notes |
|--------|-------|-------|
| `packet_facts` | `PacketFacts`, `KnownDataType` | Copy header-only observations (32-byte budget); raw routing byte plus limited named view; payload bytes borrowed separately |
| `rtc` | `Rtc`, `Ertc` | 48-bit RTC (masked, wrap-aware elapsed time) at 100 ns/tick; 64-bit ERTC at 1 ns/tick |
| `binary_time` | `Ch4BinaryTime`, `Ieee1588Time` | Raw secondary-header / intra-packet time fields |
| `time_enums` | `TimeSource`, `TimeFormat`, `IrigTimeSource`, `DateFormat`, `SecHdrTimeFormat` | Decoded CSDW / packet-flag fields |
| `units` | `UnixSeconds`, `TaiSeconds`, `TaiUtcOffset`, `NanosDuration`, `SignedUnixSeconds`, `SignedNanos`, `SignedRtcTicks` | `#[repr(transparent)]` newtypes that prevent unit and epoch mix-ups |
| `version` | `Irig106Version` | Separate setup-record RCCVER and packet-header data type version mappings |
| `error` | `TypesError` | `BufferTooShort`, `OutOfRange` |

Interpretation of these values (e.g., Chapter 4 binary time → time of day,
RTC → absolute time correlation, leap-second tables) lives in
[`irig106-time`](https://github.com/TelemetryWorks/irig106-time).

## Learning the API

Start with the [walkthrough and consumer map](https://github.com/TelemetryWorks/irig106-types/blob/main/docs/GUIDE.md), then the
[API reference](https://docs.rs/irig106-types). Types owns shared plain
values; framing/parsing, I/O, payload decoding, validation policy, TMATS
assembly and time correlation belong to consumers. The guide distinguishes
current use from intended ecosystem roles and explains raw-value, serde,
edition, wrap and epoch caveats.

## Example

```rust
use irig106_types::{NanosDuration, Rtc, TaiSeconds, TaiUtcOffset};

let start = Rtc::from_le_bytes([0x80, 0x96, 0x98, 0x00, 0x00, 0x00]);
let end = Rtc::from_raw(start.as_raw() + 5_000_000);
assert_eq!(start.elapsed_nanos(end), NanosDuration::from_millis(500).unwrap().get());

let utc = TaiSeconds::new(1_735_689_637).to_unix(TaiUtcOffset::new(37)).unwrap();
assert_eq!(utc.get(), 1_735_689_600); // 2025-01-01T00:00:00Z
```

## Packet header facts

`PacketFacts` carries channel, raw data type/version, sequence, flags, byte
offset, existing `Rtc`, and declared packet/DATA lengths. It owns no payload
or heap storage; pass `&PacketFacts` plus a separate borrowed `&[u8]`. Raw
observations are retained even for inconsistent lengths/flags. Computed views
name 0x01/0x11/0x12 and expose header flag bits/checksum width without validation,
recording-edition inference or TMATS/time policy. Other data types remain raw;
an absent named view does not mean the standard reserves a code.

`PacketFacts::new_v1` requires all nine observations explicitly. That versioned
signature is frozen: future observations must be explicitly optional/absent for
V1 callers, with a later constructor to supply them. There is no `Default`.
Both new types are non-exhaustive, support optional serde, and keep `no_std`
without `alloc` or new required dependencies. Serde adds no validation, including
of the existing `Rtc` domain. The size budget is <=32 bytes, checked by native
x86_64/aarch64 tests and a wasm32 compile-time layout test; no stable ABI is promised.

Core production/orchestrator/TMATS integrations remain planned. See the
[contract and constructor evolution](https://github.com/TelemetryWorks/irig106-types/blob/main/docs/PACKET-FACTS.md)
and [verification/adoption record](https://github.com/TelemetryWorks/irig106-types/blob/main/docs/PACKET-FACTS-VERIFICATION.md).
PacketFacts is added in 0.2.0; published 0.1.0 does not contain it. Existing
0.1.0 APIs and feature choices remain compatible. See the
[migration notes](https://github.com/TelemetryWorks/irig106-types/blob/v0.2.0/docs/MIGRATING-0.2.md).
The owner coordinates publication in the order types 0.2 → core 0.3 → tmats 0.1.

## Signed quantities and checked conversions

`SignedNanos(i128)` is a duration with no epoch; `SignedRtcTicks(i128)` is an
unwrapped displacement at 100 ns/tick. Their `new`/`get` methods match the
shapes needed by `irig106-time`. `SignedRtcTicks::to_nanos` uses checked
multiplication and returns `Option<SignedNanos>`. `SignedNanos::to_unsigned`
rejects negative values or values above `u64::MAX`; `magnitude` explicitly
removes the sign, also returning `None` if the magnitude cannot fit.

`SignedUnixSeconds(i128)` represents dates before and after the Unix epoch.
For example, 1900-01-01 has offset -2,208,988,800 seconds; 1958-01-01 has
offset -378,691,200 seconds. Those are Gregorian Unix offsets, not TAI/UTC
conversions. `TaiSeconds` uses the **1970 PTP TAI epoch**, not 1958.
`TaiSeconds::to_signed_unix(offset)` subtracts the caller's signed offset
exactly as integer arithmetic after widening to `i128`. Historical conversion
through either `to_signed_unix` or `to_unix` is exact only with the correct
whole-second TAI − UTC offset, as used from **1972-01-01 onward**. Before
1972 the offset was fractional and cannot be represented by the caller's
whole-second `TaiUtcOffset`. Neither method validates historical offsets;
`Some` from `to_unix` confirms range only. Signed Unix representation of
pre-1970 dates does not remove this historical conversion limitation.
See the [IERS TAI/UTC history](https://hpiers.obspm.fr/iers/bul/bulc/UTC-TAI.history).

`TaiSeconds::to_unix` returns `Option<UnixSeconds>` rather than saturating.
Likewise, `NanosDuration::from_secs`, `from_millis`, and `from_micros` return
`Option<NanosDuration>` on scaled overflow. `UnixSeconds::to_signed` and
`NanosDuration::to_signed` widen exactly; `SignedUnixSeconds::to_unsigned`
checks sign and range. Existing `NanosDuration::as_rtc_ticks` remains an
explicitly documented truncation to whole ticks, not an exact inverse.

```rust
use irig106_types::{SignedNanos, SignedRtcTicks, SignedUnixSeconds, TaiSeconds, TaiUtcOffset};

assert_eq!(SignedRtcTicks::new(-150_000).to_nanos(), Some(SignedNanos::new(-15_000_000)));
assert_eq!(SignedNanos::new(-1).to_unsigned(), None);
assert_eq!(SignedUnixSeconds::new(-1).to_unsigned(), None);
// Integer arithmetic/range examples only: 37 s is not a historical 1970 offset.
assert_eq!(TaiSeconds::new(36).to_unix(TaiUtcOffset::new(37)), None);
assert_eq!(TaiSeconds::new(36).to_signed_unix(TaiUtcOffset::new(37)).get(), -1);
```

For `irig106-time` adoption, advance its types dependency after review/merge,
replace the local `rtc::SignedNanos`/`SignedRtcTicks` definitions with shared
re-exports, replace tuple-constructor calls with `::new`, and map `None` to
its typed quantity-overflow error. Handle the
new `Option` results from unsigned constructors and `to_unix`; use signed
Unix seconds when a pre-1970 result is valid. Keep session/wrap selection,
calendar conversion, leap-second policy, and reporting in `irig106-time`.
The new wrappers are transparent, `no_std`, and support optional serde;
existing unsigned wrappers retain their representation and serde shape.

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| `std` | yes | `impl std::error::Error for TypesError` |
| `serde` | no | `Serialize`/`Deserialize` on all public value types, excluding `TypesError` (newtypes are `#[serde(transparent)]`) |

## Standard values and adoption

The baseline is IRIG 106-24R1 Chapter 11:

- ERTC counts **1 ns/tick** (§11.2.1.1 g, Figure 11-6); RTC remains 100 ns/tick.
- From 106-05 onward, Format 1 SRC `0x3`–`0xE` is reserved, never GPS.
  SRC `0x2` is `InternalFromRmm`: internal from the clock in the RMM.
- From 106-05 onward, FMT `0xF` is `TimeFormat::None`: **the payload is invalid**.
  The archived 106-04 full PDF (§10.6.3.3, Figure 10-15) instead defines
  EXT bit 0 (external time present), reserves bits 3–1, and reserves FMT
  `0x6`–`0xF`. Consumers must handle the edition before using these mappings.
- `IrigTimeSource::from_raw` decodes the eight ITS values in bits 15–12
  (§11.2.3.2 a, Figure 11-12). ITS applies only to IRIG-A/B/G and is defined
  from 106-17 onward; older editions reserve those bits. This raw mapping
  does not decide whether ITS applies to a recording.
- `Irig106Version::from_setup_record` maps the extracted RCCVER byte:
  `0x07`–`0x0E` name RCC 106-07 through RCC 106-22 (§11.2.7.2, Figure 11-34).
- `Irig106Version::from_data_type_version` uses the separate packet-header
  code list in §11.2.1.1 e: `0x01`–`0x0A` name RCC 106-04 through RCC 106-22.
  Table 11-4 separately gives each data type's current version.
  This describes a data type's layout, not the recording edition.
- Reserved/unrecognized version codes become `Unknown(raw)`. In particular,
  `0x0F` is unknown in both mappings; setup-record zero is also unknown.
  The 106-22 entries are unchanged through 106-24R1; neither mapping can
  distinguish 106-22, 106-23, 106-24, and 106-24R1 recordings.

Consumers must remove `TimeSource::Gps` matches, rename `InternalRtc` to
`InternalFromRmm` (including serde consumers), handle `TimeFormat::None`,
and use the version constructor appropriate to the field. `irig106-time`
retains CSDW parsing, reserved-bit validation (31–16 and 11–10; 31–12 before
ITS), payload validity enforcement, and edition-dependent EXT/SRC, FMT, and ITS
interpretation. 106-04 uses packet data type version `0x01` (Initial Release);
that header field was called Header Version in 106-04 §10.6.1.1.5.
See [standard evidence, API changes, and adoption steps](https://github.com/TelemetryWorks/irig106-types/blob/main/docs/STANDARD-VALUES-REVIEW.md).

**0.1.0 is the first real release**; 0.0.1 was a name placeholder.
The 0.2 release uses the organization-standard gate/build/attest/publish/release/verify
pipeline, with read-only PR dry runs and pre-approval provenance. Releases are
published only through GitHub Actions and crates.io Trusted Publishing (OIDC),
with owner approval through the `crates-io` environment. The publishing workflow is
[`.github/workflows/trusted-publishing.yml`](https://github.com/TelemetryWorks/irig106-types/blob/main/.github/workflows/trusted-publishing.yml).
Never store a registry token or publish locally.
See the [release procedure and historical 0.1.0 publication record](https://github.com/TelemetryWorks/irig106-types/blob/main/docs/RELEASING.md).

## Chapter 4 binary time layout

`Ch4BinaryTime::from_secondary_bytes` and `from_intra_packet_bytes` read
four little-endian 16-bit words in this order:
`[reserved, microseconds, low_order, high_order]` (106-24R1 Chapter 11
Figure 11-4, printed 11-10; IPTS selection per §11.2.1.1 g / §11.2.1.3 b).
The previous parser swapped the microsecond and high-order words.

Chapter 4 §4.7 and Figures 4-4/4-5 define a full 32-bit binary count,
`high_order × 65536 + low_order`, at 10 ms per tick; high-order units are
655.36 s. Low `0x8000` with high zero means 327.68 s, so the low word's top
bit must survive. In the 106-24R1 baseline, a conforming microsecond word
is 0–9999, with its two leading positions zero. The review record below
separates the inferred 106-04–106-09 packet order and older drawing differences.
These raw parsers check length and preserve fields;
reserved-bit/range validation and conversion remain with the consumer.

`irig106-time` must advance its dependency after review/merge, remove any
workaround for the old word order, and replace 17-bit/day-of-year or 15-bit
low-word interpretations with the full binary count. Update hand-written
secondary-header and IPTS fixtures; PCM stream word insertion (Chapter 4)
is distinct from this Chapter 11 byte layout. No public signatures changed.
See the [page-image evidence and failing-test record](https://github.com/TelemetryWorks/irig106-types/blob/main/docs/STANDARD-VALUES-REVIEW.md#chapter-4-binary-time-layout-t-10).

## Development checks

```sh
cargo test --all-features
cargo test --no-default-features
cargo test --features serde
cargo +1.85.0 check --no-default-features
cargo +1.85.0 check
cargo +1.85.0 check --features serde
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features
cargo build --target wasm32-unknown-unknown --no-default-features
cargo check --target wasm32-unknown-unknown --no-default-features --test packet_facts_layout
```
