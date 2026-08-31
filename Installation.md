# Installation

Mitishell targets Arch Linux with Hyprland.

## Runtime requirements

- Hyprland
- hyprshutdown
- QuickShell 0.3.0
- A Nerd Font for shell and OSD glyphs

Features backed by outside tools have additional dependencies. See [Optional integrations](Optional-integrations).

## Install a release archive

Each release includes Linux archives for amd64 and arm64. The archive contains the Mitishell binary, QML shell, desktop entry, required third-party notices, and license files.

Download the archive for your system from [GitHub Releases](https://github.com/aileks/mitishell/releases), then extract and install it:

```bash
tar -xzf mitishell-<version>-linux-<architecture>.tar.gz
cd mitishell-<version>-linux-<architecture>
make install-prebuilt
quickshell -n -p ~/.local/share/mitishell/shell
```

Use `amd64` on x86-64 systems and `arm64` on arm64 systems. Verify downloads with the release's `SHA256SUMS` file before installing.

## Install from source

Source builds additionally require Go 1.26 or newer, Qt 6 QML tooling, Node.js, and GNU Make.

```bash
git clone https://github.com/aileks/mitishell.git
cd mitishell
make install
quickshell -n -p ~/.local/share/mitishell/shell
```

See the [repository README](https://github.com/aileks/mitishell#build-from-source) for the development workflow.

## Uninstall

From a source checkout or an extracted release archive:

```bash
make uninstall
```

`make uninstall` removes only installed program files. It retains user configuration, cache data, and state such as notification history.
