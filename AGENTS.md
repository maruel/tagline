# agents-file-index

## Development

- Target Python 3.10 or later.
- When changing tracked files or their topic lines, run
  `python3 update_agents_file_index.py` to regenerate file indexes.

## Validation

Run these checks before submitting changes:

```bash
ruff check .
pylint .
actionlint .github/workflows/ci.yml
python3 update_agents_file_index.py --check
```

## File index

[AGENTS_INDEX.md](AGENTS_INDEX.md) maps source files to their topics; nested
`AGENTS_INDEX.md` files cover large subdirectories. Read it to choose which files to open
before you list directories or search the repository.
