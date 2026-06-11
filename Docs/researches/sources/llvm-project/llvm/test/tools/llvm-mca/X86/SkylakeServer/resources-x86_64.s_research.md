# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-x86_64.s

Source group: `group-007154-a144bd00c9c5`
Grouped report: `Docs/researches/groups/group-007154-a144bd00c9c5_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-x86_64.s`

- Purpose: broad-spectrum Skylake Server instruction-table regression for integer, bit-test, string, system, atomic/locked, rotate/shift, multiply/divide, sign/zero-extend, setcc, and miscellaneous x86-64 instructions. This is the main catch-all coverage file for scalar X86 scheduling behavior.
- Important visible configuration: the file systematically enumerates register, memory, immediate, and `lock`-prefixed forms under `-mtriple=x86_64-unknown-unknown`. The checks also lock mnemonic canonicalization, e.g. `cbw/cwde/cdqe` printing as `cbtw/cwtl/cltq`, and condition-code aliases such as `setnb` becoming `setae`.
- Dependencies/integration role: it ties together the assembler, llvm-mca’s SKX scheduler model, and FileCheck exact output for an enormous portion of the integer ISA surface. It is especially important for verifying that memory read-modify-write forms and locked operations keep their current uOp/resource accounting.
- Risks/study notes: this file is extremely brittle and noisy. Small scheduler or printer changes can invalidate hundreds of lines. Many privileged/string/exceptional instructions are modeled with placeholder-looking `100` latencies and `U` side effects, so the test is best read as “current llvm-mca contract” rather than architectural truth. The strongest study pattern is the consistent jump from simple register ALU ops to heavier memory/locked forms with added Port2/3 load pressure and Port4 store pressure.
