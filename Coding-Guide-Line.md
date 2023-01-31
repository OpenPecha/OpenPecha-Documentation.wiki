## General
- `python` version >= `3.8`
- all project should be python installable `python package` [Intermediate]
	- [Packaging Python Projects](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
	 - [Packages and Importing modules](https://docs.python.org/3/tutorial/modules.html#packages)
- `pre-commit` to block changes that are not following the openpecha's code quality standards
- IDE:  `vscode` with extension (optional)
## Coding Style
- `Black` (code formatter)
- flake8 (linter)
- mypy (static type checking)  [Intermediate]

## Documentation
- [pydocsstyle](https://github.com/PyCQA/pydocstyle) 
- google docs string

## Testing
- pytest (unit test)
- coverage.py (test coverage should be above)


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

3. Upgrade Pip
```bash
pip install -U pip
```

### Adding Dependencies
```python
[project]
...
dependencies = [
  "openpecha>=0.8.21",
  "antx>=0.1.4",
]
```

### Installing project
```bash
pip install -e .
pip install .[dev]
```

Note: `zsh` users need to escape `[]`, like `\[dev\]`

### Testing
```bash
pytest
```

### Install pre-commit
```bash
pre-commit install
```