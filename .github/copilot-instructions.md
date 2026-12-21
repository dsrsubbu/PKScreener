# PKScreener Repository Instructions

## Repository Rules

- Follow `AGENTS.md`: verify claims against code or documentation before changing behavior, prefer the smallest root-cause fix, and state uncertainty when evidence is incomplete.
- Python 3.12 is the project target. Use the existing package layout and public entry points rather than introducing a separate application structure.
- Do not commit credentials or local runtime data. `.env.dev`, `pkscreener.ini`, generated results, caches, models, wheels, and downloaded data are commonly local or ignored artifacts.

## Setup and Commands

Install the runtime and development dependencies from the repository root:

```powershell
pyenv shell 3.12.10
python -m venv --clear .venv
& .\.venv\Scripts\python.exe -m pip install --upgrade pip
& .\.venv\Scripts\python.exe -m pip install -r requirements.txt
& .\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
& .\.venv\Scripts\python.exe -m pip install --editable .
```

The virtual-environment commands above are the Windows 3.12 setup used by this repository. If `py` and `pyenv` are unavailable but `.venv` exists, use `.venv\Scripts\python.exe` for every Python command instead.

TA-Lib is required for normal technical analysis. On Windows, setup.py has a bundled CPython 3.12 wheel; on Linux/macOS, install TA-Lib using the repository script or documented platform procedure before running the application.

Run the CLI or bot directly:

```powershell
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenercli
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenerbot
```

The module forms are preferred for direct source runs because they initialize the package and CLI argument globals through `pkscreener/pkscreenercli.py`. The bare `pkscreener` console entry point may exit without starting the interactive menu.

To start without Telegram registration or credentials:

```powershell
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenercli -a Y -t
```

`-a Y` accepts the startup Terms of Service/Disclaimer prompt and supplies the default answer to startup choices. `-t`/`--testbuild` starts test-build mode and bypasses the normal Telegram login prompt.

Normal interactive mode is:

```powershell
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenercli
```

Normal mode can prompt for the Telegram UserID and OTP. Do not place credentials in repository files or in shell history/instruction files.

For this fork's credential-free self-hosted mode:

```powershell
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenercli -a Y --selfhosted
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenerbot
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenerbot --selfhosted
```

`--selfhosted` disables upstream Telegram/OTP and subscription checks. Keep bot credentials only in a local repository-root `.env.dev` or process environment:

```dotenv
PKSCREENER_SELF_HOSTED=1
SUBSCRIPTION_ENABLED=0
CHAT_ID=your_channel_id
TOKEN=your_bot_token
chat_idADMIN=your_admin_user_id
```

Never commit `.env.dev` or report secret values. A template without credentials is available at `pkscreener/.env.dev.example`. Direct bot startup reads repository-root `.env.dev` first.

The volume-ratio prompt is a normal scanner prompt, not a freeze or Telegram prompt. Enter a positive number such as `2.5` and press Enter, or include it in a non-interactive scanner option:

```powershell
& .\.venv\Scripts\python.exe -m pkscreener.pkscreenercli -a Y --selfhosted -o "X:12:9:2.5:" -e
```

Run tests from the repository root:

```powershell
# Full suite
& .\.venv\Scripts\python.exe -m pytest test/ -v

# One test file
& .\.venv\Scripts\python.exe -m pytest test/ScreeningStatistics_test.py -v

# One test class or test method
& .\.venv\Scripts\python.exe -m pytest test/ScreeningStatistics_test.py::TestBreakoutValidation -v
& .\.venv\Scripts\python.exe -m pytest test/ScreeningStatistics_test.py::TestBreakoutValidation::test_breakout_detected -v

# Coverage run matching the project workflow
& .\.venv\Scripts\python.exe -m pytest -vv --durations-min=0.005 --cov-config=.coveragerc --durations=0
```

pytest discovers files matching `*_test*.py` under `test/`, as configured in `test/pytest.ini`. CI also uses `-tb=short` for a focused menu and data-freshness set.

Lint and format checks:

```powershell
& .\.venv\Scripts\python.exe -m ruff check pkscreener test

# High-signal Flake8 check from CONTRIBUTING.md
& .\.venv\Scripts\python.exe -m flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics

# Existing repository-wide advisory check
& .\.venv\Scripts\python.exe -m flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
```

Build distributions with:

```powershell
& .\.venv\Scripts\python.exe setup.py clean build sdist bdist_wheel
```

## Architecture

- `pkscreener/pkscreenercli.py` parses arguments and starts the CLI lifecycle. `pkscreener/pkscreenerbot.py` hosts the Telegram bot, and `pkscreener/MainApplication.py` contains application bootstrapping/refactoring.
- `pkscreener/globals.py` is the core legacy orchestrator. It owns much menu/scanner state and coordinates the main workflow, multiprocessing, downloads, results, backtests, and notifications.
- `pkscreener/classes/MenuOptions.py` defines the hierarchical menu dictionaries, colon-separated menu choices, index maps, predefined piped scans, candle period/duration maps, and `MAX_SUPPORTED_MENU_OPTION`.
- `pkscreener/classes/MenuManager.py`, `MenuNavigation.py`, `MainLogic.py`, `ExecuteOptionHandlers.py`, `CoreFunctions.py`, `OutputFunctions.py`, and related modules are modular implementations used by the application. When changing behavior in `globals.py`, search for the corresponding implementation or alias before editing to avoid updating only the legacy wrapper.
- `pkscreener/classes/PKScanRunner.py` and `globals.py::runScanners()` coordinate worker processes and queues. `StockScreener.screenStocks()` processes one stock and must remain picklable/safe in child processes.
- `pkscreener/classes/ScreeningStatistics.py` contains the technical criteria and `validate...` methods. `Pktalib.py` wraps TA-Lib and `CandlePatterns.py` detects chart patterns.
- `Fetcher.py`, `DataLoader.py`, `AssetsManager.py`, and `PKDataService.py` handle external and cached OHLCV data. Real-time broker data and cached data have different freshness rules; inspect `StockScreener` and the data-provider tests before changing precedence.
- `Backtest.py`, `BacktestHandler.py`, `BacktestUtils.py`, and `PKMarketOpenCloseAnalyser.py` implement historical analysis. `ResultsManager.py` and `ResultsLabeler.py` format and persist scan results.
- The application integrates separately published packages: `PKDevTools` for shared runtime/data/logging utilities, `PKNSETools` for NSE/NASDAQ data, and `PKBrokers` for broker ticks and candles. Changes to their APIs belong in the sibling package or require an explicit compatibility adaptation here.
- GitHub Actions in `.github/workflows/` cover CI, builds, releases, Docker/docs, scheduled scans, Telegram alerts, and data publication. Hosted workflows generally require repository secrets and should not be treated as ordinary local test commands.

## Key Conventions

- Scan selections use colon-separated option strings such as `X:12:1` (menu, index, execute option) and may add sub-options. Piped scanners append segments with `>|`, for example `X:12:9:2.5:>|X:0:31:>|X:0:27:`. Preserve this encoding in CLI parsing and menu code.
- Scanner menu choices and execute options are code identifiers, not arbitrary labels. Add a user-facing menu entry in `MenuOptions.py`, update the supported-option boundary when applicable, implement or dispatch the criterion, and add focused tests.
- Technical validators follow names such as `validateBreakout`, `validateRSI`, and `validateVCP`, and commonly receive a pandas OHLCV DataFrame plus result dictionaries. Preserve their existing result and save-dictionary conventions.
- Multiprocessing and broker-provided hosts carry shared state through `multiprocessing.Manager` objects, queues, counters, and host-reference objects. Avoid imports or mutable module state that would behave differently across spawned worker processes.
- Tests use pytest with `MagicMock`, `patch`, pandas fixtures, and repository helpers from `asserters.py` and `sharedmock.py`. Unit tests mock network and market-data paths; integration tests may create or consume local cache/result artifacts.
- Configuration is `pkscreener/pkscreener.ini` plus environment-driven overrides such as `.env.dev`. The configuration and Telegram secrets must remain machine-local and must not be added to fixtures or documentation.
