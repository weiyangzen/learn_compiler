# Research: sources/nasm/travis/test/apx.asm

## Purpose
This broad APX fixture validates many non-conditional APX encodings and APX promotions of existing scalar instructions in 64-bit mode. It covers arithmetic, bit manipulation, system, AMX tile, setcc, stack-pair, and register-extension cases.

## Important APIs/Data Structures
The `%macro testcase 2` macro provides source/reference expansion. The instruction matrix includes `aadd`, `aand`, `aor`, `axor`, `adcx`, `adox`, BMI-style operations (`andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, `bzhi`, `pdep`, `pext`), integer operations (`inc`, `dec`, `mul`, `imul`, `div`, `idiv`, `neg`, `not`), system or memory instructions (`enqcmd`, `invept`, `invpcid`, `movdir64b`, `movdiri`, `rdmsr`, `wrmsrns`), AMX tile loads/stores, `jmpabs`, `setcc`, and `push2`/`pop2` forms.

## Control Flow
The fixture proceeds by instruction section. Each section compares legacy or VEX control encodings with explicit or implicit APX encodings through `{evex}`, `{nf}`, `{zu}`, NDD operands, EGPRs such as `r25`, and REX2 byte prefixes.

## Dependencies
The file depends on NASM macro processing, `bits 64`, APX parser support, REX2 and EVEX encoding paths, EGPR names, APX modifiers, and precise operand-width inference. There are no includes.

## Integration Points
`apx.json` registers this as the top-level `apx` binary fixture. It is an integration catch-all for APX instruction-table coverage that does not belong to the more focused conditional or shift fixtures.

## Risks
Because the file spans many instruction families, failures can be hard to localize without checking the section around the mismatched offset. The most fragile areas are APX modifiers (`nf`, `zu`, `evex`), instructions with both legacy and APX encodings, and cases where extended registers force a different prefix family.

## Test/Build Signals
The pass signal is source/reference binary equality with `-O0`. Parser diagnostics indicate unsupported syntax; byte mismatches indicate stale expectations or APX encoding regressions.
