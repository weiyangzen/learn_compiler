# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/yaml_helper.py

## Purpose
Centralizes YAML serialization helpers for OpDSL objects.

## Important APIs/Data Structures
`YAMLObject`, `yaml_dump`, `yaml_dump_all`, and `multiline_str_representer`.

## Control Flow
Optionally imports PyYAML at module load, installs a string representer, and lazily imports PyYAML in dump functions with an explanatory missing-dependency error.

## Dependencies
Python `sys` and optional PyYAML.

## Integration Points
Base class and dump functions used by config/scalar/metadata classes and `dump_oplib.py`.

## Risks
Global PyYAML string representer affects all string dumps; dump functions fail if PyYAML is absent.

## Test/Build Signals
Dump single and multiple YAML documents, multiline strings, and missing-PyYAML error path.
