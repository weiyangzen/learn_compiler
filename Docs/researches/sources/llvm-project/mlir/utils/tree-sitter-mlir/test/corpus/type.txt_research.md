# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/test/corpus/type.txt

## Purpose
This file is a tree-sitter corpus fixture for MLIR type parsing. It pairs MLIR snippets with expected S-expression parse trees, concentrating on builtin and dialect type forms such as tensor, vector, memref, complex, index, LLVM dialect pointer/struct types, type aliases, and typed literals.

## Important APIs/Data Structures
The primary data structure is the corpus format: each case has a separator, a human-readable case title, an MLIR input fragment, a `--------------------------------------------------------------------------------` divider, and the expected parse tree. The expected trees exercise grammar node names such as `toplevel`, `operation`, `custom_operation`, `generic_operation`, `type`, `builtin_type`, `tensor_type`, `vector_type`, `memref_type`, `dialect_type`, `pretty_dialect_item`, `type_alias_def`, `function_type`, `attribute`, `dictionary_attribute`, `tensor_literal`, `array_literal`, and literal nodes for integers, floats, complex values, and nested index lists.

## Control Flow
The file is declarative rather than executable. Test control flow is provided by the tree-sitter corpus runner, which reads each separated fixture, parses the MLIR source block, and compares the generated tree against the expected S-expression. The cases progress from simple tensor and vector arithmetic functions to more complex examples involving scalable vectors, LLVM dialect types, memref views, tensor casts, dense/sparse literals, type aliases, negative SSA value names, infinity-like value names, and array attributes.

## Dependencies
The fixture depends on the tree-sitter MLIR grammar recognizing both generic MLIR syntax and dialect-specific custom operation forms. It references MLIR dialect spellings from `func`, `arith`, `llvm`, `memref`, `linalg`, and `tensor`, but those are test inputs rather than runtime dependencies. The test harness must support tree-sitter corpus file parsing and exact S-expression comparison.

## Integration Points
This corpus integrates with the MLIR tree-sitter grammar tests under `utils/tree-sitter-mlir/test/corpus`. It is a regression surface for grammar rules that produce parse tree nodes consumed by syntax highlighting, editor tooling, or downstream tree-sitter queries. Changes to grammar node names or nesting will require synchronized updates to this expected output.

## Risks
The expected output is large and exact, so small grammar changes can cause broad diffs even when the accepted language remains correct. Some cases intentionally cover edge syntax, including `vector<i64>`, scalable dimensions like `vector<[8]xi64>`, `tensor<*xf32>`, empty `dense<>`, dialect aliases, and value names such as `%c-2` and `%-inf`; these are easy to regress if lexical rules are tightened. The corpus also embeds substantial dialect examples, so readers may mistake it for semantic validation even though it only validates parsing shape.

## Test/Build Signals
The test signal is whether the tree-sitter corpus runner accepts every case without parse tree mismatch. Useful failure signals include changed node names, unexpected `ERROR` nodes, missing handling for dialect types, or literal constructs no longer mapping to the expected `tensor_literal`, `array_literal`, or `pretty_dialect_item` structures. This file has no independent build step.
