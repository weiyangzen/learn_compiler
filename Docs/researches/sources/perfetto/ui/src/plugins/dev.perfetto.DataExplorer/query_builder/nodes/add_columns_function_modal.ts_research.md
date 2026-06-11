# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_function_modal.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_function_modal.ts`
Purpose: shared state/helpers/UI for the “Apply function” modal in the Data Explorer add-columns flow.

Important symbols/configuration:
- `FunctionModalState` tracks two-step flow: `'select'` then `'configure'`.
- `createFunctionModalState()` initializes new/edit state and, in edit mode, locates the referenced function by name across `sqlModules.listModules()`.
- `buildFunctionExpression()` serializes current bindings into `fn(arg1, arg2, ...)`.
- `getColumnsForArgType()` filters source columns by parsed Perfetto SQL type; quantitative args accept any quantitative source type, string args only string, unknown types fall back to “show all”.
- `isFunctionModalValid()` enforces selected function, non-empty/valid column name, and non-empty bindings for every declared arg.
- `createFunctionColumn()` converts modal state into `NewColumn` with `type: 'function'`, module/function metadata, and parsed return `sqlType`.
- `FunctionSelectStep` wraps `FunctionList`; `FunctionConfigureStep` renders function info, arg pickers, optional custom-expression text input, name input, and preview.

Dependencies:
- Mithril UI primitives plus shared widgets (`Select`, `TextInput`, `Form`, `FormSection`).
- `FunctionList` / `FunctionWithModule`.
- SQL module metadata from `SqlModules`.
- type parsing utilities from `perfetto_sql_type`.

Integration role:
- Used by `AddColumnsNode.showFunctionModal()` to keep modal logic testable and separate from the node class.

Risks:
- Edit-mode lookup matches only `functionName`, not module key, so duplicate function names across modules could restore the wrong function.
- `buildFunctionExpression()` emits empty placeholders for missing bindings (`fn(col1, )`), relying on higher-level validation to block submission.
- `FunctionConfigureStep` reads bindings by array index, while expression building/validation also searches by `argName`; mixed conventions could drift if caller mutates bindings oddly.
- Custom expressions are passed through verbatim with no syntax validation here.

Study notes:
- Good example of separating modal state logic from the node controller.
- Return-type preservation is intentionally best-effort via `parseReturnType()`.
