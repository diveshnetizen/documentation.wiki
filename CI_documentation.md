# Continuous Integration (CI) Setup Guide

## Overview

This guide provides steps to set up Continuous Integration (CI) using pre-commit hooks in your development environment. The pre-commit hooks will automatically check for issues in your code before committing, ensuring code quality and consistency.

## Prerequisites

- Ensure that you have Python installed on your system.
- Set up a virtual environment for your project.

## Step 1: Install `pre-commit`

First, you need to install the `pre-commit` package in your Python environment:

```bash
pip install pre-commit
```

Alternatively, you can add `pre-commit` to your `requirements.txt` or `Pipfile` to ensure it's installed in your environment.

## Step 2: Create the `.pre-commit-config.yaml` File

Create a `.pre-commit-config.yaml` file in the root of your repository with the following content:

```yaml
fail_fast: true

exclude: |
  (?x)^(
    crates/red_knot_module_resolver/vendor/.*|
    crates/ruff_linter/resources/.*|
    crates/ruff_linter/src/rules/.*/snapshots/.*|
    crates/ruff/resources/.*|
    crates/ruff_python_formatter/resources/.*|
    crates/ruff_python_formatter/tests/snapshots/.*|
    crates/ruff_python_resolver/resources/.*|
    crates/ruff_python_resolver/tests/snapshots/.*|
    crates/red_knot_workspace/resources/.*
  )$

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: debug-statements
      - id: name-tests-test
      - id: requirements-txt-fixer

  - repo: https://github.com/asottile/setup-cfg-fmt
    rev: v2.5.0
    hooks:
      - id: setup-cfg-fmt

  - repo: https://github.com/asottile/reorder-python-imports
    rev: v3.13.0
    hooks:
      - id: reorder-python-imports
        exclude: ^(pre_commit/resources/|testing/resources/python3_hooks_repo/)
        args: [--py39-plus, --add-import, 'from __future__ import annotations']

  - repo: https://github.com/asottile/add-trailing-comma
    rev: v3.1.0
    hooks:
      - id: add-trailing-comma

  - repo: https://github.com/asottile/pyupgrade
    rev: v3.17.0
    hooks:
      - id: pyupgrade
        args: [--py39-plus]

  - repo: https://github.com/hhatto/autopep8
    rev: v2.3.1
    hooks:
      - id: autopep8

  - repo: https://github.com/PyCQA/flake8
    rev: 7.1.1
    hooks:
      - id: flake8

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.1
    hooks:
      - id: mypy
        additional_dependencies: [types-pyyaml]
        exclude: ^testing/resources/

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.6
    hooks:
      - id: ruff-format
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]
        types_or: [python, pyi]
        require_serial: true
```

## Step 3: Install Pre-Commit Hooks

Once the `.pre-commit-config.yaml` file is in place, install the hooks by running:

```bash
pre-commit install
```

This command sets up the pre-commit hook to run automatically on every `git commit`.

## Step 4: Recommended VSCode Extensions

For users who use Visual Studio Code, it's recommended to install the following extensions to enhance your development experience:

1. **Python**: Provides rich support for Python development, including IntelliSense, linting, debugging, and more.
2. **Prettier - Code formatter**: A powerful code formatter that integrates well with pre-commit hooks.
3. **EditorConfig for VS Code**: Helps maintain consistent coding styles between different editors and IDEs.
4. **RUFF and PEP8

## Conclusion

By setting up pre-commit hooks, you ensure that code quality checks are performed automatically before every commit. This reduces errors in your codebase and helps maintain consistency across the project.

---