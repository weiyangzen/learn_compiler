# Research: sources/systemtap/java/org/systemtap/byteman/helper/HelperSDT.java.in

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/java/org/systemtap/byteman/helper/HelperSDT.java.in`
**Purpose:** Java-side helper class exposing native probe methods and a convenience backtrace emitter. **Important symbols:** `STAP_BACKTRACE` captures a Java stack trace line-by-line and feeds `METHOD_STAP_BT`; native declarations cover legacy `METHOD_STAP_PROBE*`, 3.1 `METHOD_STAP31_PROBE*`, and `METHOD_BT_DELETE`; the static block loads `@pkglibexecdir@/libHelperSDT.so`. **Dependencies/integration:** This class is what Byteman rules call as `HELPER org.systemtap.byteman.helper.HelperSDT`, and configure must substitute `@pkglibexecdir@`. **Risks/study notes:** `System.load` uses an absolute configured path, so packaging/install layout matters; backtrace capture allocates a `Throwable`, `StringWriter`, and full split array on each call.
