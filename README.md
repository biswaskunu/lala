# Lala - just a text editor 

> A lightweight, extensible terminal text editor written from scratch in C.

**Lala** is an experimental terminal-based text editor built with C and POSIX terminal interfaces. It started as a small project to explore low-level terminal programming, text-buffer manipulation, and editor internals.

**Status:** Work in progress · `v0.0.1`

## Screenshots

### Opening an existing file
![Open existing file](public/open-existing-file.png)

### Creating a new file
![Open new file](public/open-new-file.png)

### Save As
![Save As](public/save-as-feature.png)

### Unsaved changes protection
![Unsaved changes warning](public/unsaved-changes-warning.png)

### Save confirmation
![Save confirmation](public/update-to-disk-message.png)

## Features

### Currently implemented

- **Raw terminal input** — keyboard input handled directly through terminal mode configuration.
- **Text editing** — insert and delete characters.
- **Multiline editing** — insert new lines, split lines, and merge lines.
- **Cursor navigation** — move across lines and characters using arrow keys.
- **Viewport scrolling** — horizontal and vertical scrolling for larger files.
- **File operations** — open existing files and save changes.
- **Tab rendering** — expand tab characters for terminal display.
- **Status bar** — display filename, line count, cursor position, and modification state.
- **Unsaved-change protection** — warn before quitting with unsaved changes.
- **Terminal UI** — custom screen rendering using ANSI escape sequences.

### Planned features

Lala is actively evolving. The following features are planned:

- [ ] Text search and navigation between matches
- [ ] Syntax highlighting
- [ ] Configurable keyboard shortcuts
- [ ] Customizable editor configuration
- [ ] Undo and redo
- [ ] Better file creation and Save As workflows
- [ ] Improved editing and text-buffer operations
- [ ] Multiple file buffers
- [ ] Additional usability and terminal compatibility improvements

## Tech Stack

| Component | Technology |
|---|---|
| Language | C |
| Standard | C99 |
| Build system | Make |
| Terminal interface | POSIX APIs and ANSI escape sequences |
| Dependencies | No external libraries |

Lala intentionally avoids external editor frameworks and terminal UI libraries. Its core functionality is implemented directly in C.

## Getting Started

### Requirements

- A C compiler such as GCC or Clang
- GNU Make
- A POSIX-compatible terminal environment

### Clone the repository

```bash
git clone https://github.com/biswaskunu/lala.git
cd lala
```

### Build

```bash
make
```

This produces the `lala` executable.

### Run

Start with an empty buffer:

```bash
./lala
```

Open an existing file:

```bash
./lala path/to/file.txt
```

To create a new file, start Lala without a filename and use `Ctrl-S` to enter the destination filename when prompted.

### Clean

```bash
make clean
```

## Current Keybindings

| Key | Action |
|---|---|
| Arrow keys | Move cursor |
| `Home` | Move to beginning of line |
| `End` | Move to end of line |
| `Page Up` | Move up one page |
| `Page Down` | Move down one page |
| `Backspace` | Delete character before cursor |
| `Delete` | Delete character at cursor |
| `Enter` | Insert a new line |
| `Ctrl-S` | Save file |
| `Ctrl-Q` | Quit editor |
| `Tab` | Insert a tab character |

*Keybindings are subject to change as the editor develops.*

## Project Goals

Lala aims to become more than a basic terminal text editor.

The long-term direction is to build a feature-rich yet lightweight editor with:

- A customizable keyboard-driven workflow.
- Syntax-aware text rendering.
- Flexible configuration.
- Efficient text-buffer management.
- A responsive terminal interface.
- Minimal dependencies and a focus on low-level C programming.

## Contributing

Lala is currently under active development. Suggestions, bug reports, and discussions are welcome.

If you find a bug or have an idea for a feature, feel free to open an issue.

## License

Lala is released under the MIT License. See [LICENSE](LICENSE) for details.

---

Built with C, curiosity, and a terminal.

**Repository:** https://github.com/biswaskunu/lala