# forgehughjxr-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m forgehughjxr_kit.cli --help
```

```python
from forgehughjxr_kit.core import ForgehughjxrTool

tool = ForgehughjxrTool()
print(tool)
```

## Layout

```
forgehughjxr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 forgehughjxr
