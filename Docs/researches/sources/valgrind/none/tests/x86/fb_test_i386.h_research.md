# Research: sources/valgrind/none/tests/x86/fb_test_i386.h

## Purpose
This header is a macro template used by `fb_test_i386.c` to generate tests for ordinary one-operand and two-operand integer instructions. It systematically checks results and condition-code outputs for byte, word, and long forms.

## Important APIs/Data Structures
The header expects macros such as `OP`, `OP1`, `OP_CC`, `CC_MASK`, `glue`, `stringify`, and `xxprintf` to be defined by the including file. It defines `exec_op`, `exec_opl`, `exec_opw`, `exec_opb`, and `test_OP` through token pasting. A local `val[NVALS]` table provides extra operand coverage when verbose testing is enabled.

## Control Flow
For each configured instruction, the generated `test_OP` calls `exec_op` over a hand-picked operand set and optionally over all pairs from `val`. `exec_op` iterates all combinations of selected input flags, then calls long, word, and byte execution helpers. The helpers seed EFLAGS, execute the target instruction through inline assembly, capture EFLAGS, and print masked results.

## Dependencies
This header is not standalone. It depends on the including translation unit for macro definitions, flag constants, and `xxprintf`. It also depends on GCC inline assembly, `push`/`popf`, `pushf`/`popl`, and x86 operand-size suffix syntax.

## Integration Points
It is included repeatedly by `fb_test_i386.c` with different `OP` definitions (`add`, `sub`, `cmp`, `adc`, `sbb`, `inc`, `dec`, `neg`, `not`, and similar). Each inclusion expands a new family-specific test function.

## Risks
The header deliberately undefines `OP` and `OP_CC` at the end, so include order matters. Input flag iteration is exhaustive for the six selected flags and can generate very large output. Undefined or instruction-preserved flags require the caller's `CC_MASK` choices to be correct.

## Test/Build Signals
Successful use is visible only through the parent `fb_test_i386` executable. Build failures usually mean missing expected macros or inline assembly constraint incompatibility. Runtime output changes indicate instruction result or EFLAGS behavior changes for generated integer tests.
