# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/link_attrs.rs

## Purpose
Parses linking and FFI-related attributes: `link`, `link_name`, `link_section`, `link_ordinal`, `linkage`, allocator markers, FFI purity/constness, and related internal symbols.

## Important APIs/data structures
Major parsers are `LinkParser` (`CombineAttributeParser` over `LinkEntry`), `LinkNameParser`, `LinkSectionParser`, `LinkOrdinalParser`, and `LinkageParser`. `LinkParser` builds `NativeLibKind`, modifiers, optional cfg, wasm import module, verbatim flag, and PE import-name type.

## Control flow
`LinkParser::extend` requires list form, with a compatibility warning for `#[link = "dl"]`. It scans name/value items, rejects duplicates, parses kind/modifiers/cfg/wasm/import-name-type, post-processes modifiers based on kind, validates wasm exclusivity, requires a name, and returns one `LinkEntry`. Other parsers validate string/integer inputs, null/empty names, Mach-O section shape, ordinal range, and LLVM linkage names.

## Dependencies
Uses target specs (`Arch`, `BinaryFormat`), feature gates (`link_cfg`, raw dylib ELF, link-arg, as-needed modifiers), cfg parsing, integer parsing, `AttributeSafety`, and many session diagnostics.

## Integration points
The produced attributes are consumed by metadata, linker command construction, FFI import handling, and codegen. Safety metadata marks `link_section`, `ffi_const`, and `ffi_pure` as unsafe attributes.

## Risks
Platform-specific behavior is dense: Darwin frameworks, raw dylib support, PE import-name type, wasm import modules, and Mach-O section validation can regress independently. Modifier parsing is string-split based and order-independent only because of the post-processing pass.

## Test/build signals
Cover every link field, duplicate keys, missing name, modifier/kind compatibility, platform gates, cfg parsing, null/empty strings, Mach-O invalid sections, ordinal overflow, linkage accepted values, and unsafe-attribute edition behavior.
