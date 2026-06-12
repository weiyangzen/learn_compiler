# Research: sources/valgrind/none/tests/s390x/bic.c

**Purpose:** This file tests the s390x Branch Indirect on Condition style instruction encoded with `.insn rxy, 0xe30000000047` under different condition masks.

**Important APIs/data structures:** Shared assembly fragments `HEAD` and `TAIL` build an indexed branch table and result labels. Local functions `bic0`, `bic4`, and `bic15` test masks 0, 4, and 15.

**Control flow:** `main()` loops `i` from 0 to 15 and prints the result of all three BIC variants. Each variant adjusts the input index, sets up a table base, executes BIC or fallback branches, and lands at labels that set distinct return values.

**Dependencies:** It depends on s390x inline assembly, branch-table label addressing with `larl`, and manual `.insn` encoding.

**Integration points:** Registered as `bic` in the s390x instruction list, it targets branch control-flow semantics under Valgrind's `none` tool.

**Risks:** Manual branch table layout and label numbering are fragile. `.insn` operand order must match the architecture format exactly. Because it tests control flow, a decoding error may cause jumps to unexpected labels rather than simple value mismatches.

**Test/build signals:** Passing output maps each input to deterministic `bic0`, `bic4`, and `bic15` results. Failures appear as assembler errors, crashes from bad branch targets, or stdout diffs.
