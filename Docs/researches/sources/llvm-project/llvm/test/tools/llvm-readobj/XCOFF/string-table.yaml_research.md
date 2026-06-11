# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/XCOFF/string-table.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/aarch64-feature-pauth.s`
- Purpose/integration: multi-case `split-file` regression for AArch64 GNU property note decoding of `GNU_PROPERTY_AARCH64_FEATURE_PAUTH`; assembled with `llvm-mc` and checked through both `llvm-readelf --notes` and `llvm-readobj --notes`.
- Key/risk/study: each subfile hand-encodes `.note.gnu.property` records with property type `0xc0000001`, size `16`, platform/version payloads, plus corrupt short/long payload cases; important coverage is platform-name mapping (`invalid`, `baremetal`, `llvm_linux`, unknown), LLVM Linux bitfield expansion for versions `0x0/0x555/0xaaa/0xfff`, and explicit corruption reporting when `pr_datasz != 16`.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/aarch64-note-gnu-property.s`
- Purpose/integration: verifies generic AArch64 GNU property note decoding for `GNU_PROPERTY_AARCH64_FEATURE_1_AND` in both readobj and readelf output paths.
- Key/risk/study: the note payload is type `0xc0000000`, size `4`, value `7`, expecting the pretty-printed feature set `BTI, PAC, GCS`; this is a narrow smoke test for feature-bit rendering and should be read alongside the separate PAuth-specific test.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-comprehensive.s`
- Purpose/integration: end-to-end positive test for AArch64 extended `.ARM.attributes` dumping via assembler directives rather than raw YAML, exercised through `llvm-readelf --arch-specific`.
- Key/risk/study: it covers `.aeabi_subsection` variants across optional/required and `uleb128`/`ntbs` types, including named vendor sections like `aeabi_feature_and_bits` and `aeabi_pauthabi`; good study points are tag-name decoding (`Tag_Feature_*`, `Tag_PAuth_*`) and section metadata fields (`SectionLength`, `VendorName`, `Optionality`, `Type`).

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-long.s`
- Purpose/integration: negative YAML fixture for malformed AArch64 extended build attributes, generated with `yaml2obj` and expected to fail in `llvm-readobj --arch-specific`.
- Key/risk/study: the encoded subsection size is intentionally larger than the actual bytes, so the tool must diagnose `invalid Extended Build Attributes subsection size`; the important detail is that offset reporting is part of the contract.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-short.s`
- Purpose/integration: companion negative test where a subsection length is encoded too short, again targeting robust `.ARM.attributes` parser diagnostics.
- Key/risk/study: unlike the “long” case, trailing bytes remain after the claimed subsection boundary; the test ensures the dumper rejects inconsistent framing instead of silently resynchronizing.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-type.s`
- Purpose/integration: malformed-type regression for extended build attributes parsing from YAML-built ELF input.
- Key/risk/study: the subtype “Type” byte is set to `9` instead of `0|1`, and the expected output includes partial `BuildAttributes { FormatVersion: 0x41 ... }` before the error; useful for studying how much structure the parser emits before hard failure.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-values.s`
- Purpose/integration: negative parser test for overflowing ULEB128 attribute values in `.ARM.attributes`.
- Key/risk/study: the trailing bytes intentionally make the final value malformed, but the surfaced error is still an invalid subsection-size condition at the computed offset; this shows parser failure can manifest at the structural boundary rather than at a tag-name layer.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-ver.s`
- Purpose/integration: version-gate regression for extended build attributes format recognition.
- Key/risk/study: the first byte is `0x37` instead of `0x41`, and the expected diagnostic is `unrecognized format-version`; this isolates top-level format validation from all later subsection parsing.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/dwarf-cfi.s`
- Purpose/integration: minimal AArch64 DWARF unwind (`-u`) decode test generated from `.cfi_startproc/.cfi_endproc`.
- Key/risk/study: expected output anchors the CIE defaults for AArch64 (`return_address_register: 30`, CFA `reg31 +0`) and a tiny FDE over a single `ret`; this is a good baseline for architecture-specific register numbering in DWARF dumps.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/lit.local.cfg`
- Purpose/integration: lit gating for the AArch64 subtree.
- Key/risk/study: it marks tests unsupported unless `"AArch64"` exists in `config.root.targets`; this file is low-risk but essential when interpreting why a test suite may silently skip on a build without that backend.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AMDGPU/generic_versions.s`
- Purpose/integration: verifies that forcing an AMDGPU “generic version” during assembly changes the ELF header string shown by `llvm-readelf -h`.
- Key/risk/study: the only moving parts are the `llvm-mc` flags `--amdhsa-code-object-version=6` and `--amdgpu-force-generic-version={1,4,32,255}`; coverage is purely header-display mapping, so failures point at metadata emission or header pretty-printing rather than instruction encoding.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-0.s`
- Purpose/integration: broad ARM EABI attribute decode table for zero-valued tags, checking both assembler round-trip text and `llvm-readobj --arch-specific` descriptions.
- Key/risk/study: it exercises many tags (`Tag_CPU_arch`, `Tag_FP_arch`, `Tag_ABI_*`, `Tag_compatibility`, `Tag_Virtualization_use`) all at value `0`; main risk is mapping-table drift, and the file is a reference point for default/“not permitted” semantics.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-1.s`
- Purpose/integration: ARM EABI attribute decode coverage for value `1` across many tags, again validating both emitted assembly syntax and readobj descriptions.
- Key/risk/study: notable mappings include `CPU_arch = ARM v4`, `THUMB_ISA_use = Thumb-1`, `ABI_VFP_args = AAPCS VFP`, and `Virtualization_use = TrustZone`; this is a dense lookup-table regression more than a parser-structure test.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-10.s`
- Purpose/integration: focused ARM EABI decode test for value `10`.
- Key/risk/study: it verifies `Tag_CPU_arch = ARM v7` plus extended-alignment descriptions for `Tag_ABI_align_needed/preserved`; useful when tracing how larger encoded alignment values are rendered.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-11.s`
- Purpose/integration: focused ARM EABI decode test for value `11`.
- Key/risk/study: coverage is `CPU_arch = ARM v6-M` and `2048-byte` extended-alignment wording; this is a precise table-lookup guard.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-12.s`
- Purpose/integration: focused ARM EABI decode test for value `12`.
- Key/risk/study: expected names are `ARM v6S-M` and `4096-byte` extended-alignment descriptions; it extends the same alignment-decoder path as the adjacent files.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-13.s`
- Purpose/integration: single-tag ARM EABI mapping check for `Tag_CPU_arch = 13`.
- Key/risk/study: the sole assertion is `ARM v7E-M`; minimal scope makes failures highly local to the CPU-arch description table.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-136.s`
- Purpose/integration: compatibility-tag decode check for a nonconformant vendor string.
- Key/risk/study: `Tag_compatibility, 136, "Foo Corp"` must print `AEABI Non-Conformant`; this validates mixed numeric-plus-string attribute rendering.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-14.s`
- Purpose/integration: single-tag ARM EABI mapping check for `Tag_CPU_arch = 14`.
- Key/risk/study: expected description is `ARM v8`; this is another narrow lookup regression.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-15.s`
- Purpose/integration: compatibility-tag rendering with a longer vendor string payload.
- Key/risk/study: it confirms the string is preserved exactly and still classified as `AEABI Non-Conformant`; useful for string-handling rather than numeric mapping.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-2.s`
- Purpose/integration: ARM EABI attribute decode coverage for value `2` across architecture, ABI, FP, and virtualization-related tags.
- Key/risk/study: notable mappings include `Thumb-2`, `VFPv2`, `TLS`, `2-byte wchar_t`, `Int32`, `Permitted` division use, and `Virtualization Extensions`; this file is a strong table reference for non-default value rendering.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-3.s`
- Purpose/integration: ARM EABI mapping coverage for value `3`, especially where “reserved” or deprecated wording matters.
- Key/risk/study: important outputs include `Linux DSO`, `Reserved` for alignment tags, `Tag_FP_arch (deprecated)` for `ABI_HardFP_use`, and combined `TrustZone + Virtualization Extensions`; this catches wording regressions, not just numeric decoding.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-4.s`
- Purpose/integration: ARM EABI mapping coverage for value `4`.
- Key/risk/study: highlights include `ARM v5TE`, `VFPv3-D16`, `ARMv8.1-a NEON`, `Palm OS 2004`, `4-byte wchar_t`, and aggressive size optimization descriptions; study this when checking multi-domain tag tables.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-5.s`
- Purpose/integration: ARM EABI mapping coverage for value `5`.
- Key/risk/study: it checks `ARM v5TEJ`, `VFPv4`, a reserved Palm OS PCS config, and `Debugging/Accuracy` optimization-goal text; mostly a wording guard.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-6.s`
- Purpose/integration: ARM EABI mapping coverage for value `6`.
- Key/risk/study: expected outputs include `ARM v6`, `VFPv4-D16`, `Symbian OS 2004`, and `Best Debugging/Best Accuracy`; again this is lookup-table validation with no structural complexity.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-7.s`
- Purpose/integration: ARM EABI mapping coverage for value `7`.
- Key/risk/study: it verifies `ARM v6KZ`, `ARMv8-a FP`, reserved Symbian PCS wording, and `128-byte` extended alignment; useful for confirming larger alignment progression.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-8.s`
- Purpose/integration: ARM EABI mapping coverage for value `8`.
- Key/risk/study: key decodes are `ARM v6T2`, `ARMv8-a FP-D16`, and `256-byte` extended alignment descriptors; it is another sparse table test.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-9.s`
- Purpose/integration: ARM EABI mapping coverage for value `9`.
- Key/risk/study: the file checks `ARM v6K` plus `512-byte` extended alignment wording; failures should localize to the same decoder used by the neighboring alignment tests.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-A.s`
- Purpose/integration: CPU profile decoding for ASCII-valued ARM EABI profile tags.
- Key/risk/study: `'A'` is emitted as numeric `65` and must be described as `Application`; this confirms that character literals survive assembly and are interpreted symbolically by the dumper.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-M.s`
- Purpose/integration: CPU profile decoding for `'M'`.
- Key/risk/study: value `77` must map to `Microcontroller`; this is a single-entry guard on the profile decoder.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-R.s`
- Purpose/integration: CPU profile decoding for `'R'`.
- Key/risk/study: value `82` must map to `Real-time`; useful as another profile-table checkpoint.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-S.s`
- Purpose/integration: CPU profile decoding for `'S'`.
- Key/risk/study: value `83` must map to `Classic`; this rounds out the visible profile-letter cases.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-conformance-1.s`
- Purpose/integration: string-valued ARM `Tag_conformance` dump test, checked through both `--arch-specific` and `-A`.
- Key/risk/study: the payload is the literal string `"0"`; unlike numeric tags, the dumper prints only `TagName` and `Value`, so this is mostly a string-attribute formatting regression.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-conformance-2.s`
- Purpose/integration: companion conformance-string test using a longer, nonnumeric payload.
- Key/risk/study: the unusual string `A.long--non numeric oddity...!!` is intentional stress for raw string preservation and quoting, not semantic validation.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/dwarf-cfi.s`
- Purpose/integration: minimal ARM DWARF unwind decode test analogous to the AArch64 one, assembled for `arm-linux`.
- Key/risk/study: the expected architecture-specific differences are `return_address_register: 14` and CFA `reg13 +0`, with a single `bx lr`; this is a baseline for ARM register numbering in DWARF output.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/lit.local.cfg`
- Purpose/integration: lit target gate for the ARM subtree.
- Key/risk/study: it skips the directory unless `"ARM"` is present in `config.root.targets`; relevant when a failure is actually a backend-availability issue.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/unwind.s`
- Purpose/integration: comprehensive ARM EHABI/unwind dump regression covering inline compact models, extab-backed personalities, generic personalities, raw opcode decoding, reserved/spare opcode display, and operation without `.symtab`.
- Key/risk/study: the file uses `.fnstart/.fnend`, `.personality`, `.save`, `.vsave`, `.pad`, and many `.unwind_raw` opcodes across separate sections; the biggest study value is opcode-to-text mapping and how symbol names/exception tables disappear but structural unwind info survives after `llvm-objcopy --strip-all`.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs1.s`
- Purpose/integration: packed relocation data fixture encoding an Android `APS2` relocation stream with multiple grouping modes.
- Key/risk/study: it demonstrates grouped-by-info, grouped-by-offset-delta, addend-present, and grouped-by-addend flags using SLEB128-encoded offsets/info/addends; useful as a canonical hand-written stream for packed-reloc decoder logic.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs2.s`
- Purpose/integration: second packed-relocation fixture, this time using 32-bit-style relocation infos and a large grouped-by-info block.
- Key/risk/study: the first group mixes `R_386_32` and `R_386_GOT32`, while the second uses shared info `R_386_RELATIVE` with repeated negative offset deltas; this is good for studying stateful reuse rules in APS2 streams.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs3.s`
- Purpose/integration: third APS2 fixture focused on alternating addend-bearing and addend-free groups.
- Key/risk/study: the stream explicitly encodes relative relocations with addend deltas, then x86_64 relocations without addends, then with addends again; this isolates `RELOCATION_GROUP_HAS_ADDEND_FLAG` behavior.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/MSP430/lit.local.cfg`
- Purpose/integration: lit target gate for MSP430-specific tests under this subtree.
- Key/risk/study: it requires `"MSP430"` in `config.root.targets`; there is no other logic here.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/attribute.s`
- Purpose/integration: positive RISC-V attribute decode test for both rv32 and rv64 objects via `llvm-readobj --arch-specific` and `llvm-readelf -A`.
- Key/risk/study: visible tags are `Tag_stack_align`, `Tag_arch`, `Tag_unaligned_access`, and privilege spec version fields; the main risk area is pretty-printing consistency across 32/64-bit class differences.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/lit.local.cfg`
- Purpose/integration: lit target gate for RISC-V tests.
- Key/risk/study: unsupported unless `"RISCV"` is built; nothing else is configured.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/note-gnu-property.yaml`
- Purpose/integration: YAML-generated ELF32/ELF64 note test for RISC-V GNU property decoding, shared between readelf and readobj.
- Key/risk/study: the note uses owner `GNU`, type `5`, and desc bytes `000000c0 04000000 07...`, which should render as `RISC-V feature: ZICFILP-unlabeled, ZICFISS, ZICFILP-func-sig`; the only 32/64-bit difference visible here is padding.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/riscv-vendor-reloc.s`
- Purpose/integration: relocation-name resolution test for RISC-V vendor relocations, ensuring `R_RISCV_VENDOR` pairs only affect the immediately following vendor-custom relocation at the same offset.
- Key/risk/study: it covers known vendors `QUALCOMM` and `ANDES`, unknown vendor fallback, one-shot consumption, offset mismatch, and an intervening non-custom relocation; this is a state-machine test for relocation pretty-printing rather than relocation semantics.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/dynamic-table-dtnull.s`
- Purpose/integration: two YAML-doc tests for dumping `.dynamic` when `DT_NULL` is absent and when extra section bytes exist past the first `DT_NULL`.
- Key/risk/study: doc 1 proves `llvm-readobj/llvm-readelf` can dump a one-entry dynamic section without requiring a terminator; doc 2 proves dumping stops at the first `DT_NULL` even if the section contains additional encoded entries.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/hex-dump-multi.s`
- Purpose/integration: regression for multiple `-x` hex-dump requests over repeated section names, including ELF unique sections.
- Key/risk/study: there are two `.a` sections and one `.b`; the test ensures dump order follows requests/object order and that unique sections with the same printed name are not collapsed.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/many-sections.s`
- Purpose/integration: YAML-based ELF header/section-header edge-case test for extended section counts and `SHN_XINDEX`, plus a corrupt case with `e_shoff == 0`.
- Key/risk/study: doc 1 checks `e_shnum = 0` and `e_shstrndx = 0xffff` are printed with resolved real values from section 0; doc 2 checks graceful warning/empty-section handling when that indirection cannot actually be read.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/many-sections2.s`
- Purpose/integration: stress-generated x86_64 object with enough sections/symbols to force symbol section indices through `SHN_XINDEX` territory.
- Key/risk/study: the nested `.irp` loops manufacture thousands of `sec_*`/`sym_*` pairs, and the check focuses on symbol table printing of large numeric section indices as ordinary section numbers rather than reserved names.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amd-valid-v3.s`
- Purpose/integration: positive AMDGPU code object v3 note decoding test for embedded metadata YAML in `.note`.
- Key/risk/study: the important directive is `.amdgpu_metadata ... .end_amdgpu_metadata`, producing `NT_AMDGPU_METADATA`; this validates multiline metadata pretty-printing and preserves kernel fields like `.sgpr_count`, `.vgpr_count`, and `.wavefront_size`.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amd.s`
- Purpose/integration: generic AMD-owner note decoding test on x86_64, covering known note types with empty/nonempty descs and an unknown note type fallback.
- Key/risk/study: sections `.note.no.desc`, `.note.desc`, `.note.other`, and `.note.unknown` encode types `10/11/12/1234`; the file is useful for comparing special string rendering versus raw hex dump fallback.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-amdgpu-invalid.s`
- Purpose/integration: malformed AMDGPU note handling test using YAML-built sections, verifying both “invalid metadata but still text-like” and raw-byte fallback cases.
- Key/risk/study: `.note.foo` contains `NT_AMDGPU_METADATA` missing `amdhsa.version`, so output must include `Invalid AMDGPU Metadata` plus the decoded body; `.note.bar` contains short binary descs that must dump as hex instead of pretending to be metadata.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-generic.s`
- Purpose/integration: generic note-type name mapping test for owner `XYZ` across `NT_VERSION`, `NT_ARCH`, and GNU build-attribute note types `OPEN` and `func`.
- Key/risk/study: all desc sizes are zero, so this file isolates type-name rendering from desc parsing; it is a simple decoder-table regression.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-gnu-property.s`
- Purpose/integration: broad x86 GNU property note decoder test covering valid property types, alignment behavior, feature/ISA bitsets, application-specific unknowns, and several corrupted encodings.
- Key/risk/study: key property types are stack size, no-copy-on-protected, `GNU_PROPERTY_X86_FEATURE_1_AND`, feature-needed/used, and ISA-needed/used; the broken tail cases are especially valuable because they specify the exact human-readable corruption wording the tools must preserve.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-gnu-property2.s`
- Purpose/integration: truncated-property regression where the note advertises a 4-byte property payload that is too small to hold a complete property entry.
- Key/risk/study: expected output is the high-level placeholder `<corrupted GNU_PROPERTY_TYPE_0>` rather than a more specific property decode; this tests top-level note corruption detection.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-unknown.s`
- Purpose/integration: fallback behavior for unknown ELF note types with zero-sized descs, long descs, and 8-byte alignment cases with different owner-name lengths.
- Key/risk/study: `.note.foo` and `.note.bar` cover owner `XYZ`, while `.note.8` contains two notes (`WXYZ`, `VWXYZ`) aligned to 8 bytes; this is useful for studying note framing and raw desc hex formatting independent of any known note-type decoder.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/packed-relocs-empty.s`
- Purpose/integration: minimal empty `SHT_ANDROID_REL`/`APS2` stream test.
- Key/risk/study: the relocation section contains only the `APS2` magic plus zero relocation count and zero initial offset; expected output is an empty relocation subsection, so this is the base-case decoder smoke test.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/packed-relocs-errors.s`
- Purpose/integration: split-file negative suite for Android packed relocation diagnostics in both readobj and readelf.
- Key/risk/study: the variants cover invalid magic (`APS9`), malformed/truncated SLEB128 reads, premature stream end at multiple stages, and oversized relocation groups; the exact warning text and section index are part of the interface under test.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/string-dump-multi.s`
- Purpose/integration: regression for multiple `-p` string-dump requests over repeated section names, mirroring the hex-dump test.
- Key/risk/study: it ensures both tools print distinct dumps for both `.a` sections and the `.b` section rather than merging same-named sections.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/verneed-flags.yaml`
- Purpose/integration: YAML-built `.gnu.version_r` test for dumping known and unknown `SHT_GNU_verneed` entry flags.
- Key/risk/study: the six entries exercise `Base`, `Weak`, `Info`, combinations, unknown `0x8`, and mixed known+unknown `0xf`; this is primarily about bitflag pretty-printing parity between LLVM-style and GNU-style output.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/flags.yaml`
- Purpose/integration: Mach-O symbol flag dump regression.
- Key/risk/study: the single symbol `_foo` has `n_desc = 296`, which should decode into `NoDeadStrip`, `SymbolResolver`, and `ThumbDef`; this isolates `n_desc` flag interpretation from broader symbol-table complexity.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/stabs-sorted.yaml`
- Purpose/integration: Mach-O symbol sorting test, especially with stabs/debug symbols, plus CLI validation for `--sort-symbols`.
- Key/risk/study: it checks invalid keys (`foo`, empty token) error out, then verifies stable ordering for `type,name`, `name,type`, and `type` only across `Section` and several `SymDebugTable` types; the YAML fixture mixes ordinary section symbols and stabs records to stress the sort comparator.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/stabs.yaml`
- Purpose/integration: Mach-O stabs symbol dump regression, especially for `N_OSO` where `n_sect` is repurposed and should not be misinterpreted as a section index.
- Key/risk/study: the symbol list includes `N_SO`, `N_OSO`, `N_BNSYM`, `N_FUN`, and `N_ENSYM`; the main risk here is over-decoding stabs fields using ordinary external-symbol rules.

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/flat_namespace.yaml`
- Purpose/integration: readtapi input fixture for a Mach-O dylib with rich dyld metadata, symbol/bind tables, stubs, GOT/lazy pointers, and one exported symbol.
- Key/risk/study: visible dependencies are multiple load commands (`LC_ID_DYLIB`, `LC_DYLD_INFO_ONLY`, `LC_LOAD_DYLIB`, `LC_FUNCTION_STARTS`, `LC_DATA_IN_CODE`), bind/lazy-bind opcode streams, and an export trie for `_foo`; this file is best studied as a linker-state fixture rather than a minimal ABI sample.

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/libSystem.1.yaml`
- Purpose/integration: compact readtapi Mach-O dylib fixture centered on versioning/load-command metadata.
- Key/risk/study: it contains `LC_ID_DYLIB`, two `LC_BUILD_VERSION` commands for different platforms, and a legacy `LC_VERSION_MIN_MACOSX`; the point is coexistence of modern and legacy platform/version records.

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/macho.yaml`
- Purpose/integration: readtapi Mach-O dylib fixture with no exports and a mostly empty dyld-info section.
- Key/risk/study: the object defines `LC_ID_DYLIB`, zero-sized export/bind regions in `LC_DYLD_INFO_ONLY`, a single undefined symbol `dyld_stub_binder`, and `LC_DYLIB_CODE_SIGN_DRS`; this is useful for testing “valid dylib with no exported API” handling.
