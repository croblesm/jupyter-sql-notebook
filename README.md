# Customer Sales Analysis — AdventureWorksLT2022

Jupyter notebook demo that queries a SQL Server database **two ways** in VS Code:

1. **Python cells** — using `mssql-python` with the Jupyter kernel (Rich tables, Matplotlib charts)
2. **SQL cells** — executed directly by the MSSQL extension's built-in SQL kernel

## Prerequisites

| Tool | Install |
|------|---------|
| **Python 3.13+** | `brew install python@3.13` |
| **uv** (Python package manager) | `brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| **VS Code** | [code.visualstudio.com](https://code.visualstudio.com/) |
| **Jupyter extension** (bundle) | [marketplace link](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) — includes Jupyter Keymap, Notebook Renderers, Slide Show, and Cell Tags |
| **MSSQL extension v1.41+** | [marketplace link](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) — provides the SQL kernel for notebooks |
| **SQL Server** | Running locally on port `1434` with the [**AdventureWorksLT2022**](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure) sample database |

> **Why two extensions?** The **Jupyter** extension gives VS Code the ability to open and run `.ipynb` notebooks with a Python kernel. The **MSSQL** extension adds a **SQL kernel** to the notebook kernel picker, so you can run T-SQL cells directly against a SQL Server connection — no Python needed.

## Quick Start

### 1. Create the environment and install dependencies

```bash
uv sync
```

This single command:
- Creates a `.venv/` virtual environment in the project folder
- Installs all packages listed in `pyproject.toml` (`mssql-python`, `pandas`, `matplotlib`, `rich`, etc.)
- Generates a `uv.lock` file that pins exact versions

### 2. Configure the database connection

Copy the example environment file and fill in your SQL Server password:

```bash
cp .env.example .env
```

Then edit `.env` and replace `<your-password>` with your actual password. The file uses **ODBC-style keywords** (required by `mssql-python`):

```
SQL_CONNECTION_STRING="Server=localhost,1434;Database=AdventureWorksLT2022;UID=sa;PWD=<your-password>;Encrypt=yes;TrustServerCertificate=yes"
```

> **Important:** Do _not_ use ADO.NET-style keywords like `Data Source`, `Initial Catalog`, `User ID`, or `Password` — the `mssql-python` driver will reject them.

### 3. Open the notebook and select the kernel

Open `SQLNotebook-demo.ipynb` in VS Code.

#### Part 1 — Python cells (Jupyter kernel)
1. Click the **kernel picker** (top-right of the notebook)
2. Select **Python Environments…**
3. Choose **jupyter-base (.venv)** — the starred/recommended one inside this project folder
4. Run cells in Part 1 from top to bottom

#### Switching kernels mid-notebook

A single notebook can only have **one active kernel at a time**. When you reach Part 2, you need to switch from the Python kernel to the SQL kernel:

1. Click the **kernel picker** (top-right) — it will show the currently active Python environment
2. Select **MSSQL kernel** from the list
3. VS Code will prompt you to pick a connection profile; choose your SQL Server instance and the **AdventureWorksLT2022** database

From this point on, every cell you run uses T-SQL — no Python wrapping needed. To go back to Python, repeat the process and select the Python environment again.

#### Part 2 — SQL cells (MSSQL kernel)
1. After switching to the **MSSQL kernel** (see above), connect to your SQL Server (e.g. **LocalDev** profile → `AdventureWorksLT2022`)
2. Run the SQL cells in Part 2 — results appear as plain tables directly in the notebook

## Common UV Commands

| What you want to do | Command |
|---|---|
| Install all dependencies | `uv sync` |
| Add a new package | `uv add <package>` |
| Add a dev-only package | `uv add --dev <package>` |
| Remove a package | `uv remove <package>` |
| Run a script with the venv | `uv run python script.py` |
| Recreate the environment from scratch | `rm -rf .venv uv.lock && uv sync` |

## Project Structure

```
├── .env.example                # Template — copy to .env and add your password
├── .env                        # Your actual connection string (not committed to git)
├── .gitignore
├── .python-version             # Pins the Python version
├── pyproject.toml              # Project metadata and dependencies
├── uv.lock                     # Locked dependency versions
├── SQLNotebook-demo.ipynb      # Main demo notebook (Python + SQL)
└── .venv/                      # Virtual environment (created by uv sync)
```

## Troubleshooting

**Kernel not found / wrong interpreter**
→ Make sure you select the `.venv` Python from this folder, not the system Python.

**`ConnectionStringParseError: Unknown keyword`**
→ Your `.env` is using ADO.NET-style keys. Use ODBC-style: `Server`, `Database`, `UID`, `PWD`, `TrustServerCertificate`.

**`ModuleNotFoundError` when running a cell**
→ Run `uv sync` in the terminal to reinstall dependencies.

**Connection string changes not taking effect**
→ Restart the kernel (⟲ button in the toolbar) so `load_dotenv()` picks up the new `.env` values.

**SQL cells give `SyntaxError`**
→ You're running SQL cells with the Python kernel. Switch to the **MSSQL kernel** first.

**Environment is broken**
→ Delete and recreate it:
```bash
rm -rf .venv uv.lock
uv sync
```
