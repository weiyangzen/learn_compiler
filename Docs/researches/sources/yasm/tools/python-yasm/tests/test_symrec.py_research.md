# Research: sources/yasm/tools/python-yasm/tests/test_symrec.py

## Purpose
`test_symrec.py` tests symbol table and symbol attribute behavior exposed by the Python bindings.

## Important APIs/Data Structures
- `TSymbolTable` covers `SymbolTable.keys()`, containment, `declare()`, `define_equ()`, `define_special()`, and iterator methods.
- `TSymbolAttr` covers symbol visibility, name, missing `equ`/`label` attributes, and boolean flags.
- It uses `Expression` to create an EQU expression and `YasmError` for duplicate/special definition failures.

## Control Flow
Each class creates a fresh `SymbolTable` in `setUp()`. Tests add symbols, inspect dictionary-like views, verify duplicate or incompatible definitions raise errors, and check visibility normalization for local/global/common/extern/dlocal declarations.

## Dependencies
It depends on `yasm.SymbolTable`, `yasm.Expression`, and `yasm.YasmError`, plus Python set and iterator behavior.

## Integration Points
The two test classes are both registered with `add()` and run by the shared harness. They exercise binding surfaces likely backed by Yasm symbol record internals.

## Risks
Iterator tests assume ordering is internally consistent, not stable across implementations. Visibility coverage is limited to declared symbols and does not check serialized object output or interactions with assembler sections.

## Test/Build Signals
Passing this suite signals that symbol declaration, table lookup, duplicate error propagation, visibility attributes, and basic iterator adapters are functional.
