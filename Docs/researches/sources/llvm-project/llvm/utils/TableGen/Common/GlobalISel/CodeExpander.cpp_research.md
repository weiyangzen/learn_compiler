# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpander.cpp

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpander.cpp`
Purpose: expands `${name}` placeholders inside emitted code strings for GlobalISel pattern backends.

Important symbols/configuration:
- `CodeExpander::emit` scans `Code` for `$`, newline, and backslash.
- Newlines are re-emitted with `Indent`, so emitted fragments can be nested cleanly in generated C++.
- `\\$` and `\\\\` preserve literal `$` and `\`; a lone backslash is consumed silently.
- `${var}` lookup uses `CodeExpansions`; missing variables trigger `PrintError`.
- Unterminated `${...` and likely-missing escapes trigger warnings/notes rather than immediate fatal errors.
- `ShowExpansions` optionally surrounds replacements with comment markers for debugging.

Dependencies:
- Uses `CodeExpansions`, `raw_ostream`, and TableGen diagnostic APIs.

Integration role:
- This is a low-level text templating utility used during generated C++ emission for GlobalISel matchers/actions.

Risks:
- Undefined expansion reports an error but the function still continues emitting using `lookup`, so downstream output may be partially malformed after diagnostics.
- Unterminated-variable detection is heuristic and based on split behavior, not a full parser.
- A bare trailing backslash is silently dropped.

Study notes:
- Behavior is deliberately minimal, not a general template engine.
- Indentation-on-newline is the key convenience feature.
