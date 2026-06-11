# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/test/bolt_lit_site_cfg_files.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/test/bolt_lit_site_cfg_files.gni`
Defines only the generated lit-site config output paths for BOLT and BOLT unit tests. No logic or deps live here; it is shared path plumbing for the test build. Risk is low, but path drift would break lit generation indirectly.
