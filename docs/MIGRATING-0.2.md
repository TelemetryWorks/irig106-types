# Migrating from published 0.1.0 to 0.2.0

0.2.0 adds PacketFacts and documentation/qualification; existing published
0.1.0 APIs and values remain unchanged. The release order is **types 0.2 →
core 0.3 → tmats 0.1**. Each release needs its own owner approval: merging this
candidate authorizes neither a tag nor publication. Consumers must wait for
owner publication/registry verification before selecting the registry version.

## Existing callers

Update the types dependency to `irig106-types = "0.2"` (preserving your existing
feature choices) once the version is available. A `"0.1"` requirement does not
select 0.2; during 0.x, Cargo's compatibility ranges stop at the next minor.
Use `"=0.2.0"` instead if the consumer follows an exact-pin policy. Update the
consumer lockfile in its own reviewed PR; this repository changes no consumer.
Do not change its features or add a core/TMATS dependency to name shared values.

Keep the consumer graph coherent: types 0.1 and 0.2 can coexist in a Cargo graph,
but their `Rtc` and other Rust type identities are distinct even when their APIs
match. If an older core still re-exports types 0.1 values, those are not the
0.2 values a direct dependency names. Follow the owner-ordered core/TMATS
adoption, inspect `cargo tree -d`, and review the resolved types versions rather
than treating a version bump as an implicit cross-version conversion.

`Rtc`, `Ertc`, existing time words/enums, version mappings, signed/unsigned
quantities and error signatures retain their 0.1.0 behavior. Edition 2024,
MSRV 1.85, `no_std`/no `alloc`, default `std`, optional `serde`, and no required
dependencies are unchanged. The older git-prototype corrections listed under
CHANGELOG 0.1.0 were already in the published baseline; they are not new 0.2
breaking changes. This applies especially to checked TAI/Unix conversions,
ERTC's 1 ns tick and Chapter 4 word order.

## Adopt shared facts deliberately

Import `irig106_types::{PacketFacts, KnownDataType}`. `PacketFacts::new_v1`
requires, in this frozen order:

```text
byte_offset: u64, rtc: Rtc, packet_length: u32, data_length: u32,
channel_id: u16, data_type: u8, data_type_version: u8, sequence: u8, flags: u8
```

Core's adapter supplies observed values from `Packet::offset` and the existing
header getters; that adapter is consumer work, not part of this crate. Pass
`&PacketFacts` plus a separate borrowed DATA slice to selected consumers. Keep
the borrow within buffer lifetime, detect partial capture, and supply trust,
stream/session identity, gap/interruption evidence and edition context separately.
Types neither parses whole packets nor owns payload/CSDW storage.

The raw `data_type()` getter remains authoritative. The named view initially
covers only 0x01/0x11/0x12: `None` includes valid codes not named by this API.
Use wildcard matches with both non-exhaustive types. Do not interpret an enum
cast as a wire byte, derive the recording edition from the header version,
or treat a named code as a trusted time marker. Flag views only extract bits
and checksum width; they do not repair contradictory observations or verify data.

The constructor will not gain parameters. Future optional observations must
represent absence for V1 callers. Only two bytes of size headroom remain;
a larger extension needs a V2 type or owner-approved target relaxation. See
[the full evolution contract](PACKET-FACTS.md#constructor-evolution-implementation-decision-2026-11-23).

With serde, all nine current fields are required. Unknown fields in named-field
self-describing formats are ignored and lost on re-serialization; future
optional fields must carry field-level `#[serde(default)]`. Preserve original
serialized evidence separately if needed. Binary/positional formats need
separate versioning and compatibility tests. Deserialization is not validation,
including the existing out-of-domain RTC caveat.

## Adoption and release boundaries

Core 0.3 and TMATS 0.1 adopt the shared facts through their own reviewed releases
after types 0.2 is served and verified. The orchestrator preserves physical
input order and routes once per packet, with the documented initial-ordering
observations and header-only time-marker notifications. TMATS owns INT-011/045
joining and closure; time owns clock interpretation. The 32-byte value does not
make the current reader allocation-free or establish integration performance.
See [the guide](GUIDE.md#7-pass-header-facts-and-borrow-data-separately) and
[the implementation evidence](PACKET-FACTS-VERIFICATION.md).

Semver comparison, package inventory/dry run and exact-head CI evidence are
recorded in the release-candidate PR. Automated API checks supplement, rather
than replace, independent review and semantic/serde compatibility assessment.
