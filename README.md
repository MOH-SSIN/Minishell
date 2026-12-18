<div align="center">

# Minishell

**A small Unix shell written in C, inspired by Bash: it parses a command line, expands variables, handles pipes and redirections, and runs programs and built-in commands.**

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square&logo=c&logoColor=white)
![School](https://img.shields.io/badge/42-1337-000000?style=flat-square)
![Library](https://img.shields.io/badge/library-GNU%20readline-lightgrey?style=flat-square)
![Features](https://img.shields.io/badge/pipes%20%7C%20redirections%20%7C%20heredoc-blueviolet?style=flat-square)
![Flags](https://img.shields.io/badge/flags-Wall%20Wextra%20Werror-orange?style=flat-square)

[Overview](#overview) ·
[Getting started](#getting-started) ·
[Features](#features) ·
[Architecture](#architecture) ·
[Structure](#project-structure)

</div>

---

## Overview

Minishell reproduces the core behavior of an interactive shell. It shows a prompt, reads a command line with `readline`, splits it into tokens, expands variables, builds a list of commands and executes them with `fork`, `execve` and `pipe`.

The project is a deep dive into processes, file descriptors, signals and parsing.

```text
minishell$ echo "Hello from minishell"
Hello from minishell
minishell$ export NAME=42
minishell$ echo $NAME "and" '$NAME'
42 and $NAME
minishell$ ls | grep main | wc -l
       2
minishell$ echo one > out.txt
minishell$ echo two >> out.txt
minishell$ cat < out.txt
one
two
minishell$ cat << EOF
> heredoc line
> EOF
heredoc line
minishell$ ls nonexistent
ls: nonexistent: No such file or directory
minishell$ echo $?
1
```

---

## Getting started

### Prerequisites

- A C compiler (`cc`)
- The GNU `readline` library. On macOS: `brew install readline` (the `makefile` finds it with `brew --prefix readline`)

### Build and run

```sh
git clone https://github.com/MOH-SSIN/Minishell.git
cd Minishell
make
./minishell
```

| Rule | Description |
| --- | --- |
| `make` | Builds `minishell` |
| `make clean` | Removes the object files |
| `make fclean` | Removes the object files and the executable |
| `make re` | Rebuilds everything |

> Minishell needs an interactive terminal. When its input is not a terminal, it exits right away.

---

## Features

| Feature | Details |
| --- | --- |
| **Prompt and history** | Interactive prompt with `readline` and a command history |
| **Executables** | Commands are searched in `PATH`, or run from a relative or absolute path |
| **Pipes** | `cmd1 \| cmd2 \| cmd3` |
| **Redirections** | `<` input, `>` output, `>>` append |
| **Here-document** | `<< DELIMITER` reads lines until the delimiter |
| **Quotes** | Single quotes keep the text literal, double quotes keep it literal except for `$` |
| **Variables** | `$VAR` expansion and `$?` for the last exit status |
| **Exit status** | The status of the last command is available through `$?` |
| **Syntax errors** | Invalid command lines such as `echo hi \| \| cat` are detected and reported without executing anything |
| **Signals** | `Ctrl-C` shows a new prompt, `Ctrl-\` is ignored, `Ctrl-D` exits the shell |
| **`SHLVL`** | The shell level is incremented when Minishell starts |

### Built-in commands

| Command | Behavior |
| --- | --- |
| `echo` | Prints its arguments |
| `cd` | Changes the current directory and updates `PWD` and `OLDPWD` |
| `pwd` | Prints the current directory |
| `export` | Creates or updates environment variables |
| `unset` | Removes environment variables |
| `env` | Prints the environment |
| `exit` | Exits the shell with an optional status |

---

## Architecture

```mermaid
flowchart LR
    A["readline<br/>command line"] --> B["Lexer<br/>tokens"]
    B --> C["Syntax check"]
    C --> D["Heredoc<br/>input"]
    D --> E["Expansion<br/>variables, quotes"]
    E --> F["Command builder<br/>argv, redirections"]
    F --> G["Executor<br/>builtins, pipes, fork + execve"]
```

| Stage | Role |
| --- | --- |
| **Lexer** | Splits the line into tokens: words, quotes, variables, pipes and redirections |
| **Syntax check** | Rejects invalid sequences of operators and unclosed quotes |
| **Heredoc** | Collects the text of every `<<` before the commands run |
| **Expansion** | Replaces variables and handles the quoting rules |
| **Command builder** | Groups the tokens into a list of commands with their arguments and redirections |
| **Executor** | Runs built-ins in the parent when there is no pipe, and uses `fork`, `pipe`, `dup2` and `execve` for the rest |

---

## Project structure

```
Minishell/
├── makefile
├── main.c                    Entry point and main loop
├── include/minishell.h       Types and prototypes
└── src/
    ├── lexer/                Tokenization
    ├── syntaxe_error/        Syntax validation
    ├── herdoc/               Here-documents
    ├── expand/               Variable expansion
    ├── prepare/              Command list construction
    ├── executor/             Execution, pipes, redirections
    │   └── builtins/         echo, cd, pwd, export, unset, env, exit
    ├── signal/               Signal handlers
    └── utils/                Environment, memory, errors, libft functions
```

---

<div align="center">

Made by [**MOH-SSIN**](https://github.com/MOH-SSIN) · 1337 / 42 Network

</div>
