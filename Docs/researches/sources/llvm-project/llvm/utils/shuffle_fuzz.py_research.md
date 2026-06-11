# Research: sources/llvm-project/llvm/utils/shuffle_fuzz.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/shuffle_fuzz.py`
- Purpose: generates LLVM IR fuzz tests for `shufflevector`, symbolically tracks expected lane mappings, and emits a `main` that traps if compiled code produces the wrong result.
- Key symbols/config: options constrain seed, shuffle-tree height, blends, vector bit-width, element type, and triple; `undef_prob` biases shuffle masks so deep trees still preserve enough defined lanes; emitted IR includes `@test`, `@test_wrapper`, error strings, and a checking `@main`.
- Dependencies / risks / study notes: no direct LLVM dependency at generation time beyond output format knowledge; intended to pipe into external compile/run workflows; the study value is the symbolic shuffle evaluation and the explicit bias math for undef-lane generation.
