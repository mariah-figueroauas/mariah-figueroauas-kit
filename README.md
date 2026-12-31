# mariah-figueroauas-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m mariah_figueroauas_kit.cli --help
```

```python
from mariah_figueroauas_kit.core import MariahFigueroauasTool

tool = MariahFigueroauasTool()
print(tool)
```

## Layout

```
mariah_figueroauas_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 mariah-figueroauas
