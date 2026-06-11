# Research: sources/systemtap/testsuite/systemtap.examples/examples-index-gen.pl

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.examples/examples-index-gen.pl`
- Purpose/integration: generator for example indexes; scans `.meta` files, inserts selected metadata into SQLite table `metavirt`, and emits `index.txt`, `index.html`, `keyword-index.txt`, and `keyword-index.html`.
- Key points/risks/study: depends on Perl modules `DBI`, `HTML::Entities`, `Text::Wrap`, `File::Find`, `File::Copy`, plus `configure -V` and HTML templates; key symbols are `%scripts`, `%keywords`, `add_meta_txt`, `add_meta_html`, and `parse_meta_files`; practical risks are strong environment assumptions (templates/db schema/configure script present), generated output staleness, and the script’s mix of filesystem copying and DB side effects.
