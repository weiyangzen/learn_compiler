# Research: sources/llvm-project/llvm/test/MC/ARM/ra-auth-code.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ra-auth-code.s`
Positive unwind-data test for `.save {ra_auth_code}` combinations, emitted as `.ARM.exidx`/unwind opcodes visible through `llvm-readelf -u`. Important sequences are combinations with `r13` and `r11`, producing `pop ra_auth_code`, `pop {sp}`, and `pop {fp}` opcode orderings. This anchors how the assembler lowers the pseudo-register into unwind bytecode.
