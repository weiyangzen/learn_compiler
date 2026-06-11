# Research: sources/llvm-project/llvm/unittests/DebugInfo/GSYM/GSYMTest.cpp

Source group: `group-007239-4c435fb02d38`
Grouped report: `Docs/researches/groups/group-007239-4c435fb02d38_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/GSYM/GSYMTest.cpp`

Purpose: comprehensive GoogleTest coverage for LLVM GSYM encoding/decoding, reader/creator behavior, and DWARF-to-GSYM transformation. The file is effectively a spec for GSYM binary invariants, error handling, duplicate-range merge policy, segmented output, and V1/V2 format compatibility.

Important symbols and configuration:
- `checkError(...)`: central helper asserting exact `llvm::Error` payload strings; many tests are string-stability checks, not just failure checks.
- Data model coverage:
  - `FileEntry`, `LineEntry`, `LineTable`
  - `AddressRange`, `AddressRanges`
  - `InlineInfo`
  - `FunctionInfo`
  - `CallSiteInfo`, `CallSiteInfoCollection`
  - `MergedFunctionsInfo`
  - `StringTable`
  - `Header` and `HeaderV2`
- Serialization helpers under test:
  - `FileWriter`, `GsymDataExtractor`
  - `encodeRange/decodeRange`, `encodeRanges/decodeRanges`
- Format/version split:
  - `GsymCreatorV1` / `GsymReaderV1`
  - `GsymCreatorV2` / `GsymReaderV2`
  - V1 expectations: smaller/fixed offsets, UUID-size enforcement in header
  - V2 expectations: 8-byte string offsets, fixed larger address-info/string offsets, string-table encoding field
- DWARF synthesis uses `llvm/ObjectYAML/DWARFEmitter.h` + YAML fragments to build synthetic `DWARFContext` instances for transformer tests.

Dependencies:
- LLVM ADT/support/error stack, DWARF parser/printer, GSYM implementation headers, and ObjectYAML DWARF emitter.
- `gtest` and `gmock` for assertions and `ElementsAre`.
- Tests depend heavily on endianness control, exact byte layout, and `DWARFContext::create(...)`.

Integration role:
- Verifies the full pipeline:
  - construct/merge `FunctionInfo` in creators
  - finalize creator state
  - encode GSYM binary
  - reopen via `GsymReader`
  - symbol/line/inline lookup via `lookup()` and `getFunctionInfo()`
  - transform synthetic DWARF into GSYM via `DwarfTransformer`
- Establishes merge precedence rules for duplicate ranges:
  - richer debug info beats poorer info
  - mangled names may replace shorter unmangled names when they clearly refer to the same function
  - call-site metadata must survive duplicate-range consolidation
- Validates segmented GSYM generation with `createSegment(...)` and parity between full-file and segmented lookup behavior.

Key behaviors covered:
- Validation and equality/ordering semantics for `FileEntry`, `FunctionInfo`, `LineEntry`, `LineTable`, `InlineInfo`.
- Encode/decode round-trips across little/big/native endianness.
- Robust decode/encode diagnostics for truncated streams, invalid enum values, bad name offsets, invalid UUID/header fields, invalid line/inline tables.
- Address offset sizing rules for V1/V2 creators.
- Reader lookup correctness at edges, gaps, overlaps, and duplicate start addresses.
- Lookup stack construction for inline frames and source locations.
- DWARF transformation edge cases:
  - `high_pc` as address vs offset
  - missing mangled names on methods
  - valid-text-range filtering
  - missing line tables with `DW_AT_decl_file/line` fallback
  - dead-stripped symbols
  - inline range containment pruning
  - empty inline info removal
  - empty linkage names
  - duplicate line-table addresses choosing the last effective row
  - invalid file indices in line entries / inline call sites / decl file attrs
  - Apple `DW_AT_GNU_dwo_id` case suppressing bogus DWO warnings
  - typedef self-cycle not crashing `DWARFTypePrinter`
- Late file section explicitly checks 8-byte `gsym_strp_t` survival beyond `UINT32_MAX`.

Risks and fragility:
- High coupling to exact error-message text; benign wording changes will break tests.
- Many tests synthesize byte offsets manually (`fixup32`, expected hex offsets), so layout changes in encoders/headers can cause broad churn.
- Test file is very large and mixes low-level codec tests with high-level DWARF integration tests, making maintenance/localization harder.
- Heavy duplication between V1 and V2 templates improves parity but increases update burden.
- Mostly positive-path and structural invariants; no visible stress/perf/concurrency coverage beyond passing `ThreadCount = 1`.

Study notes:
- Read this file as the best visible contract for GSYM semantics, especially ordering/merge rules in `FunctionInfo`.
- The DWARF YAML snippets are valuable minimal reproducers for transformer bugs.
- The segmented-output tests clarify how partial GSYM artifacts are expected to behave.
- The final large-offset tests show where V2’s 8-byte string offsets matter operationally: function names, inline names, call-site regexes, and merged-function records.
