# Research: sources/perfetto/test/sanitizers/sanitizers_unittest.cc

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/sanitizers/sanitizers_unittest.cc`
- Purpose: death tests verifying ASan/MSan/LSan/UBSan are actually active and catching representative faults.
- Important symbols/configuration: compile-time gates like `ADDRESS_SANITIZER`, `MEMORY_SANITIZER`, `LEAK_SANITIZER && NDEBUG`, `UNDEFINED_SANITIZER`; fallback `NoSanitizersConfigured` test prints a warning instead of failing.
- Dependencies/integration: pure gtest/gmock death tests plus libc/pthread; no Perfetto runtime coupling beyond namespace placement.
- Risks/study notes: regexes are sanitizer-output dependent, so toolchain wording changes can break tests. LSan is explicitly disabled in debug builds due to known behavior, which is a useful signal when interpreting missing coverage.
