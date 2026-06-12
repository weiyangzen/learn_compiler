# Research: sources/rust/src/tools/error_index_generator/book_config.toml

## Purpose

Provides the mdBook configuration used when rendering the compiler error index as HTML.

## Important APIs/Data Structures

Defines book title, description, empty source directory, HTML repository URL, additional CSS/JS assets, 404 handling, and search settings such as result limit and boost weights.

## Control Flow

`main.rs` loads this config string, overrides `build.build_dir`, constructs chapters in memory, and invokes mdBook build.

## Dependencies

Consumed by `mdbook_driver::Config::from_str`; references `error-index.css`, `error-index.js`, and `redirect.js` assets expected in the tool directory/output.

## Integration Points

Controls the generated `doc/error_codes` HTML layout and search behavior for the error index.

## Risks

Misconfigured paths or search settings can affect published docs. The empty `src` is intentional because chapters are generated programmatically.

## Test/Build Signals

Signals appear when `render_html` fails to parse config or mdBook cannot find referenced static assets during the documentation build.
