# Python Project Copier Template

A modern Python project template using [Copier](https://copier.readthedocs.io/) with best-in-class tooling for 2025.

## Features

This template generates Python projects with:

- **[uv](https://docs.astral.sh/uv/)** - Ultra-fast Python package and environment manager
- **[pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)** - Type-safe configuration from TOML files and environment variables
- **[direnv](https://direnv.net/)** - Automatic environment activation when entering the project directory
- **[loguru](https://github.com/Delgan/loguru)** - Elegant and powerful logging
- **Modern tooling**: ruff (linting/formatting), mypy (type checking), pytest (testing)
- **Clean project structure** with `src/` layout
- **Configuration management** from `config/` directory with TOML format

## Prerequisites

1. Install [uv](https://docs.astral.sh/uv/):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. Install [Copier](https://copier.readthedocs.io/):
   ```bash
   uv tool install copier
   ```

3. Install [direnv](https://direnv.net/) (optional but recommended):
   ```bash
   # macOS
   brew install direnv

   # Then add to your shell config (~/.bashrc, ~/.zshrc, etc.):
   eval "$(direnv hook bash)"  # or zsh, fish, etc.
   ```

## Usage

### Create a New Project

```bash
# Using local template
copier copy path/to/python-project-copier-template my-new-project

# Or from Git repository (once published)
copier copy gh:yourusername/python-project-copier-template my-new-project
```

You'll be prompted for:
- Project name (must be a valid Python identifier)
- Project description
- Author name and email
- Python version (3.11, 3.12, or 3.13)
- Whether to include GitHub Actions CI

### Set Up Generated Project

```bash
cd my-new-project

# Install dependencies
uv sync

# Configure settings
cp config/settings.toml.example config/settings.toml
# Edit config/settings.toml with your settings

# Set up environment variables
cp .env.example .env
# Edit .env with environment-specific values

# Enable direnv (if installed)
direnv allow

# Run the project
uv run python -m your_project_name
```

## Generated Project Structure

```
your-project/
├── config/
│   └── settings.toml.example      # Configuration template
├── src/
│   └── your_project_name/
│       ├── __init__.py
│       ├── __main__.py             # Entry point for python -m
│       ├── main.py                 # Main application logic
│       └── settings.py             # Settings management
├── tests/
│   ├── __init__.py
│   ├── conftest.py                 # Pytest fixtures
│   └── test_main.py                # Example tests
├── .envrc                          # direnv configuration
├── .env.example                    # Environment variables template
├── .gitignore                      # Comprehensive Python .gitignore
├── pyproject.toml                  # Project configuration with uv
└── README.md                       # Project documentation
```

## Configuration Management

The generated projects use a two-layer configuration system:

1. **Base configuration** (`config/settings.toml`): TOML file with default settings
2. **Environment overrides**: Environment variables with `PROJECTNAME_` prefix

Example:
```bash
# Override settings via environment
export MYPROJECT_DEBUG=true
export MYPROJECT_LOG_LEVEL=DEBUG
```

## Updating Projects

One of Copier's best features is the ability to update projects when the template changes:

```bash
cd my-existing-project
copier update
```

This will:
- Show you what has changed in the template
- Let you selectively apply updates
- Preserve your project customizations

## Customizing the Template

To modify this template for your needs:

1. Edit `copier.yml` to add/remove questions
2. Modify files in `template/` directory
3. Use Jinja2 syntax (`{{ variable }}`) for dynamic content
4. Files with `.jinja` extension will have the extension removed in generated projects

## Development

To test the template:

```bash
# Generate a test project
copier copy . /tmp/test-project

# Test the generated project
cd /tmp/test-project
uv sync
uv run pytest
```

## Why This Stack?

- **uv**: 10-100x faster than pip, handles Python versions and dependencies
- **pydantic-settings**: Type-safe configuration with validation and IDE support
- **direnv**: Automatic environment activation, never forget to activate your venv
- **loguru**: Beautiful logs with minimal configuration
- **TOML config**: Human-readable configuration format, Python 3.11+ standard
- **Copier**: Template updates, unlike Cookiecutter's one-time generation

## License

[Your License Here]

## Contributing

Contributions welcome! Please open an issue or PR.

## Author

[Your Name]
