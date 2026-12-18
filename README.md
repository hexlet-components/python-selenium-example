<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-selenium-example">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Тестирование на Python с Selenium

[![CI](https://github.com/hexlet-components/python-selenium-example/actions/workflows/pyci.yml/badge.svg)](https://github.com/hexlet-components/python-selenium-example/actions/workflows/pyci.yml)
[![Check](https://github.com/hexlet-components/python-selenium-example/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/python-selenium-example/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-selenium-example), образовательного проекта.

## Requirements

- Linux/Macos/WSL
- Python 3.14+
- uv
- Make

### Links

This project was built using these tools:

| Tool                                 | Description                                                             |
| ------------------------------------ | ----------------------------------------------------------------------- |
| [uv](https://docs.astral.sh/uv/)     | "An extremely fast Python package and project manager, written in Rust" |
| [Pytest](https://pytest.org)         | "A mature full-featured Python testing tool"                            |
| [ruff](https://docs.astral.sh/ruff/) | "An extremely fast Python linter and code formatter, written in Rust"   |

---

### Setup

```bash
make install
```

### Examples

```bash
make run-basic-selenium-demo
make run-corner-cases-demo
```

### Run tests

```bash
make test
```
