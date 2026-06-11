# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bit-manipu.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bit-manipu.s`
Covers bit-manipulation, count, byte-pick, reverse, and bitfield insert/pick instructions. Shared forms include `ext.w.*`, `clo/clz/cto/ctz`, `bytepick.w`, `revb`, `bitrev`, `bstrins/pick.w`, `maskeqz/masknez`; LA64 adds 64-bit forms like `clo.d`, `revb.d`, `bstrpick.d`. Risk is hidden operand constraints around bitfield bounds; study shared vs LA64-only sections.
