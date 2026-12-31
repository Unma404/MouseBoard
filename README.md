# Project PC Native

## 0.0 Pre-Alpha E2 · Developer Preview

**Source changes only. No ready-to-run EXE or installer is included. You must build the runtime yourself.**

Project PC Native is an independent keyboard and mouse adaptation for **VODKA Continued 1.1.3 only** on Windows x64. E2 covers contextual menus and wheels, phone navigation and photography, character selection, held items and input prompts.

### What you need

- A separate, clean copy of the VODKA Continued source at revision `599c8d522b3e6c1ac5bab5a761d90dee6c2c8bda`, obtained independently.
- Python 3.10 or later, Rust 1.98.1 for `x86_64-pc-windows-msvc`, MSVC C++ build tools and the Windows SDK with DXC.

### Apply and build

1. In [Releases](https://github.com/Unma404/Project-PC-Native/releases), select `v0.0-prealpha-e2` and download **Project-PC-Native-0.0-PreAlpha-E2-Changes-Only.zip** and **SHA256SUMS.txt**. GitHub's automatic source archives contain the documentation repository only.
2. Run `Get-FileHash .\Project-PC-Native-0.0-PreAlpha-E2-Changes-Only.zip -Algorithm SHA256` in PowerShell. Compare the result with SHA256SUMS.txt. Stop if they differ.
3. Extract the ZIP outside the clean source tree. Review `README.md`, `KNOWN_ISSUES.md`, `apply.py` and `changes.json`.
4. From the root of your disposable **VODKA Continued source copy**, run `python "C:\path\to\extracted\apply.py"` using the actual script path. It checks input and output hashes before writing 13 Rust files.
5. From that same source root, run `cargo build --locked --release -p larp`. Cargo may need network access for dependencies. The default output is `target\release\vodka.exe`.

The script does not install anything. Discard the disposable source copy to undo the changes. Keep your working installation separate. The application and build steps for this preview have not been independently tested end to end.

### Known issues

- Left-click may fail to dispose of a held item at a bin.
- Right-click in stores may trigger a melee attack.
- Camera sensitivity can fluctuate while the phone is open.

### License and credits

The E2 changes are distributed under [GPL-3.0-or-later](LICENSE), without warranty. The package README identifies adapted work and contributors. Retain the base project's notices. The package excludes the base runtime, shader files, VI-Ultrawide, game files and third-party dependency bundles.

The earlier E1 binary package has been withdrawn.
