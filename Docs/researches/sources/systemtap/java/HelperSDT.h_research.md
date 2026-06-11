# Research: sources/systemtap/java/HelperSDT.h

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/java/HelperSDT.h`
**Purpose:** Machine-generated JNI header declaring the native entry points expected by Java. **Important symbols:** JNIEXPORT prototypes for `METHOD_STAP_PROBE0..10`, backtrace hooks, and include guards for `org_systemtap_byteman_helper_HelperSDT`. **Dependencies/integration:** Must match the Java class’ native declarations and the C implementation exactly for symbol resolution. **Risks/study notes:** The backtrace prototypes shown here (`Method_1STAP_1BT`, `STAP_1BT_1DELETE`) do not textually match the C implementation’s exported names, so header/implementation drift is worth checking closely before treating this header as authoritative.
