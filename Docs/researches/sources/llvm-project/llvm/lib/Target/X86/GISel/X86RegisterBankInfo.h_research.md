# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86RegisterBankInfo.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86RegisterBankInfo.h`
- Purpose: declares the X86-specific `RegisterBankInfo` layer and the generated base wrapper `X86GenRegisterBankInfo`.
- Important symbols: generated bank declarations via `X86GenRegisterBank.inc`; static partial/value mapping tables; private helpers for same-operand mapping, operand-bank tracking, and FP-only/FP-def inference; `MaxFPRSearchDepth` hardcoded to 2.
- Public API: constructor, `getInstrAlternativeMappings`, `applyMappingImpl`, and `getInstrMapping`.
- Integration role: this is the interface GlobalISel bank-select uses to ask “how should this generic MI be banked?” and “how do I materialize the chosen mapping?”.
- Risks/study notes: comments indicate the class should eventually be TableGen-generated; as written, handwritten policy and generated tables must stay aligned manually.
