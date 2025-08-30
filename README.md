# Conda Environment Helper Suite for Zsh

## Overview

This project provides a robust set of Zsh shell functions and aliases to streamline the management of Conda environments. The suite enables fast creation, activation, deletion, listing, resetting, purging, and upgrading of Conda environments directly from your terminal, with user-friendly flags and confirmations.

### Key Features

- Create, activate, delete, and list Conda environments
- Reset, recreate, and purge environments with single commands
- Upgrade all packages in an environment
- Aliases for rapid access
- Help and force flags for safe, flexible operations

## Installation

1. **Prerequisites**
   - [Zsh](https://www.zsh.org/) shell
   - [Conda](https://docs.conda.io/en/latest/miniconda.html) (Miniconda or Anaconda)
   - Python 3 (installed via Conda)

2. **Setup**
   - Copy or symlink [`helpers/zsh/zsh_aliases`](helpers/zsh/zsh_aliases) into your shell configuration directory (e.g., `~/.zshrc.d/`).
   - Add the following line to your `.zshrc`:
     ```sh
     source /path/to/helpers/zsh/zsh_aliases
     ```
   - Restart your terminal or reload your Zsh configuration:
     ```sh
     source ~/.zshrc
     ```

## Usage Guidelines

All commands support `-h`/`--help` for usage info and `-f`/`--force` to skip confirmation prompts (where applicable).

### Main Functions & Aliases

#### Create Environment
```sh
cc_create myenv
cc_mk myenv
cc_create .
```
Creates a new Conda environment named `myenv` (or current directory name with `.`).

#### Activate Environment
```sh
cc_activate myenv
cc_ac myenv
cc_activate .
```
Activates the specified environment.

#### Delete Environment
```sh
cc_delete myenv
cc_rm myenv
cc_delete -f myenv
```
Deletes the specified environment. Use `-f` to skip confirmation.

#### List Environments
```sh
cc_list
cc_ls
```
Lists all Conda environments.

#### Activate Base Environment
```sh
cc_base
cc_b
```
Activates the base Conda environment.

#### Reset Environment (delete, create, activate)
```sh
cc_reset myenv
cc_rs myenv
```

#### Recreate Environment (delete + create)
```sh
cc_recreate myenv
cc_rc myenv
```

#### Recreate & Activate Environment
```sh
cc_recreate_activate myenv
cc_rca myenv
```

#### Create & Activate Environment
```sh
cc_create_activate myenv
```

#### Purge All Environments (except base)
```sh
cc_purge
cc_p
cc_purge -f
```

#### Upgrade All Packages in Environment
```sh
cc_upgrade myenv
cc_up myenv
cc_upgrade -f myenv
```

#### About / Version
```sh
cc_about
```

## Compatibility Matrix

| Platform      | Shell | Conda Version | Python Version | Dependencies      |
|---------------|-------|---------------|---------------|-------------------|
| Linux         | Zsh   | >=4.7         | >=3.6         | Miniconda/Anaconda|
| macOS         | Zsh   | >=4.7         | >=3.6         | Miniconda/Anaconda|
| Windows (WSL) | Zsh   | >=4.7         | >=3.6         | Miniconda/Anaconda|

- **Not tested on native Windows CMD/Powershell.**
- Requires Zsh and Conda to be installed and available in `$PATH`.

## License

MIT License