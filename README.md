# nicole-careyrwne-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m nicole_careyrwne_kit.cli --help
```

```python
from nicole_careyrwne_kit.core import NicoleCareyrwneTool

tool = NicoleCareyrwneTool()
print(tool)
```

## Layout

```
nicole_careyrwne_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 nicole-careyrwne
