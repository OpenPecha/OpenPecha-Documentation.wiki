## General

- use [_OpenPecha Project Template_](https://github.com/OpenPecha/openpecha-project-template/generate) to create new project.
- `python` version >= `3.8`
- all project should be python installable `python package`.
  - [Packaging Python Projects](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
  - [Packages and Importing modules](https://docs.python.org/3/tutorial/modules.html#packages)
- `pre-commit` to ensure every code changes are following OpenPecha's code quality standards.

## Coding Style

- [`Black`](https://github.com/psf/black) (code formatter)
- [`flake8`](https://github.com/PyCQA/flake8) (linter)
- [`mypy`](https://github.com/python/mypy) (static type checker)

## Documentation

- [pydocsstyle](https://github.com/PyCQA/pydocstyle)
- [Google Style Python Docstring](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)

## Testing

- [`pytest`](https://github.com/pytest-dev/pytest) (unit test)
- [`coverage.py`](https://github.com/nedbat/coveragepy) (test coverage should be above 80%)

## Project Setup

### Setup Environment

1. Create environment

```bash
python3 -m venv .venv
```

2. Activate environment

   1. Mac/Linux

   ```bash
   source .venv/bin/activate
   ```

   2. Window

   ```cdm
    .\venv\Scripts\activate
   ```

### Installing project

```bash
pip install -U pip
pip install -e .
pip install .[dev]
pre-commit install
```

Note: `zsh` users need to escape `[]`, like `\[dev\]`

### Testing

```bash
pytest
coverage run -m pytest
coverage report -m
```

## Add Dependencies

```python
[project]
...
dependencies = [
  "openpecha>=0.8.21",
  "antx>=0.1.4",
]
```