# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/test/corpus/func.txt

## Purpose

This corpus file validates tree-sitter-mlir parsing for function-like MLIR constructs. It focuses on function declarations, definitions, returns, calls, variadic LLVM functions, generic operations that model functions, and function-related attributes and regions.

The file is intentionally compact and establishes baseline parser behavior used by larger corpus files.

## Important APIs/Data Structures

- Function nodes: `func_dialect`, `llvm_dialect`, `func_arg_list`, `func_return`, and `symbol_ref_id`.
- Operation nodes: `operation`, `custom_operation`, `generic_operation`, and `op_result`.
- Region/block nodes: `region`, `entry_block`, `block`, `block_label`, and `successor`.
- Type nodes: `function_type`, `type_list_attr_parens`, `type`, `builtin_type`, `integer_type`, `tensor_type`, and `float_type`.
- Attribute nodes in generic function tests: `attribute`, `dictionary_attribute`, `attribute_entry`, `attribute_value`, `string_literal`, `dialect_type`, and `pretty_dialect_item`.
- Variadic marker: `variadic` appears in LLVM function argument lists.

## Control Flow

The corpus starts with the simplest function prototype, then adds a function body containing an arith operation and a return. It next covers multi-result return syntax, where both the function type and `return` operation carry multiple values and types.

LLVM-oriented sections validate `llvm.func` with only `...` and with fixed arguments followed by `...`.

Generic operation sections verify that function-like operations can be parsed without relying on custom pretty syntax:

- A `module` contains a quoted `"llvm.func"` generic operation with a region, symbol attributes, a dialect function type, and a function type suffix.
- A generic operation includes a successor and a region, followed by a labeled block and return.

The final section verifies two top-level function operations: a private declaration returning a tensor and a caller that uses `call @source()` plus a typed return.

## Dependencies

The file depends on tree-sitter corpus-test conventions and the local MLIR grammar for func, LLVM, builtin module, generic operation, symbol reference, function type, region, and return syntax.

The MLIR snippets mention arith, tensor, func, LLVM, and builtin module syntax. These names are parsed syntactically; no MLIR verifier or dialect registry is involved.

## Integration Points

This corpus is a foundation for many other fixtures because most MLIR examples are wrapped in `func.func`. Stable parsing of function signatures, bodies, return types, and symbol references is required before attribute, control-flow, and operation-specific corpora can be trusted.

It also integrates generic operation parsing with function-like constructs by checking `"llvm.func"` in generic form and the pretty `llvm.func` form in the same file.

## Risks

- Function argument lists contain both named and unnamed arguments in nearby corpus files; changing list handling here can ripple widely.
- `func_return` and `function_type` have similar type-list shapes but represent different syntax contexts.
- Generic operation attributes embed dialect types, which can regress if quoted operation parsing or pretty dialect item parsing changes.
- The `private` visibility keyword is not represented as a prominent tree node in the expected output, so tests mainly protect successful parsing rather than detailed visibility structure.
- `call @source()` depends on symbol reference parsing that is also used by function declarations.

## Test/Build Signals

The primary signal is a passing tree-sitter corpus test for this file. Expected trees should preserve nodes such as `func_arg_list`, `func_return`, `variadic`, `generic_operation`, `function_type`, and `symbol_ref_id`.

Because this file covers baseline function syntax, failures here are likely to cascade into many other MLIR corpus tests that use `func.func` wrappers.
