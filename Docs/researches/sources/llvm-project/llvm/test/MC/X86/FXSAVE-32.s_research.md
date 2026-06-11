# Research: sources/llvm-project/llvm/test/MC/X86/FXSAVE-32.s

Source group: `group-006953-8ca9a201aa5f`
Grouped report: `Docs/researches/groups/group-006953-8ca9a201aa5f_research.md`

## `sources/llvm-project/llvm/test/MC/X86/FXSAVE-32.s`
Purpose: verifies 32-bit MC encodings for `fxsave` and `fxrstor`.

Important symbols/configuration: `-triple i386-unknown-unknown`. The file covers both mnemonics with indexed addressing, base-only addressing, absolute disp32 memory operands, and simple base/index forms. Encodings differ mainly in the ModRM reg field: `fxsave` uses `/0`, `fxrstor` uses `/1`.

Dependencies: LLVM X86 MC encoding for legacy `0F AE /r` forms plus `FileCheck`.

Integration role: regression coverage for state-save/state-restore instruction encoding in 32-bit mode, relevant to assemblers, debuggers, low-level runtimes, and ABI-sensitive tooling that emits or inspects floating-point/SSE context management instructions.

Risks: coverage is intentionally narrow to addressing/encoding shape; it does not exercise privilege/runtime behavior. Absolute-address tests are important because they pin 32-bit non-RIP-relative memory syntax.

Study notes: compare paired `fxsave`/`fxrstor` lines with identical operands to isolate the ModRM opcode-extension change. The `485498096` and `-485498096` style literals are there to lock down full disp32 emission, not semantics.
