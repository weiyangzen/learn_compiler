# Research: sources/mold/third-party/zstd/contrib/gen_html/gen_html.cpp

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/gen_html/gen_html.cpp`
- **Purpose / symbols:** C++ parser/generator that converts annotated comment blocks in `zstd.h` into HTML manual sections. Key helpers are `trim()`, `get_lines()`, `print_line()`, and the `main()` loop that interprets `/*!`, `/**`, `/*=`, and typedef blocks differently.
- **Dependencies / role / risks / notes:** Depends only on standard C++ IO/containers and the comment conventions embedded in `zstd.h`. Integration role is doc tooling, but it implicitly defines which source annotations are considered public manual content. Risk is parser brittleness: it is line-oriented and convention-driven, not a real C parser.
