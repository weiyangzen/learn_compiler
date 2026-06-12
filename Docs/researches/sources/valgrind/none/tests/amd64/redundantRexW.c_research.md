# Research: sources/valgrind/none/tests/amd64/redundantRexW.c

## Purpose
This test checks SSE instruction decoding when byte-encoded instructions contain irrelevant or redundant REX.W/REX prefixes. It targets real-world encodings where a bogus REX.W appears on SSE instructions that should ignore it.

## Important APIs/Data Structures
`UWord128` stores one aligned 128-bit value, `XMMRegs` stores all sixteen XMM registers, and `Mem` stores five vector memory slots. Pretty-printers display byte differences. `setup_regs_mem()`, `before_test()`, and `after_test()` create deterministic register/memory baselines and print XOR deltas after each encoded instruction.

## Control Flow
`main()` allocates aligned register and memory blocks, then runs a sequence of inline assembly cases. Each case loads all XMM registers from `regs`, sets a base register to point near `mem->dqw[2]`, emits raw instruction bytes with `.byte`, saves XMM registers back, and prints the memory/register differences labelled by decoded instruction text.

## Dependencies
The file uses `tests/malloc.h` for `memalign16`, standard C headers, amd64 XMM registers, and raw instruction-byte encodings.

## Integration Points
The amd64 makefile distributes stdout and stderr expectations for `redundantRexW` and builds it as a regular check program. The test is a decoder integration probe for Valgrind/VEX amd64 frontend behavior.

## Risks
Because instructions are emitted with `.byte`, comments and expected labels must stay synchronized with opcodes. Floating-point arithmetic cases may be sensitive to exact operand bytes, but the deterministic XOR-diff format makes intended effects visible. Aligned allocation is required before using aligned SSE forms.

## Test/Build Signals
Success is stable printed deltas after each labelled instruction. A decoder regression typically appears as an illegal-instruction error, wrong register deltas, or unexpected stderr.
