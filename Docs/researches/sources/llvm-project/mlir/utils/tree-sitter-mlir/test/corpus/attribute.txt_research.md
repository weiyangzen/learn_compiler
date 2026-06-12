# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/test/corpus/attribute.txt

## Purpose

This corpus file validates tree-sitter-mlir parsing for MLIR attribute syntax in realistic operation contexts. Each section contains an MLIR snippet followed by the expected concrete syntax tree, so the file acts as a regression contract for attribute parsing rather than executable compiler logic.

The covered cases include function argument/result dictionaries, memref strided layouts, dense tensor attributes, arith fastmath attributes, generic operation dictionaries, attribute aliases, affine map aliases, and linalg inline attribute forms.

## Important APIs/Data Structures

- Corpus section structure: separator lines, a case title, MLIR source text, `--------------------------------------------------------------------------------`, then the expected tree.
- Expected root node: most cases parse as `(toplevel ...)`.
- Attribute nodes: `attribute`, `dictionary_attribute`, `attribute_entry`, `attribute_value`, and `attribute_alias_def`.
- Builtin attribute nodes: `builtin_attribute`, `affine_map`, `strided_layout`, `tensor_literal`, and fastmath-specific `fastmath_attr`.
- Type-bearing attribute values: attributes often include nested `type`, `builtin_type`, `tensor_type`, `memref_type`, `integer_type`, and `float_type` nodes.
- Dialect operation nodes: `func_dialect`, `arith_dialect`, `linalg_dialect`, `tensor_dialect`, and generic `generic_operation` provide the contexts in which attributes are tested.

## Control Flow

The file is linear test data. The tree-sitter corpus runner reads each section independently, parses the MLIR source above the dashed divider, and compares the produced parse tree with the expected tree below it.

The scenarios grow from small forms to nested forms:

- Function result and argument attribute dictionaries establish that attributes can be attached to signature elements.
- Memref strided layout and linalg depthwise convolution verify builtin layout and dense tensor attributes inside type and op syntax.
- Fastmath tests apply the same `fastmath_attr` parse node across unary and binary arith floating-point operations.
- Generic `llvm.func` attributes stress bracketed dictionary entries, nested dictionaries, bare unit-like entries, string values, and dialect type values.
- Attribute alias cases define `#map` and `#attrs` aliases before using them in linalg generics.
- Inline linalg attributes cover both explicit dictionary syntax and forms without dictionary tokens, such as broadcast dimensions.

## Dependencies

The file depends on tree-sitter's corpus-test format and on the MLIR grammar implemented by the local tree-sitter-mlir package. Within the snippets, it exercises MLIR textual forms from the builtin, func, arith, tensor, memref, linalg, and LLVM dialects, but those dialect names are parsed syntactically by the grammar rather than resolved semantically by MLIR.

## Integration Points

This corpus integrates with the parser test suite for `mlir/utils/tree-sitter-mlir`. Changes to grammar rules for attributes, alias definitions, operation parsing, function signatures, builtin types, or dialect-specific pretty forms are expected to update this file's expected trees.

The file is also useful to downstream editor integrations because it protects highlighting and structural navigation for attributes that appear in common MLIR code: function signatures, linalg named ops, generic operations, and tensor/memref types.

## Risks

- Attribute aliases and inline dictionaries have similar surface syntax but different expected nodes; grammar changes can accidentally collapse them into less precise parse trees.
- Dense tensor attributes mix value and type syntax, making regressions likely around `attribute_value` boundaries.
- Linalg inline attributes without braces are easy to parse too broadly, especially when followed by operand lists or regions.
- The expected trees omit semantic validation, so a passing test only proves syntactic recognition, not that an attribute is legal for a given MLIR op.
- Since the file is large, broad grammar changes can create noisy expected-tree churn and obscure a small real regression.

## Test/Build Signals

The primary signal is a tree-sitter corpus test pass for this file. A useful local check is the tree-sitter test command used by this package, run from the tree-sitter-mlir directory, with this corpus file included.

Expected passing behavior means every section parses with the exact checked-in tree, including node names such as `dictionary_attribute`, `attribute_alias_def`, `fastmath_attr`, `strided_layout`, and `affine_map`. Failures identify either an intentional grammar tree-shape change requiring corpus updates or an attribute parsing regression.
