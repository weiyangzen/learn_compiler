# Research: sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-64-att.s

Source group: `group-006973-211f99829ee4`
Grouped report: `Docs/researches/groups/group-006973-211f99829ee4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-64-att.s`
Purpose: 64-bit AT&T-syntax counterpart to the previous file, validating the same AVX10.2 truncate-convert instruction families under `llvm-mc -triple x86_64`.

Important symbols/configuration: this file adds 64-bit destination/register cases such as `%r9` alongside `%ecx`, and 64-bit addressing forms including `%rip`-relative memory. It covers the same EVEX controls: `{sae}`, `{%k7}`, `{z}`, and broadcasts. AT&T syntax introduces some memory-form disambiguation mnemonics visible only here, such as `vcvttpd2dqsx`, `vcvttpd2dqsy`, `vcvttpd2udqsx`, `vcvttpd2udqsy`, which appear to distinguish memory-width variants during parsing/printing.

Dependencies/integration role: exercises the X86 AT&T parser/printer, EVEX encoder, register-extension handling, and operand-size selection logic. It complements the Intel-syntax tests by ensuring syntax frontends converge to the same encodings.

Risks: AT&T-only mnemonic variants make this file more parser-sensitive than the Intel version. The broad coverage is valuable, but there are no adjacent negative tests proving malformed AT&T spellings are rejected here. Because exact assembly text is checked, benign printer spelling changes could force large updates.

Study notes: compare this file against the Intel one as a syntax/operand-order map. `%rip` broadcast cases and `%r9` destinations are the main 64-bit additions. Signed/unsigned opcode split and EVEX control-bit patterns remain consistent across syntaxes.
