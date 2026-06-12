# Research: sources/llvm-project/polly/test/CodeGen/MemAccess/generate-all.ll

## Purpose
Tests expression generation mode switches in Polly memory-access import/codegen using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `foo`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; signed remainder; unsigned remainder; zero extension; truncation.; metadata/intrinsics: alias-scope metadata; noalias metadata; alias.scope; noalias. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `foo` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: Polly code generation; default Polly pipeline without default opts. FileCheck prefixes: `ASTEXPR`, `ASTEXPR-NEXT`, `RUN`, `SCEV`, `SCEV-NEXT`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it sits on the JScop import/memory-access boundary, so it protects how Polly maps access relations back to LLVM addresses.

## Risks
division and remainder expressions can be misexpanded when signs, floors, or parameter ranges are mishandled; casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining; alias metadata/check generation can become unsound when base pointers or element types differ; imported access relations must match LLVM pointer types, alignments, and dimensions.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-codegen-generate-expressions=false -S < %s | FileCheck %s -check-prefix=SCEV`; `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-codegen-generate-expressions=true -S < %s | FileCheck %s -check-prefix=ASTEXPR`; check prefixes `ASTEXPR`, `ASTEXPR-NEXT`, `RUN`, `SCEV`, `SCEV-NEXT`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
