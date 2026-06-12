# Research: sources/rust/src/tools/tidy/src/rustdoc_css_themes.rs

## Purpose

`rustdoc_css_themes.rs` keeps rustdoc's JavaScript-controlled theme CSS and noscript fallback CSS synchronized for light and dark themes.

## Important APIs and Data Structures

The public API is `check(librustdoc_path, tidy_ctx)`. Helpers are `compare_themes_from_files` and `compare_themes`. It compares `html/static/css/rustdoc.css` with `html/static/css/noscript.css`.

## Control Flow

`check` reads both CSS files and invokes comparison for `light` and `dark`. `compare_themes_from_files` searches each file for `/* Begin theme: <name>` markers and reports duplicate theme blocks. `compare_themes` zips subsequent lines until matching end markers, allowing the expected selector difference between JS and noscript modes, and reports the first content mismatch.

## Dependencies

The module depends on filesystem reads, tidy diagnostics, and the marker conventions inside rustdoc CSS files.

## Integration Points

`main.rs` passes `src/librustdoc` to this check. It protects rustdoc HTML rendering behavior when JavaScript is disabled.

## Risks

The comparison is line-oriented and marker-dependent. Reordering, whitespace changes, or changing selector conventions can cause false positives unless both CSS files and this checker are updated together.

## Test and Build Signals

`x test tidy` reports duplicate theme markers or the first line mismatch between `noscript.css` and `rustdoc.css` for each theme.
