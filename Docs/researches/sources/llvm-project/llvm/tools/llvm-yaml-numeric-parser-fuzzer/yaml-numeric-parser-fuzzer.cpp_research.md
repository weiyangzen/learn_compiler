# Research: sources/llvm-project/llvm/tools/llvm-yaml-numeric-parser-fuzzer/yaml-numeric-parser-fuzzer.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-yaml-numeric-parser-fuzzer/yaml-numeric-parser-fuzzer.cpp`
Purpose: fuzzes `llvm::yaml::isNumeric` by checking it against a regex-based oracle.

Important symbols/configuration:
- `isNumericRegex` recognizes `.nan`, infinities, octal `0o`, hex `0x`, and decimal/float/exponent forms.
- `LLVMFuzzerTestOneInput` builds a string, removes NUL bytes with `llvm::erase(Input, 0)`, and traps if `yaml::isNumeric` disagrees with the regex oracle.

Dependencies/integration:
- Depends on `Regex` and `YAMLTraits`.
- Intended as a differential invariant test, not just a crash test.

Risks:
- The regex encodes only the formats visible here; if YAML numeric semantics intentionally differ, the fuzzer will flag false mismatches.
- `llvm::erase(Input, 0)` changes the input domain by excluding embedded NULs before comparison.

Study notes:
- This is a good example of fuzzing with a simple semantic oracle rather than pure robustness testing.
