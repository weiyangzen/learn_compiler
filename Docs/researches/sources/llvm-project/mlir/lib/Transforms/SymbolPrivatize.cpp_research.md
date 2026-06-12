# Research: sources/llvm-project/mlir/lib/Transforms/SymbolPrivatize.cpp

## Purpose

`SymbolPrivatize.cpp` implements a pass that marks direct child symbol operations private, except for names supplied through an exclusion option.

## Important APIs/Data Structures

- `impl::SymbolPrivatizePassBase<SymbolPrivatize>` provides generated pass plumbing and the `exclude` option.
- `DenseSet<StringAttr> excludedSymbols` stores excluded symbol names after initialization.
- `SymbolOpInterface` is used to detect symbols and update their visibility.
- `SymbolTable::Visibility::Private` is the target visibility.

## Control Flow

`initialize()` converts each excluded string into a `StringAttr` in the current context and stores it in `excludedSymbols`. `runOnOperation()` iterates the current operation's regions, their blocks, and each direct operation in those blocks. If an operation implements `SymbolOpInterface` and its name is not excluded, the pass sets its visibility to private.

## Dependencies

The file depends on generated transform pass declarations and MLIR symbol table interfaces. It uses no analyses and no rewrite patterns.

## Integration Points

This pass is useful before `SymbolDCE`, because privatizing symbols can make more of them discardable when unused. It only touches symbols directly contained in the current operation's regions; deeper recursive behavior would require nested pass execution or other passes.

## Risks

Changing symbol visibility can break external linkage expectations if exclusions are incomplete. The pass does not validate whether a symbol is referenced externally; it assumes the configured pipeline intentionally wants privatization. The traversal is shallow with respect to nested operation regions under each direct child operation.

## Test/Build Signals

Tests should verify excluded symbols keep their original visibility, non-excluded symbols become private, non-symbol operations are ignored, and initialization converts string options consistently. Build signals are generated pass option compatibility and symbol interface availability.
