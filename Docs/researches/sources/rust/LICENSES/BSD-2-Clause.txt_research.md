# Research: sources/rust/LICENSES/BSD-2-Clause.txt

## Purpose

`BSD-2-Clause.txt` stores the BSD 2-Clause license template. It supports components or third-party notices that use the simple permissive BSD form, with conditions for preserving copyright/license text in source and binary redistribution.

## Important APIs/Data Structures

The document consists of a copyright placeholder, two redistribution conditions, and a warranty/liability disclaimer. The first condition applies to source redistribution. The second applies to binary redistribution through documentation or other materials.

## Control Flow

The legal flow is direct: redistribution and modification are allowed, then the redistributor checks whether source or binary form is being distributed and preserves the required notice material. The disclaimer applies after those permissions and conditions.

## Dependencies

The text is standalone. Its integration depends on external metadata that associates a file, crate, or bundled component with BSD-2-Clause. The placeholders indicate this file is canonical license boilerplate rather than a component-specific notice.

## Integration Points

License collection and packaging tools can include this file when producing license bundles. In this workspace, the `collect-license-metadata` and `generate-copyright` tools named in `Cargo.toml` are natural integration points for license texts like this one.

## Risks

The main risk is losing or modifying the required notice/disclaimer wording. Because BSD-2-Clause is short, even small edits can affect scanner recognition. Component-specific copyright owners must still be tracked elsewhere; this template does not identify the actual covered code.

## Test/Build Signals

No Rust build depends on executing this file. Relevant signals are license scanner recognition, packaged license bundle contents, and review that any component claiming BSD-2-Clause has matching copyright attribution outside or alongside this template.
