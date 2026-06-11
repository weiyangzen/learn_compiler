# Research: sources/llvm-project/llvm/unittests/TargetParser/TargetParserTest.cpp

Source group: `group-007266-8f08c51c0fdd`
Grouped report: `Docs/researches/groups/group-007266-8f08c51c0fdd_research.md`

## `sources/llvm-project/llvm/unittests/TargetParser/TargetParserTest.cpp`
- Purpose: broad cross-target parser regression suite covering ARM and AArch64 architecture parsing, CPU tables, default FPUs/extensions, feature-string mapping, extension dependency handling, and printed extension inventories.
- Important symbols:
  - ARM helpers: `parseCPUArch`, `getDefaultFPU`, `getDefaultExtensions`, `getCPUAttr`, `fillValidCPUArchList`, `parseArch`, `getDefaultCPU`, `getSubArch`, `parseArchExt`, `getExtensionFeatures`, `appendArchExtFeatures`, `parseArchEndian`, `parseArchISA`, `parseArchProfile`, `parseArchVersion`, `getARMCPUForArch`, `PrintSupportedExtensions`.
  - AArch64 helpers: `parseCpu`, `parseArch`, `parseArchExtension`, `getExtensionFeatures`, `getArchExtFeature`, `PrintSupportedExtensions`, `ExtensionSet::{addArchDefaults, addCPUDefaults, parseModifier, toLLVMFeatureList, reconstructFromParsedFeatures}`.
  - Test infrastructure includes `ARMCPUTestParams`, `AArch64CPUTestParams`, alias fixtures, and custom flag serializers/comparators.
- Dependencies/configuration:
  - Pulls in many target-parser headers plus `Triple`, `ARMBuildAttributes`, `FormatVariadic`, GTest, and GMock.
  - Parameterized tests hold large CPU/arch tables and “magic counts” (`NumARMCPUArchs = 95`, `NumAArch64CPUArchs = 98`).
  - Uses both integer ARM extension flags and `AArch64::ExtensionBitset`.
- Integration role:
  - Serves as a regression harness for target database contents: CPU aliases, architecture versions, default extension sets, feature spellings, and dependency propagation rules.
  - Especially important for command-line parsing and codegen feature reconstruction, since it checks conversions between arch/ext names and LLVM `+feature`/`-feature` lists.
- Risks:
  - Extremely data-coupled: adding CPUs, aliases, extensions, or changing defaults/implications requires many synchronized updates.
  - Some tests depend on exact counts and full extension inventories, which are intentionally brittle against table growth.
  - Output-format tests for supported extensions are sensitive to formatting and filtering policy.
  - Dependency tests encode nuanced ordering/override semantics (`+feature` after `-feature`, or vice versa); parser behavior changes can create widespread churn.
- Study notes:
  - ARM coverage is table-heavy: CPU name -> arch/FPU/default flags/CPU attribute, plus arch/endian/profile/version parsing.
  - AArch64 coverage splits into CPU parsing, alias equivalence, arch partial order, direct extension membership, full feature-name mapping, and dependency closure from modifiers.
  - `ExtensionSet::reconstructFromParsedFeatures` explicitly preserves unknown/non-extension feature options separately while canonicalizing recognized extension state.
