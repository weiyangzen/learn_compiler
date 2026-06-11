# Research: sources/llvm-project/llvm/unittests/Analysis/InlineOrderPlugin/InlineOrderPlugin.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/InlineOrderPlugin/InlineOrderPlugin.cpp`
Purpose: implements a dynamic plugin registering a custom `InlineOrder` provider.

Important symbols/configuration:
- `NoFooInlineOrder` wraps `getDefaultInlineOrder(...)` and delegates most behavior.
- `push(CallBase *Elt)` is the customization point; despite the comment, the implementation only pushes calls whose callee name is `"foo"`.
- `NoFooInlineOrderFactory` returns the wrapper.
- `PluginInlineOrderAnalysis(NoFooInlineOrderFactory)` is registered through `PassBuilder`.

Dependencies:
- `llvm/Analysis/InlineOrder.h` provides `InlineOrder` and plugin analysis hooks.
- New-PM plugin APIs: `PassBuilder`, `PassPluginLibraryInfo`.

Integration role:
- Demonstrates dynamic override of the inlining worklist/order policy.
- Acts as an ABI/registration test fixture for plugin-provided inline ordering.

Risks:
- Comment and implementation conflict: “ignore callees named `foo`” but code keeps only `"foo"`. If intentional, the comment is wrong; if not, the policy is inverted.
- `Elt->getCalledFunction()` is dereferenced without a null check, so indirect calls would be unsafe unless excluded by surrounding usage.

Study notes:
- The wrapper pattern is the key idea: compose with `getDefaultInlineOrder` and intercept only selected operations.
