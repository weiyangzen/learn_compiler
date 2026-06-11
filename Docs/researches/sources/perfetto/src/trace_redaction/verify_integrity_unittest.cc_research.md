# Research: sources/perfetto/src/trace_redaction/verify_integrity_unittest.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/verify_integrity_unittest.cc`
- Purpose: unit tests the preflight validation rules for packet uid, ftrace structure, process tree/stats timestamps, and trace/buffer stats failure conditions.
- Coverage highlights: distinguishes valid system/trusted uids from invalid large uids, verifies mandatory CPU/pid/timestamp checks, and tests both boolean and numeric “failure count” style trace stats fields.
- Integration role: serves as executable specification for which malformed packets should abort redaction.
- Risks/study notes: one test named `ValidPacketFtraceBundleHasNoLostEvents` still expects failure because the bundle lacks required CPU, illustrating that test names may capture only one dimension of validity.
