# Research: sources/systemtap/java/HelperSDT.c

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/java/HelperSDT.c`
**Purpose:** JNI bridge that emits USDT/SystemTap probes from Java/Byteman helper calls. **Important symbols:** `get_java_string`, `get_java_tostring`, `determine_java_type`, `alloc_sargs`, `free_sargs`, then a large family of `Java_org_systemtap_byteman_helper_HelperSDT_METHOD_*` entry points for legacy, 3.1-stringified, and backtrace ABIs. **Dependencies/integration:** Uses JNI, `sys/sdt.h` probe macros (`STAP_PROBE1`..`STAP_PROBE11`), and the Java helper class naming contract; the old ABI mixes numeric extraction from boxed Java types with string fallback, while the 3.1 ABI stringifies everything. **Risks/study notes:** Wrapper-type detection relies on probing `value` fields and clearing JNI exceptions repeatedly; old-ABI float/double values are numerically cast to `int64_t`, not bit-cast; nulls become the literal string `"(null)"`; this file is ABI-sensitive and should be read together with `HelperSDT.java.in` and `stapbm.in`.
