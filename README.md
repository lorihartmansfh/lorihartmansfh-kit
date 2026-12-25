# lorihartmansfh-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m lorihartmansfh_kit.cli --help
```

```python
from lorihartmansfh_kit.core import LorihartmansfhTool

tool = LorihartmansfhTool()
print(tool)
```

## Layout

```
lorihartmansfh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 lorihartmansfh
