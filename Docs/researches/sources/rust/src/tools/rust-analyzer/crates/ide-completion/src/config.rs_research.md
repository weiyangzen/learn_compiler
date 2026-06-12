# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/config.rs

## Purpose

This file defines the user/configuration surface that controls ide-completion behavior. It centralizes feature flags, snippet capability, import preferences, custom snippets, limits, completion resolution fields, auto-import exclusions, and RA fixture settings.

## Important APIs/Data Structures

`CompletionConfig<'a>` is the main structure. Important fields include postfix/import/self/auto-iter/auto-await toggles, private editable visibility, term-search settings, callable snippet mode, module colon and unit semicolon policies, `snippet_cap`, import insertion config, path preference flags, custom `Snippet` values, completion limits, fields-to-resolve, flyimport exclusions, excluded traits, and `RaFixtureConfig`.

`AutoImportExclusionType` distinguishes exclusions that always apply from exclusions that apply to methods. `CallableSnippets` selects callable insertion behavior: fill arguments or add parentheses.

Methods include `postfix_snippets`, `prefix_snippets`, `find_path_config`, and `import_path_config`.

## Control Flow

There is no complex control flow. The snippet iterator methods flatten configured snippets by postfix or prefix triggers. The path/import config methods project preference flags into HIR `FindPathConfig` or ide-db `ImportPathConfig`, carrying the caller-provided `allow_unstable` value for path search.

## Dependencies

The file depends on HIR path-finding config, ide-db snippet capability, import insertion and import asset configs, RA fixture config, local `Snippet`, and `CompletionFieldsToResolve`.

## Integration Points

`CompletionConfig` is threaded through `CompletionContext` and most completion producers. Its `SnippetCap` is intentionally only constructible by this module's dependency boundary and gates snippet-producing completions. Import and path config methods are used by producers that need to find or insert paths, such as postfix `drop`/`new`, custom snippets, and auto-import logic elsewhere in the crate.

## Risks

Because this structure is broad, adding fields can require updates to test configs and callers outside this file. Misprojecting path preference flags can change auto-import or qualification behavior across many producers. Snippet capability must remain respected so clients that do not support snippets receive plain text edits.

## Test/Build Signals

This file has no local tests. Build failures will catch missing field initializers in test configs, and behavior tests across postfix, snippets, callable completions, module semicolon insertion, auto-imports, and RA fixture completion validate individual flags.
