# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_err_pos.s

Source group: `group-006759-9382ab91ad66`
Grouped report: `Docs/researches/groups/group-006759-9382ab91ad66_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_err_pos.s`
- Purpose: negative MC parser/assembler test for AMDGPU GFX10 (`gfx1010`, `+wavefrontsize32`) that verifies source-positioned diagnostics. Every malformed instruction is paired with `FileCheck` expectations for the exact error text and caret location.
- Important configuration: the `RUN:` line drives `llvm-mc` with `-triple=amdgcn -mcpu=gfx1010 -mattr=+wavefrontsize32 -filetype=null`, pipes stderr to `FileCheck`, and uses `--implicit-check-not=error:` plus `--strict-whitespace` so the test is sensitive to both message content and caret alignment.
- Important symbols/patterns: this file exercises many AMDGPU operand syntaxes and diagnostic families, including image instructions (`image_load`, `image_atomic_*`), buffer/tbuffer formats, `s_waitcnt`, `s_sendmsg`, `hwreg(...)`, swizzle/DPP encodings (`swizzle`, `quad_perm`, `dpp8`), SDWA selectors (`dst_sel`, `dst_unused`), register lists/ranges, branch offsets, and literal/constant-bus restrictions.
- Dependencies: depends on LLVM MC’s AMDGPU assembler/parser, target-specific operand validators, and `FileCheck`’s `@LINE` expansion. The test content is coupled to exact diagnostic strings such as `missing dim operand`, `expected a 12-bit signed offset`, `instruction not supported on this GPU`, and many parser-shape errors.
- Integration role: acts as broad regression coverage for diagnostic quality, not encoding correctness. It ensures parser refactors do not change user-facing error wording, token location, or precedence between generic parse failures and target-specific semantic failures.
- Risks: this test is intentionally brittle. Any change to message wording, caret column computation, whitespace rendering, operand parsing order, or canonicalization of AMDGPU syntax will require updates. Because it aggregates many unrelated diagnostics in one file, a parser change can cascade into many failures.
- Study notes: the cases cluster into useful categories for understanding the assembler: syntax delimiters (`comma`, brackets, parentheses, colon), numeric range checks (11/12/16/20/21-bit offsets, waitcnt ranges), register shape/range/alignment checks, instruction-form rules (`glc` required, `tfe` invalid on stores, `lds_direct` placement), and GPU-feature gating. This file is a practical map of what the frontend validates before instruction emission.
