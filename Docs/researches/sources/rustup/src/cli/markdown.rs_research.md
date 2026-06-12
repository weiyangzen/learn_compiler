# Research: sources/rustup/src/cli/markdown.rs

## Purpose

`markdown.rs` renders a subset of Markdown to rustup's colorable terminal. It is used for installer and uninstaller prose where source text is easier to maintain as Markdown-like blocks but output must fit terminal constraints.

## Important APIs and Data Structures

- `md()` is the public renderer for Markdown content.
- `LineWrapper` tracks indentation, margin, current column, and terminal writer.
- `LineFormatter` tracks code-block state, active attributes, current style, and parser event handling.
- `Attr` currently supports bold and foreground color attributes.

## Control Flow

`md()` creates a pulldown-cmark parser, then feeds each event to `LineFormatter`. Start and end tags adjust indentation, line breaks, and style. Text is split on whitespace and wrapped at a 79-column margin; code blocks preserve line structure with indentation. Inline code is bolded, headings are bolded, and emphasis is rendered red.

Many Markdown constructs are intentionally ignored or simplified, including tables, links, images, rules, task markers, math, and HTML.

## Dependencies

The module depends on `pulldown_cmark`, `anstyle`, standard `Write`, and `ColorableTerminal` from the process layer.

## Integration Points

`self_update.rs` calls `md()` to render pre-install, post-install, and uninstall messages. Those message templates rely on headings, paragraphs, lists, inline code, and code-like source commands that this renderer supports.

## Risks

Wrapping uses byte length rather than display width, so non-ASCII or wide characters can misalign. Unsupported Markdown constructs silently disappear or flatten. Style stack correctness matters because missed resets would bleed terminal styling into later output. The renderer writes errors with ignored results, favoring best-effort terminal output over propagation.

## Test and Build Signals

Signals include installer UI snapshots, manual terminal checks for wrapping and colors, tests with non-TTY or no-color terminals through `ColorableTerminal`, and targeted parser cases for nested emphasis, code blocks, lists, and headings.
