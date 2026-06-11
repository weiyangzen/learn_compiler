# Research: sources/llvm-project/llvm/test/MC/X86/avx-32-att.s

Source group: `group-006965-94fb23d82bd4`
Grouped report: `Docs/researches/groups/group-006965-94fb23d82bd4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-32-att.s`

Purpose: exhaustive MC-layer regression test for 32-bit X86 AVX-family instruction encoding in AT&T syntax. It verifies that `llvm-mc -triple i386-unknown-unknown --show-encoding` prints both the normalized mnemonic and the exact byte encoding expected by `FileCheck`.

Important symbols/configuration: the only “logic” is in `// RUN:` and `// CHECK:` directives plus the assembly corpus. Coverage spans scalar/vector FP ops, logic ops, shuffles, compares, moves, converts, packed integer arithmetic, SSE4.1/4.2-style VEX forms, AES/PCLMUL, broadcasts, inserts/extracts, mask moves, gather-adjacent AVX forms, and 128/256-bit `xmm`/`ymm` encodings. It explicitly tests alias normalization (`vcvtsi2ss` vs `vcvtsi2ssl`, `vpcmpestrm`/`vpcmpestrml`), immediate handling (`$0x81`, `$-128`, `$255`), and both 2-byte (`0xc5`) and 3-byte (`0xc4`) VEX encodings.

Dependencies: relies on LLVM’s X86 MC assembler/parser, AT&T operand-order rules, VEX encoder selection, and FileCheck’s exact-string matching. The file is tightly coupled to instruction definitions and operand-printing behavior in the X86 backend.

Integration role: this is a backend conformance fence. If instruction tables, mnemonic aliases, operand canonicalization, or VEX-prefix selection change, this file should catch regressions before they affect assembler users or downstream binary tooling that depends on exact encodings.

Risks: the file is very large and repetitive, so local failures can be hard to isolate. Exact textual checks make it brittle to intentional pretty-printing changes. Because it is example-driven, gaps can still exist for unlisted operands/addressing forms even with broad opcode coverage.

Study notes: useful patterns include how opcode maps differ by element type (`ps/pd/ss/sd`), how memory operands change ModRM/SIB/displacement bytes, how compare predicates map to the final immediate byte, and where 3-byte VEX is required for newer extensions or non-default register/prefix combinations. The tail tests around sign extension vs raw 8-bit immediates are specifically guarding assembler semantics, not just encoding bytes.
