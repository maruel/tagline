# AGENTS_INDEX.md File Index

A generated source-file map for coding agents.

`agents-file-index` maintains generated `AGENTS_INDEX.md` files that map each
source file to its topics. Coding agents read the index instead of
listing directories or searching the whole repository. `AGENTS.md` keeps only
how to work in the repository and points agents to `AGENTS_INDEX.md`.

The [script in this repository](https://github.com/maruel/tagline/blob/main/update_agents_file_index.py)
is the canonical source. Make improvements here first, then copy the same script
to repositories that use it and refresh their indexes when needed.

## Requirements

- Python 3.10 or later
- Git

## Use

Run the updater after adding a file or changing its topic line:

```bash
python3 update_agents_file_index.py
```

CI uses check mode, which reports stale indexes without modifying files:

```bash
python3 update_agents_file_index.py --check
```

The working directory selects which indexes to update: running from the root
updates every index, while running from a subdirectory updates indexes in that
subtree. A scoped run can leave parent indexes stale; run from the root to
refresh or check the whole repository. The working directory must be inside the
repository containing the script, and its subtree must contain an
`AGENTS_INDEX.md`.

## Opt in a directory

Create an `AGENTS_INDEX.md` whose first line is a heading that lists the
directory's topics:

```markdown
# HTTP handlers, middleware, server wiring
```

The updater discovers non-ignored `AGENTS_INDEX.md` files, indexes tracked and
non-ignored untracked files below each one, and rewrites everything below the
heading. A nested `AGENTS_INDEX.md` makes its directory a separate scope: the
parent index lists the nested `AGENTS_INDEX.md` with its heading instead of the
files below it.

The updater warns when an index has more than 80 entries, at least 10 of them in
subdirectories, and at least 5 under one top-level subdirectory. Create an
`AGENTS_INDEX.md` in each directory it names to split the index.

The root `AGENTS.md` must link the root `AGENTS_INDEX.md`
(`[AGENTS_INDEX.md](AGENTS_INDEX.md)`); the updater fails otherwise. Word the
section to fit the repository, for example:

```markdown
## File index

[AGENTS_INDEX.md](AGENTS_INDEX.md) maps source files to their topics; nested
`AGENTS_INDEX.md` files cover large subdirectories. Read it to choose which files to open
before you list directories or search the repository.
```

Add glob patterns to `.agents-index-ignore` to exclude files from indexes.
Patterns are relative to the directory containing the ignore file and apply to
its descendants. Nested ignore files add exclusions to those inherited from
their parents; they cannot override a parent exclusion.

Topics come from the first applicable comment near the start of a source file.
Files without a supported comment convention are skipped. Supported files
without a topic line cause the updater to fail. Put Python topics before inline
script metadata, Markdown topics before the first front-matter field, and Go
topics above the package doc comment: a `Package x` or `Command x` line is
rejected.

## Example

See the root [AGENTS_INDEX.md](AGENTS_INDEX.md?plain=1) for a current generated
index.