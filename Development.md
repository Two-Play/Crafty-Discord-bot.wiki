# Development

## Setup

```bash
git clone https://github.com/Two-Play/Crafty-Discord-bot.git
cd Crafty-Discord-bot
python -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
```

## Tests and linters

```bash
python -m unittest                      # all tests
python -m unittest tests.test_servers_cog
coverage run -m unittest && coverage report
flake8 core tests                       # max line length 120
pylint core
lizard core                             # complexity per function
```

CI runs the tests on every push, and Codacy checks every push and pull request. Please keep the code clean:

- flake8 and pylint report nothing.
- Every file in `core` stays at a **total complexity of 20 or less** (the sum of the values `lizard` prints for
  its functions). Codacy counts larger files as complex, so split a module before it gets there.
- Docstrings are one line (Codacy enables two docstring rules that contradict each other for multi-line
  docstrings). Longer explanations go into comments.
- The dashboard CSS follows `stylelint-config-standard`, with colors as `rgb()` instead of hex values.

## Project structure

All code lives in the `core` package:

| Module | Purpose |
|--------|---------|
| `main.py` | Entry point (`python -m core`) |
| `config.py`, `env.py` | Read the environment variables into `Settings` |
| `crafty/` | Client for the Crafty REST API (HTTP layer, endpoints, helpers to read the stats) |
| `bot.py`, `errors.py` | The Discord bot and how command errors are logged and answered |
| `cogs/` | Server, backup and admin commands, autocomplete and auto stop |
| `flags.py`, `flag_store.py` | Feature flags and their file |
| `formatting.py`, `values.py` | Discord message text |
| `log.py`, `log_buffer.py` | Logging setup and the in-memory log for the dashboard |
| `cache.py` | Short-lived cache for Crafty responses |
| `web/` | The web dashboard: API endpoints, security checks, static files (`web/static/`, plain ES modules) |

`CLAUDE.md` in the repository describes the architecture in more detail.

## Contributing

1. Fork the repository and create a branch from `develop`.
2. Make your changes with tests, and run the tests and linters.
3. Open a pull request against `develop`. `master` is the release branch.

Bugs and ideas go to the [issue tracker](https://github.com/Two-Play/Crafty-Discord-bot/issues).
