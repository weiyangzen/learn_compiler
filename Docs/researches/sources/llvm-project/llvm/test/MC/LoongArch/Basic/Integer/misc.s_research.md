# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/misc.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/misc.s`
Miscellaneous LoongArch instruction test covering traps, time reads, `cpucfg`, `ud`, and LA64-only `asrtle.d`, `asrtgt.d`, `rdtime.d`. Important subtlety: on LA64 the encoding printed as `ud 0` disassembles as `amswap.w $zero, $ra, $zero`, so the file checks both assembler spelling and object decoding behavior. Risk is that aliasing/disassembly canonicalization can be surprising; this is the main study note.
