# Steel CLI & Commands Reference

SteelScript (`v5.2.0`) is a simpler, Rust-inspired language (`.st`) that compiles down to native binaries. Here is the complete CLI reference.

## Project & Package Commands

| Command | Description |
| :--- | :--- |
| `steel new <name>` | Create a new Steel project (`type=Steel+Project`) |
| `steel newpackage <name>` | Create a new Steel package (`<name>-package`, `type=Steel+Package`) |
| `steel build [dir]` | Compile `files/main.st` + `[PACKAGES]` into a native binary |
| `steel run [dir]` | Build and immediately execute the compiled project binary |
| `steel get <name>` | Clone & build a published project in seconds |
| `steel doctor` | Check compiler, raylib, and runtime health |
| `steel logs [clear]` | View or clear the persistent Steel error log |
| `steel publish <file.st\|dir> [name]` | Publish a Steel package or project online (no account needed) |
| `steel delete <name> [--yes]` | Safely delete a Steel project or package (`.footprint` check) |
| `steel update` | Fetch and install the latest SteelScript release from GitHub |

## Package Manager Commands

| Command | Description |
| :--- | :--- |
| `steel package make <file.st> <name>` | Publish a `.st` file as a reusable global Steel package |
| `steel package install <name>` | Add a package from your registry to the current project's `.conf` |
| `steel package delete <name>` | Remove a package from the current project's `.conf` |
| `steel package delete <name> --global` | Delete a package permanently from your global registry |
| `steel package list` | Show packages installed in the current project & global registry |
| `steel package online` | List all Steel libraries in the official online registry |
| `steel package get <name\|url> [name]` | Download a library from the registry or any URL into your project |
| `steel package publish <file.st> [name]` | Upload a `.st` library anonymously (no account needed) |

## Info & Help Commands

| Command | Description |
| :--- | :--- |
| `steel version` / `--version` / `-v` | Show the installed SteelScript version |
| `steel help [package]` | Show CLI reference, or show docs for a specific Steel package |
| `steel helpcode` | Show all Steel (`.st`) language syntax & built-in functions |
