# Research: sources/llvm-project/llvm/unittests/Analysis/InlineAdvisorPlugin/CMakeLists.txt

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/InlineAdvisorPlugin/CMakeLists.txt`
Purpose: builds a test-only inline advisor plugin module for analysis unit tests.

Important symbols/configuration:
- Conditional build: enabled on non-Windows/non-Cygwin, or when `LLVM_BUILD_LLVM_DYLIB` is on.
- `unset(LLVM_LINK_COMPONENTS)` intentionally avoids direct linkage to Analysis/Support/Core.
- `add_llvm_library(InlineAdvisorPlugin MODULE BUILDTREE_ONLY ...)` creates a loadable plugin.
- `set_output_directory` places the plugin adjacent to the unit test executable.
- `add_dependencies(... intrinsics_gen)` ensures generated intrinsic artifacts exist first.

Dependencies:
- Relies on LLVM’s plugin-loading model and build macros.
- Depends on `AnalysisTests` consuming the built plugin artifact.

Integration role:
- Encodes the ABI/loading assumptions for dynamic pass plugins used by tests.
- The Windows exclusion documents an important portability constraint: unresolved references in plugins are not acceptable there without dylib support.

Risks:
- Test coverage for this plugin is platform-gated; Windows behavior is intentionally untested/skipped.
- Output-directory coupling assumes nearby placement relative to the test binary.

Study notes:
- The comments are part of the contract: the plugin is expected to resolve core LLVM symbols from the host process, not from explicit link dependencies.
