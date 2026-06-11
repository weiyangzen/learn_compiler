# Research: sources/systemtap/runtime/linux/copy.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/copy.c`
Purpose: implements non-sleeping user-memory copy helpers for the runtime. Key symbols/deps: `_stp_strncpy_from_user()` delegates to `_stp_deref_string_nofault`; `_stp_copy_from_user()` uses `pagefault_disable()`, `stp_user_access_begin/end()`, `lookup_bad_addr()`, and `__copy_from_user_inatomic()`. Integration/risk/study: foundational for safe probe-time user reads; note the guarantee that destination is not modified on failure and that access is strictly nofault/non-blocking.
