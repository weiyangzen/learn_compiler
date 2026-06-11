# Research: sources/llvm-project/llvm/test/MC/Mips/macro-dremu.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-dremu.s`
- Purpose: MC regression test for `dremu` macro expansion on MIPS64, especially divide-by-zero handling and immediate materialization.
- Key config: runs `llvm-mc` with `-mcpu=mips64`; compares `-mattr=+use-tcc-in-div` vs default. `CHECK-NOTRAP` expects `bne`/`break 7`; `CHECK-TRAP` expects `teq ..., 7`.
- Important symbols: implicit temp labels `.Ltmp0/.Ltmp1`, scratch `$1`, result via `mfhi`.
- Integration role: validates assembler macro lowering choices for 2-operand and 3-operand forms, zero/one constants, large immediates, and `$0` destinations.
- Risks/study notes: trap mode only changes zero-divisor guard, not quotient/remainder sequence; constants `1` optimize to zero remainder via `or`; `$0` destination still emits divide in some forms, so tests ensure side-effect preservation.
