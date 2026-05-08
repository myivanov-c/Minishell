<div align="center">

# minishell

**A Fully Functional UNIX Shell**

Built from scratch in C with readline

![42 School](https://img.shields.io/badge/42-School-000?style=flat&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/Language-C-blue)

</div>

---

## Overview

**minishell** implements a fully functional UNIX shell, replicating core **bash** behavior from the ground up.

The shell handles **command parsing** with a recursive-descent command tree, supports **pipes**, **logical operators**, **redirections**, **heredocs**, **wildcard expansion**, and all mandatory **built-in commands** — with proper signal handling and environment management throughout.

Built entirely in **C** using a custom **libft** library and the **readline** library for interactive input.

---

## Features

### Core Shell

- **Interactive Prompt** — readline-powered input with command history
- **Pipes** — chain commands with `|`, connecting stdout to stdin
- **Logical Operators** — `&&` and `||` with short-circuit evaluation
- **Parentheses** — group commands to control execution order
- **Redirections** — input `<`, output `>`, append `>>`, and heredoc `<<`
- **Environment Variables** — `$VAR` expansion in commands and arguments
- **Exit Status** — `$?` expands to the last command's exit code
- **Wildcard Expansion** — `*` pattern matching in the current directory
- **Quote Handling** — single quotes (literal) and double quotes (partial expansion)
- **Signal Handling** — `Ctrl+C`, `Ctrl+D`, and `Ctrl+\` behave like bash

### Built-in Commands

| Command | Description |
|:--------|:------------|
| **echo** | Print arguments to stdout, with `-n` flag support |
| **cd** | Change the current working directory |
| **pwd** | Print the current working directory |
| **export** | Set or list environment variables |
| **unset** | Remove environment variables |
| **env** | Display the current environment |
| **exit** | Terminate the shell with an optional exit code |

---

## Getting Started

### Requirements

- **macOS** or **Linux**
- **GCC**
- **Make**
- **readline** library

### Build & Run

```bash
# Clone the repository
git clone https://github.com/myivanov-c/minishell.git
cd minishell

# Compile
make

# Run
./minishell
```

### Other Make Targets

```
make clean    # Remove object files
make fclean   # Remove object files and executable
make re       # Full rebuild
```

---

## Usage Examples

```bash
# Pipes and redirections
ls -la | grep ".c" > output.txt

# Logical operators with parentheses
(cd src && ls) || echo "failed"

# Heredoc
cat << EOF
Hello from minishell
EOF

# Variable expansion and wildcards
export NAME="world"
echo "Hello $NAME" && ls *.c

# Chaining built-ins
export PATH="/usr/bin:$PATH" && echo $PATH
```

---

## Architecture

```
minishell/
├── minishell.c              # Entry point & main loop
├── minishell.h              # Core structures & prototypes
├── get_cmdtree/             # Parsing & tokenization
│   ├── parse_line.c         # Recursive-descent parser
│   ├── tokenize.c           # Lexical analysis
│   ├── here_doc.c           # Heredoc handling
│   └── get_cmdtree.c        # Parse pipeline orchestrator
├── token_utils/             # Token manipulation
│   ├── fill_token_flags.c   # Quote flag tracking
│   ├── split_token.c        # Whitespace-aware splitting
│   └── get_argv_tokenlst.c  # Token-to-argv conversion
├── exec_cmdtree/            # Execution engine
│   ├── exec_cmdtree.c       # Tree walker & dispatcher
│   ├── expand/              # Variable & wildcard expansion
│   │   ├── expand.c         # Expansion orchestrator
│   │   ├── get_expanded_env.c  # $VAR and $? expansion
│   │   └── get_expanded_wild.c # Glob pattern matching
│   └── builtins/            # Built-in commands
│       ├── builtin_echo.c   # echo
│       ├── builtin_cd.c     # cd
│       ├── builtin_pwd.c    # pwd
│       ├── builtin_export.c # export
│       ├── builtin_unset.c  # unset
│       ├── builtin_env.c    # env
│       └── builtin_exit.c   # exit
├── libft/                   # Custom C utility library
└── Makefile
```

---

## Technical Highlights

- **Command Tree:** Input is tokenized and parsed into a binary tree where internal nodes represent operators (`|`, `&&`, `||`, `()`) and leaf nodes represent simple commands. This structure naturally handles operator precedence and enables recursive execution.

- **Quote-Aware Tokenizer:** Each character carries a quote flag (`0` = unquoted, `39` = single-quoted, `34` = double-quoted), allowing the expander to selectively process variables inside double quotes while preserving literal content in single quotes.

- **Pipe & Redirection Management:** File descriptors are propagated down the command tree. Pipes connect sibling nodes, while redirections override inherited descriptors at the leaf level. All file descriptors are carefully tracked and closed to prevent leaks.

- **Heredoc Implementation:** Heredocs are collected before execution and stored as pipe file descriptors, allowing them to work correctly even inside piped or grouped command chains.

- **Signal Architecture:** A global signal variable distinguishes between interactive mode (readline) and execution mode, ensuring `Ctrl+C` prints a new prompt during input but interrupts running processes during execution.

---

<div align="center">

*Developed by [Mykyta Ivanov](https://github.com/myivanov-c)*

</div>
