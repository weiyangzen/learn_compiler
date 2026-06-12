# Research: sources/valgrind/none/tests/amd64/fb_test_amd64.h

## Purpose

This header is a macro template used by `fb_test_amd64.c` to generate arithmetic and logical instruction tests for different operand widths. It is intentionally included multiple times with different `OP`, `OP1`, `OP_CC`, and `NSH` macro settings.

## Important APIs/Data Structures

- Name-generation macros: `exec_op`, `exec_opq`, `exec_opl`, `exec_opw`, and `exec_opb`.
- Execution macros: `EXECOP2` for two-operand instructions and `EXECOP1` for unary instructions.
- Generated functions: `exec_<OP>q/l/w/b()` and `test_<OP>()`.
- Macro-controlled behavior:
  - `OP` supplies the instruction mnemonic.
  - `OP1` selects unary instruction generation.
  - `NSH` suppresses word and byte forms for instructions that do not support them in this harness.
  - `OP_CC` allows carry/overflow dependent instructions to receive varied incoming flags.
- Uses `CC_MASK`, `CC_*`, `int64`, `xxprintf`, `stringify`, and `glue` from the including file.

## Control Flow

For each instruction instantiation, generated `exec_*` helpers set incoming flags with `pushq`/`popfq`, execute the instruction at a specific width, read flags with `pushfq`/`popq`, mask the condition codes, and feed the result to `xxprintf`. The generated `exec_op()` loops over all combinations of six input condition-code bits and invokes each width helper. `test_<OP>()` calls `exec_op()` over a curated set of edge-case operands plus, when `TEST_INTEGER_VERBOSE` is enabled, a Cartesian product of 57 boundary-heavy values.

## Dependencies

- Not standalone; it must be included from a C file that defines the macro and type environment.
- Requires GNU inline assembly and amd64 register constraints.
- Depends on `xxprintf` for output capture and on `CC_MASK` for flag filtering.

## Integration Points

- Main integration point is repeated inclusion from `fb_test_amd64.c` for `add`, `sub`, `xor`, `and`, `or`, `cmp`, `adc`, `sbb`, `adcx`, `adox`, `inc`, `dec`, `neg`, and `not`.
- Generated output contributes to the parent harness MD5 digest.
- The final `#undef` section clears instruction-control macros so the including file can safely instantiate the next instruction.

## Risks

- Macro templates are sensitive to include order and macro leakage from previous instantiations.
- Inline assembly constraints differ by width; changing them can alter register allocation or instruction encoding.
- The exhaustive flag-combination loop produces substantial output volume before hashing.
- Undefined or irrelevant flags must be masked consistently, or harmless CPU differences can alter the digest.

## Test/Build Signals

- Build signal: this header has no independent build target; success is measured through `fb_test_amd64.c` compiling after repeated inclusion.
- Runtime signal: generated functions contribute deterministic `xxprintf` records for each instruction, operand width, input flag set, and operand pair.
- Failure signal: compile errors usually indicate missing macro definitions, invalid instruction-width combinations, or leaked macro state.
