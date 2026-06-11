# Research: sources/llvm-project/llvm/utils/TableGen/Common/PredicateExpander.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/PredicateExpander.cpp`
- Purpose: turns declarative TableGen predicate/statement records into C++ source expressions and function bodies for MC or MachineInstr contexts.
- Important symbols/configuration: `PredicateExpander` supports expansion of immediate/register/opcode checks, boolean composition, TII calls, MC-only fallbacks, and statement forms like return statements and opcode switches; `STIPredicateExpander` builds full STI predicate methods with declarations/definitions, delegation, opcode grouping, and optional opcode-mask updates.
- Dependencies: `PredicateExpander.h`, schedule predicate structures (`STIPredicateFunction`, `OpcodeGroup`, `PredicateInfo`), `Record`, and raw stream utilities.
- Integration role: shared codegen utility for backends that need to emit target instruction predicates from TableGen record trees rather than hardcode them manually.
- Risks: everything is string-emitted C++, so schema mismatches or unsupported record subclasses end in `llvm_unreachable` or fatal errors. Negation state is mutable and must be carefully flipped/restored across recursive expansion. MC expansion intentionally degrades some predicates to `false`.
- Study notes: the core pattern is record-subclass dispatch in `expandPredicate`; `STIPredicateExpander` layers control-flow generation around that expression emitter.
