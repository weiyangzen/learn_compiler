# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpGenHelpers.cpp

## Purpose
`OpGenHelpers.cpp` implements shared helpers for MLIR operation generators. It centralizes command-line options for filtering and sharding operation definitions, provides a Python-reserved-name check used by binding generators, and returns the selected ODS op records from a `RecordKeeper`.

## Important APIs and Data Structures
- `cl::OptionCategory opDefGenCat`: shared command-line category for op definition generator options.
- `op-include-regex`: optional regex filter selecting op names to include.
- `op-exclude-regex`: optional regex filter excluding matching op names.
- `op-shard-count`: number of shards into which op definitions are divided.
- `getRequestedOpDefinitions(const RecordKeeper &)`: finds all records subclassing TableGen class `Op`, applies include/exclude regexes to fully qualified operation names, and returns selected `Record *` values.
- `isPythonReserved(StringRef)`: returns true for Python keywords and selected builtins that generated bindings should not shadow.
- `shardOpDefinitions(ArrayRef<const Record *>, SmallVectorImpl<ArrayRef<const Record *>> &)`: slices the selected op records into approximately even shards.

## Control Flow
`getRequestedOpDefinitions` first looks up the `Op` class in the records and emits a fatal error if it is missing. It constructs LLVM regex objects from the command-line strings, iterates over all definitions, keeps only subclasses of `Op`, filters by include regex when present, filters by exclude regex when present, and returns the surviving definitions.

`getOperationName` builds the match key from the defining dialect's `name` and the operation's `opName`, using `dialect.op` when the dialect prefix is non-empty and just `opName` otherwise.

`isPythonReserved` initializes a static set with Python keywords, then inserts additional builtin names (`callable`, `issubclass`, `type`) before testing membership.

`shardOpDefinitions` asserts that shard count is positive. With one shard it returns the whole range. With multiple shards it computes a minimum shard size, distributes the remainder one item at a time to the earlier shards, and appends slices into the output vector.

## Dependencies
- Header: `OpGenHelpers.h`.
- LLVM command-line and utility dependencies: `CommandLine.h`, `Regex.h`, `FormatVariadic.h`, `StringSet.h`, and TableGen diagnostics.
- LLVM TableGen records: `Record`, `RecordKeeper`, and `PrintFatalError`.
- MLIR namespace only; the implementation is otherwise generic helper logic for mlir-tblgen operation generators.

## Integration Points
- Operation definition generators use `getRequestedOpDefinitions` to honor `-op-include-regex` and `-op-exclude-regex`.
- Sharded generators use `shardOpDefinitions` with `-op-shard-count` to split generated classes across output fragments.
- Python binding generation uses `isPythonReserved` indirectly through name sanitization to avoid invalid or misleading Python APIs.

## Risks
- Regex filters match the TableGen-derived operation name, so a mismatch between expected user spelling and `getOperationName` can unexpectedly include or exclude ops.
- Invalid regex behavior depends on LLVM `Regex`; this helper does not explicitly validate regex construction or report detailed diagnostics.
- `isPythonReserved` mutates a static set on every call by inserting the same builtin names repeatedly. This is functionally harmless but worth noticing if the helper is changed.
- Sharding preserves input order but can create empty shards if `op-shard-count` exceeds the number of definitions; consumers must tolerate empty slices.

## Test/Build Signals
- Build signal: `mlir-tblgen` command-line option registration should not conflict with other generator options.
- Generator signal: running op generators with include/exclude regexes should produce output for exactly the expected operation set.
- Sharding signal: with different `-op-shard-count` values, all selected ops should appear once across shards and shard boundaries should be stable for a fixed record order.
- Python binding signal: operands, results, attributes, or op names that collide with Python keywords or selected builtins should be sanitized by downstream code using this helper.
