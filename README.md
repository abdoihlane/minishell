# Minishell — command-line interpreter

The later collaborative minishell implementation from the 1337 / 42 Common Core. It explores how a shell turns text input into commands, handles environment variables and connects processes through Unix file descriptors.

## Features and architecture

```text
readline → tokenizer → parser / expansion → command list
                                        → builtins / execution → result
```

- Quoting, variable expansion, tokenization and syntax handling.
- Pipelines and input/output redirections.
- Built-ins including `echo`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.
- Process execution, executable-path lookup and Unix signal handling.

## Build and run

Requires Linux/POSIX, GNU Make, a C compiler and GNU Readline development headers.

```sh
sudo apt install build-essential libreadline-dev
cd final_minishill
make re
./minishell
```

Try these at the prompt:

```sh
echo "hello world"
pwd
echo "$HOME"
ls | wc -l
```

This is an educational shell rather than a complete Bash replacement.

## Source tour

Inside [final_minishill](final_minishill): `tokenizer/`, `parser/`, `execution/`, `builtins/`, `utils/`, and the bundled `libft/` support library.

**Collaborators:** [Abderrahmane Habibi Ihlane](https://github.com/abdoihlane) and [Salaheddine](https://github.com/salaheddine-h). Existing shared contributions are preserved.
