# Research: sources/lttng-tools/src/common/uuid.hpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/uuid.hpp`
- Purpose: UUID type definition, string-format macros, and public declarations.
- Important symbols/configuration: `lttng_uuid` as `std::array<uint8_t, 16>`, length/version constants, `LTTNG_UUID_FMT`, `LTTNG_UUID_FMT_VALUES`, and `LTTNG_UUID_SCAN_VALUES`.
- Dependencies: only standard integer/string/array support plus local macros.
- Integration role: shared ABI-friendly UUID contract used by C and C++ code.
- Risks: macro-based scanf/printf formatting is convenient but fragile if reused incorrectly; `lttng_uuid_is_equal()` is declared here but not implemented in the provided subset, so its definition lives elsewhere.
- Study notes: this header is the authoritative binary/text layout reference for UUID handling in the repo subset.
