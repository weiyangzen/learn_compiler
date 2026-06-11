# Research: sources/systemtap/testsuite/systemtap.base/sdt_asm.S

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/sdt_asm.S`
- Purpose/integration: hand-written x86/x86_64 SDT probe fixture; `main` emits `STAP_PROBE{1,2,3,4}` over stack slots and register subparts so the tests can validate operand encoding, register naming, and ABI-specific argument extraction.
- Key points/risks/study: `SAVE_SP`/`RESTORE_SP` preserve the frame while temporarily clobbering `%esp/%rsp`; architecture guards are the whole configuration surface; it depends on `sys/sdt.h`; probe arguments intentionally use byte/word/dword/qword register aliases and odd stack expressions, so this is highly assembler- and ABI-sensitive.
