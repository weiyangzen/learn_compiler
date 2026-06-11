# Research: sources/mold/third-party/tbb/test/tbb/test_intrusive_list.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_intrusive_list.cpp`
- Purpose: validates internal intrusive list implementations and iterator/erase/remove behavior.
- Important symbols/configuration: `intrusive_list_node`; test item types using inherited node base and member-node layouts; aliases `intrusive_list1/2/3`; `VerificationBase` canary detects memory corruption; `NumElements = 256 * 1024`.
- Dependencies: internal header `../../src/tbb/intrusive_list.h` and `common/utils.h`.
- Integration role: low-level container integrity test for internal scheduler/runtime data structures that rely on intrusive lists.
- Risks: manual `new`/`delete` and iterator mutation inside erase loops make this sensitive to UB if implementation contracts change; very large element count may make failures expensive to debug.
- Study notes: two mapping styles are covered: inheritance from `intrusive_list_node` and member-pointer-based node location, which is the main internal API distinction.
