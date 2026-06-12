# Research: sources/rust/src/tools/tidy/src/rustdoc_templates.rs

## Purpose

`rustdoc_templates.rs` enforces whitespace-stripping discipline in rustdoc Jinja-like HTML templates. It checks that lines before plain text use `{# #}` where needed and that empty comment tags are not redundant.

## Important APIs and Data Structures

The public API is `check(librustdoc_path, tidy_ctx)`. `TAGS` lists recognized tag delimiters: `{# #}`, `{% %}`, and `{{ }}`. The walker scans `.html` files under `html/templates`.

## Control Flow

For each template file, the check iterates trimmed lines with a peekable iterator. If a line already ends with a recognized tag, it may additionally report an unneeded empty `{# #}` if the next line starts with another tag. If a line does not end with a tag and the next line is not tag-starting, the checker reports a missing `{# #}` unless it appears to be inside a multiline tag, in which case it skips ahead to the tag end.

## Dependencies

It depends on `ignore::DirEntry`, `crate::walk::walk`, diagnostics, and the template syntax conventions used by rustdoc.

## Integration Points

`main.rs` runs this check against `src/librustdoc`. It protects rendered rustdoc HTML from unintended whitespace changes.

## Risks

The analysis is line-based and heuristic for multiline tags. Template syntax changes or more complex nesting can produce false positives or miss whitespace problems.

## Test and Build Signals

`x test tidy` reports missing or unneeded `{# #}` tags with template path and line number.
