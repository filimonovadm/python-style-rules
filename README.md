<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="python-style-rules: my Python style as a rule file for AI coding agents">
</picture>

## Why

An AI agent does not know how you like your Python code. You correct the quotes and the line breaks,
and in the next session you correct them again.

This repository keeps the style in one file, [python-style.md](python-style.md). The agent reads it in
every session and writes the code that way from the start. It is PEP 8 plus my own rules, for example
how to wrap a long call:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/calls-dark.svg">
  <img src="assets/calls-light.svg" width="100%" alt="Three ways to wrap a call at 79 characters: on one line if it fits; if not, all arguments on the second line; if that is too long, one argument per line with a comma after the last one">
</picture>

## Install

For Claude Code, in all your projects:

```sh
git clone https://github.com/filimonovadm/python-style-rules ~/Projects/python-style-rules
mkdir -p ~/.claude/rules
ln -s ~/Projects/python-style-rules/python-style.md ~/.claude/rules/python-style.md
```

For other agents, add the text of `python-style.md` to `AGENTS.md`.

To check quotes, line length, imports and logging, copy [ruff.toml](ruff.toml) to your project and
run `ruff check`.

If your style is different, fork the repository and change the rules.
