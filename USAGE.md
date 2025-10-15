# Usage Guide

Complete guide for using this Python project template.

## Prerequisites

Before using this template, ensure you have the following installed:

### 1. Install uv

[uv](https://docs.astral.sh/uv/) is a fast Python package and environment manager.

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# Verify installation
uv --version
```

### 2. Install Copier

```bash
uv tool install copier

# Verify installation
copier --version
```

### 3. Install direnv (Optional but Recommended)

[direnv](https://direnv.net/) automatically activates your environment when you enter the project directory.

```bash
# macOS
brew install direnv

# Ubuntu/Debian
sudo apt-get install direnv

# Arch Linux
sudo pacman -S direnv
```

Then add to your shell configuration file (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
# For bash
eval "$(direnv hook bash)"

# For zsh
eval "$(direnv hook zsh)"

# For fish
direnv hook fish | source
```

Reload your shell after adding the hook.

## Creating a New Project

### Step 1: Run Copier

```bash
# From local template directory
copier copy /path/to/python-project-copier-template my-new-project

# Or from a Git repository (once published)
copier copy gh:yourusername/python-project-copier-template my-new-project

# Or use the current directory as the destination
copier copy /path/to/python-project-copier-template .
```

### Step 2: Answer the Prompts

You'll be asked to provide:

- **project_name**: Must be a valid Python identifier (lowercase, underscores allowed, no spaces)
  - Example: `my_awesome_project`
- **project_description**: Brief description of your project
  - Example: `A tool for processing data`
- **author_name**: Your name
- **author_email**: Your email address
- **python_version**: Choose from 3.11, 3.12, or 3.13
- **use_github_actions**: Whether to set up GitHub Actions CI (true/false)

### Step 3: Navigate to Your Project

```bash
cd my-new-project
```

## Setting Up Your New Project

### Step 1: Install Dependencies

```bash
# This creates a virtual environment and installs all dependencies
uv sync
```

This will:
- Create a `.venv` directory with a virtual environment
- Install all dependencies from `pyproject.toml`
- Install development dependencies (pytest, ruff, mypy)

### Step 2: Configure Settings

```bash
# Copy the example configuration
cp config/settings.toml.example config/settings.toml

# Edit with your preferred editor
vim config/settings.toml
# or
code config/settings.toml
# or
nano config/settings.toml
```

Edit `config/settings.toml` to customize your application settings:

```toml
app_name = "my_project"
debug = false
log_level = "INFO"

# Add your custom settings here
# [database]
# host = "localhost"
# port = 5432
```

### Step 3: Set Up Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit with your secrets and environment-specific values
vim .env
```

Edit `.env` for environment-specific overrides:

```bash
# Override TOML settings
MY_PROJECT_DEBUG=true
MY_PROJECT_LOG_LEVEL=DEBUG

# Add sensitive values (API keys, etc.)
MY_PROJECT_API_KEY=your-secret-key-here
```

### Step 4: Enable direnv

```bash
# Allow direnv to load .envrc
direnv allow
```

This will:
- Automatically activate the virtual environment when you enter the directory
- Load environment variables from `.env`
- Set up `PYTHONPATH` correctly

**Note**: If you don't have direnv, you can manually activate the environment:
```bash
source .venv/bin/activate  # Linux/macOS
# or
.venv\Scripts\activate     # Windows
```

## Running Your Project

### Run the Application

```bash
# If direnv is active or venv is activated
python -m my_project

# Or using uv directly (works without activation)
uv run python -m my_project
```

### Run Tests

```bash
# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov

# Run specific test file
uv run pytest tests/test_main.py

# Run with verbose output
uv run pytest -v
```

### Code Quality Checks

```bash
# Lint and format with ruff
uv run ruff check .
uv run ruff format .

# Fix auto-fixable issues
uv run ruff check --fix .

# Type checking with mypy
uv run mypy src
```

## Development Workflow

### Adding New Dependencies

```bash
# Add a runtime dependency
uv add requests

# Add a development dependency
uv add --dev black

# Add with version constraint
uv add "pydantic>=2.0.0"

# Remove a dependency
uv remove requests
```

### Project Structure

Your generated project will have this structure:

```
my-new-project/
├── config/
│   ├── settings.toml.example    # Template (committed to git)
│   └── settings.toml             # Your config (in .gitignore)
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── __main__.py           # Enables python -m my_project
│       ├── main.py               # Main application logic
│       └── settings.py           # Settings management
├── tests/
│   ├── __init__.py
│   ├── conftest.py               # Pytest fixtures
│   └── test_main.py              # Tests
├── .env.example                  # Template (committed to git)
├── .env                          # Your secrets (in .gitignore)
├── .envrc                        # direnv config
├── .gitignore
├── .python-version               # Python version for uv
├── pyproject.toml                # Project configuration
└── README.md
```

### Configuration Management

The project uses a two-layer configuration system:

1. **Base Configuration** (`config/settings.toml`):
   ```toml
   app_name = "my_project"
   debug = false
   log_level = "INFO"
   ```

2. **Environment Overrides** (`.env` or system environment variables):
   ```bash
   MY_PROJECT_DEBUG=true
   MY_PROJECT_LOG_LEVEL=DEBUG

   # Nested settings use double underscore
   MY_PROJECT_DATABASE__HOST=production-db.example.com
   MY_PROJECT_DATABASE__PORT=5432
   ```

Environment variables always override TOML settings.

### Logging

The project uses [loguru](https://github.com/Delgan/loguru) for logging. Configuration is in `settings.py`:

```python
from loguru import logger

logger.trace("Detailed trace message")
logger.debug("Debug information")
logger.info("General information")
logger.success("Success message")
logger.warning("Warning message")
logger.error("Error message")
logger.critical("Critical error")
```

Log level is controlled by the `log_level` setting.

## Updating Your Project from Template

One of Copier's best features is the ability to update projects when the template evolves.

### Update to Latest Template Version

```bash
cd my-existing-project

# Update from the template
copier update

# Or specify the template location
copier update --vcs-ref HEAD /path/to/template
```

Copier will:
- Show what changed in the template
- Let you review and selectively apply updates
- Preserve your customizations
- Handle conflicts intelligently

### Update to Specific Template Version

```bash
# Update to a specific git tag
copier update --vcs-ref v1.2.0
```

## Common Tasks

### Initialize Git Repository

```bash
git init
git add .
git commit -m "Initial commit from python-project-copier-template"
```

### Create a Virtual Environment Manually

If you're not using direnv:

```bash
# uv creates the venv automatically with sync
uv sync

# Activate it
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\activate     # Windows
```

### Running in Different Environments

```bash
# Development
export MY_PROJECT_DEBUG=true
uv run python -m my_project

# Production
export MY_PROJECT_DEBUG=false
export MY_PROJECT_LOG_LEVEL=WARNING
uv run python -m my_project

# Or create separate .env files
cp .env .env.dev
cp .env .env.prod
# Then: ln -sf .env.dev .env  (or .env.prod)
```

### Customize the Generated Code

After generation, feel free to:
- Add more modules in `src/my_project/`
- Add more tests in `tests/`
- Customize `pyproject.toml` with additional tools
- Add more settings in `settings.py`
- Modify `main.py` for your application logic

## Troubleshooting

### direnv not working

```bash
# Make sure hook is in your shell config
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc  # or ~/.zshrc

# Reload shell
source ~/.bashrc  # or ~/.zshrc

# Allow the directory
direnv allow
```

### Virtual environment not found

```bash
# Recreate it
rm -rf .venv
uv sync
```

### Import errors

```bash
# Make sure PYTHONPATH includes src/
export PYTHONPATH="${PWD}/src:${PYTHONPATH}"

# Or if using direnv, it's already in .envrc
direnv allow
```

### Settings not loading

```bash
# Check config file exists
ls -la config/settings.toml

# Check environment variable
echo $MY_PROJECT_CONFIG_PATH

# Verify it points to the right place
# Should be: /path/to/project/config/settings.toml
```

## Tips and Best Practices

1. **Always use `uv run`** if you're not in an activated environment
2. **Keep secrets in `.env`**, never commit to git
3. **Use `config/settings.toml`** for non-sensitive defaults
4. **Run tests before committing**: `uv run pytest`
5. **Format before committing**: `uv run ruff format .`
6. **Use type hints** and check with `uv run mypy src`
7. **Update dependencies regularly**: `uv sync --upgrade`

## Next Steps

- Read the generated `README.md` in your project
- Explore `src/my_project/main.py` and customize it
- Add your application logic
- Write tests in `tests/`
- Set up CI/CD if you enabled GitHub Actions
- Deploy your application

## Getting Help

- **uv docs**: https://docs.astral.sh/uv/
- **pydantic-settings docs**: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
- **direnv docs**: https://direnv.net/
- **loguru docs**: https://loguru.readthedocs.io/
- **Copier docs**: https://copier.readthedocs.io/
