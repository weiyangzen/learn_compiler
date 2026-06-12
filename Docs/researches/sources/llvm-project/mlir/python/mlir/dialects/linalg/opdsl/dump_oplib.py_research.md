# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/dump_oplib.py

## Purpose
CLI utility that loads OpDSL operation libraries and dumps operation configs as YAML or repr.

## Important APIs/Data Structures
`create_arg_parser`, `load_module_from_file`, `main`.

## Control Flow
Parses module/file inputs, imports them, discovers `DefinedOpCallable` objects, converts their `op_def` to `LinalgOpConfig`, then prints YAML documents or repr lines.

## Dependencies
`argparse`, `importlib`, OpDSL `lang`, `LinalgOpConfig`, and YAML helpers/PyYAML for YAML output.

## Integration Points
Bridge from Python OpDSL declarations to generated YAML used by Linalg codegen/tests.

## Risks
Loose file loading executes arbitrary Python; composite ops are not broadly supported; YAML mode needs PyYAML.

## Test/Build Signals
Run module on `.ops.core_named_ops` in YAML and repr modes and compare snapshots.
