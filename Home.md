# Jarvis Wiki

Welcome to the **Jarvis** project wiki! Jarvis is a CLI tool and npm package for creating and managing custom command aliases. This wiki provides comprehensive documentation to help users and contributors make the most of Jarvis.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Commands](#commands)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Jarvis lets you map complex or frequently used shell commands to short aliases. You can run these aliases from any directory, and optionally specify a path where the command should be executed.

---

## Features

- **Add Aliases:** Create shortcuts for shell commands, with optional directory execution.
- **Remove Aliases:** Delete unwanted shortcuts.
- **List Aliases:** View all saved aliases, with their commands and paths.
- **Run Aliases:** Execute commands via their aliases.
- **Silent Mode:** Suppress output when running commands.

---

## Installation

### Prerequisites

- Node.js (v14 or higher recommended)
- npm

### Installing from GitHub Packages

1. Add the registry to your `.npmrc` (in your project root or home directory):
    ```
    @SandeepK1729:registry=https://npm.pkg.github.com
    ```

---

## Getting Started

After installation, you can use the `jarvis` CLI directly in your terminal.

**Show help:**
```bash
jarvis --help
```

---

## Commands

### `jarvis alias`

Add a new alias for any shell command.

- Prompts for:
  - The shell command
  - The alias name
  - (Optional) Path to run the command in

### `jarvis <alias>`

Run the command mapped to the alias.  
If the alias was created with a path, the command runs in that directory; otherwise, it runs in your current directory.

### `jarvis list`

Display all defined aliases, including the command and the path (if specified).

### `jarvis remove`

Delete one or more aliases.  
You will be prompted to select which alias(es) to delete.

### Silent Mode

Add `-s` or `--silent` to suppress output when running aliases:
```bash
jarvis <alias> -s
```

---

## Examples

**Add an Alias:**
```
jarvis alias
◇  What is the command to alias?
│  echo "hello world"
◇  What is the alias command ?
│  hi
◇  Is there any specific path for the command run? (Optional)
│  /Users/SandeepK1729/Projects
◇  Added alias 'hi' to run command: 'echo "hello world"'
```

**Run an Alias:**
```
jarvis hi
> Running command:
> echo "hello world"
"hello world"
```

**List Aliases:**
```
jarvis list
┌───────────┬────────────────────────────────────┬────────────────────────────────────────────────────────────────────────┐
│ (alias)   │ command                            │ path                                                                   │
├───────────┼────────────────────────────────────┼────────────────────────────────────────────────────────────────────────┤
│ hi        │ 'echo "hello world"'               │ '/Users/SandeepK1729/Projects'                                         │
└───────────┴────────────────────────────────────┴────────────────────────────────────────────────────────────────────────┘
```

**Remove an Alias:**
```
jarvis remove
◇  Select aliases to delete
│  hi
◇  Removed alias 'hi'
```

---

## Troubleshooting

- **Authentication error while installing:**  
  Ensure your `.npmrc` is configured and you’re using a valid GitHub personal access token.

- **Alias not found:**  
  Check with `jarvis list` to verify the alias exists.

- **Command not running in correct directory:**  
  Confirm the path was set correctly during alias creation.

- **Permission issues running commands:**  
  Make sure you have execute permissions for the target directory and command.

---

## FAQ

**Q: Can I update an existing alias?**  
A: Remove the alias and re-add it with the new command or path.

**Q: Where are aliases stored?**  
A: Aliases are stored in a configuration file managed by Jarvis (location and format may change in future releases).

**Q: Does Jarvis support environment variables in commands?**  
A: Yes, any valid shell command can include environment variables.

**Q: Can I use Jarvis inside scripts or CI/CD?**  
A: Yes! Jarvis can be called from any shell or script.

---

## Contributing

We welcome contributions!

1. Fork the repository and clone it.
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Make your changes and commit (`git commit -am 'Add feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a pull request.

---

## License

MIT

---

**Jarvis — Your personal command shortcut assistant!**