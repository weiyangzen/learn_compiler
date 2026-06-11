# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-application-abi.hpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-application-abi.hpp`
Purpose: tiny type wrapper for app bitness/ABI classification used in UST orchestrator maps and formatting.

Important symbols/configuration: `enum class application_abi : uint8_t { ABI_32 = 32, ABI_64 = 64 }` and its `fmt::formatter` mapping to `"32-bit"` / `"64-bit"` / `"unknown"`.

Dependencies/integration: used by orchestrator per-UID/per-PID map keys and logging, instead of passing naked integers.

Risks: minimal; only implicit risk is that anything outside 32/64 formats as `"unknown"`, so unexpected values won’t hard-fail.

Study notes: this file matters mainly because orchestrator keys and consumer grouping distinguish 32-bit and 64-bit apps even when UID/session match.
