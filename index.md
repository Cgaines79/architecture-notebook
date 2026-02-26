# Architecture Notebook
## Overview
A tiny Python calculator with a CLI wrapper.
## Components
- `calculator/core.py`: arithmetic functions
- `calculator/cli.py`: argparse + dispatch to core
- `calculator/__main__.py`: enables `python -m calculator`
## Decisions
- Keep core logic pure and easy to unit test.
- Keep CLI thin (parse + route + print).