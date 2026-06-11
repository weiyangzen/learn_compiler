# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-load-readadv.s

Source group: `group-007015-61245603e898`
Grouped report: `Docs/researches/groups/group-007015-61245603e898_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-load-readadv.s`
Purpose: broad latency characterization test for Cortex-A55 load address-read advance, covering many AArch64 load addressing modes and data widths.

Important symbols/configuration:
- `RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=cortex-a55 -timeline -timeline-max-iterations=1 -timeline-max-cycles=1000`.
- Sequence pattern is repeated `add x2, x3, #1` followed by a load using `x2`, so the test measures how quickly the load can consume a freshly produced address.
- Covers:
  - scalar/vector `ldr` and `ldur`
  - post-index / pre-index / unsigned-offset addressing
  - register-offset forms like `[x2, x2, lsl #3]` and `[x2, w0, sxtw]`
  - pair loads `ldnp`, `ldp`, `ldpsw`
- Checks distinguish uop counts and latency differences:
  - simple loads mostly `1` uop, latency `3`
  - indexed loads latency `4`
  - pair loads `2` or `3` uops with latencies `4` to `6`
  - writeback forms add uops relative to non-writeback forms

Dependencies:
- Depends on A55 load/store itinerary/resource definitions in `llvm-mca`.
- Uses `FileCheck` to pin instruction tables, resource pressure, and a very long timeline.
- Generated check comments indicate maintenance via `update_mca_test_checks.py`.

Integration role:
- Acts as a coverage-heavy conformance test for the backend’s modeled load-address operand readiness and load-unit pressure (`CortexA55UnitLd`).
- Ensures addressing-mode-specific decomposition into uops is stable across scalar, sign/zero-extending, vector, and paired loads.

Risks:
- Very brittle: massive output snapshot means minor formatting or model-tuning changes create large diffs.
- Duplicate-looking entries (`ldnp s0, s1, [x2, #16]` appears twice) make manual review harder.
- Since only visible source is test data, it validates modeled behavior, not hardware truth directly.

Study notes:
- The resource summary is the main high-level takeaway: address-generation `add`s consume ALUs, all loads consume load unit pressure, and pair `q` loads are notably heavier.
- Useful reference file for comparing cost of writeback vs non-writeback forms and indexed vs immediate-offset forms on A55.
