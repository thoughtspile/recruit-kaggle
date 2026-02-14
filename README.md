# AutoML

This project uses uv for dependency management and includes configuration for linting and formatting.

## Development Setup

### Linter and Formatter
This project uses [ruff](https://github.com/astral-sh/ruff) for both linting and formatting:

- **Linter**: Checks for code quality issues and style violations
- **Formatter**: Automatically formats code to maintain consistent style

### Commands
- `ruff check .` - Run the linter
- `ruff format .` - Format the code
- `ruff check . --fix` - Run the linter and automatically fix fixable issues
