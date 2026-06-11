# Research: sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/Options.td

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/Options.td`
- Purpose: TableGen definition of `llvm-lib` CLI syntax, including both `/` and `-` prefixes for MSVC compatibility.
- Important configuration: helper classes `F`, `P`, and boolean multiclass `B`; functional options like `/ignore`, `/libpath`, `/list`, `/out`, `/def`, `/defArm64Native`, `/llvmlibthin`, `/llvmlibindex[:no]`, `/llvmlibempty`, `/machine`, `/WX[:no]`, `/help`; compatibility no-ops `/ltcg`, `/nodefaultlib`, `/nologo`, `/subsystem`, `/verbose`.
- Dependencies: `llvm/Option/OptParser.td`.
- Integration role: drives generated parser tables used in `LibDriver.cpp`.
- Risks: multiple spellings and empty-name help alias (`/??`, `/?`) make parsing compatibility-sensitive; several accepted MSVC flags are intentionally ignored.
- Study notes: the custom `F`/`P` wrappers explain why the driver can parse both slash and dash forms without extra code.
