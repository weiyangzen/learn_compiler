# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptStmt.cpp

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptStmt.cpp`
- Provides logging/output helpers and static table definitions for the resource/statement AST declared in `ResourceScriptStmt.h`.
- Important data tables live here: accelerator flag names/values, menu flag names/values, `Control::SupportedCtls`, and `VersionInfoFixed` field-name lookup maps.
- `log()` methods make the AST inspectable in verbose mode from `llvm-rc.cpp`; they are not serialization logic, but they are the primary human-readable view of parsed resources.
- `Control::SupportedCtls` embeds default styles, control classes, and title requirements for dialog controls; the parser depends on this table for grammar decisions and default class mapping.
- `VersionInfoFixed::getFixedType()` normalizes field names via uppercase lookup in `StringMap`, and `isVersionType()` drives whether a fixed field expects 4 integers or 1.
- Integration role: shared runtime metadata and debug formatting for parser output and any visitor/debugging workflows.
- Risks: `MenuExResource::log()` prints `OptStatements->log(OS)` even though the constructor always builds an empty optional-statement list; that is consistent but highlights that MENUEX currently carries no parsed optional statements. Logging prints raw `StringRef`/numeric values and does not show all semantic transformations such as `not` masks.
