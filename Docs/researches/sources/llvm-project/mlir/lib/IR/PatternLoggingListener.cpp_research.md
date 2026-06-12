# Research: sources/llvm-project/mlir/lib/IR/PatternLoggingListener.cpp

## Purpose
`PatternLoggingListener.cpp` implements debug logging for pattern rewrite listener events. It records pattern-scoped operation insertion, modification, replacement, erasure, and pattern-begin notifications before forwarding them to the wrapped listener.

## Important APIs/data structures
- `RewriterBase::PatternLoggingListener` overrides listener notification methods inherited through the forwarding-listener stack.
- Logged events include `notifyOperationInserted`, `notifyOperationModified`, both `notifyOperationReplaced` overloads, `notifyOperationErased`, and `notifyPatternBegin`.
- `patternName` is included in every log line.

## Control Flow
Each override emits an `LDBG()` message under debug type `pattern-logging-listener`, including the pattern name, event name, and relevant operation names. After logging, the method calls the corresponding `ForwardingListener` implementation to preserve normal listener behavior.

## Dependencies
The file depends on `mlir/IR/PatternMatch.h` and LLVM `DebugLog`. It uses MLIR operations, values, insert points, patterns, and the rewriter listener hierarchy.

## Integration Points
Pattern rewrite drivers and debugging tools can install this listener to observe rewrite activity without changing the rewrite behavior. It composes with other listeners through forwarding.

## Risks
The listener logs operation names only, not full IR or values for replacements, so it is diagnostic rather than a semantic audit trail. Logging assumes operation pointers and names are valid during notification. It must forward every notification to avoid changing listener-visible behavior.

## Test/build signals
Build signals include successful linkage of the out-of-line listener overrides. Runtime/debug signals come from pattern-rewrite tests or manual runs with LLVM debug logging enabled for `pattern-logging-listener`, verifying logs appear while rewrite results remain unchanged.
