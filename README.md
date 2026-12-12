# raylib C template

A minimal raylib starter for macOS, containing an 800 × 450 window, a 60 FPS render loop, a Makefile, and VS Code C/C++ configuration.

The checked-in paths target **Apple Silicon macOS with Homebrew raylib 5.5**. Other raylib versions and platforms require adjusted include paths and linker flags.

## Requirements

- macOS with Xcode Command Line Tools (`xcode-select --install`).
- [Homebrew](https://brew.sh/), Make, and raylib (`brew install raylib`).

## Build and run

```sh
git clone https://github.com/Obsivium/raylib_template.git
cd raylib_template
make
./main
```

Close the window or press Escape to exit.

If Homebrew installed raylib somewhere other than `/opt/homebrew/Cellar/raylib/5.5`, override the paths:

```sh
make CFLAGS="-Wall -Wextra -std=c99 -g -I$(brew --prefix raylib)/include" \
  LDFLAGS="-L$(brew --prefix raylib)/lib -lraylib -lm -lpthread -ldl -framework OpenGL -framework Cocoa"
```

Make only checks file timestamps; after changing build flags, remove the generated `main` executable before rebuilding.

## Files

- `main.c` — initialization, update placeholder, drawing, and shutdown.
- `Makefile` — compiler and linker flags.
- `.vscode/c_cpp_properties.json` — macOS ARM64 IntelliSense paths; update them for your installed raylib version.
- `setup.sh` — installs raylib and regenerates the starter files.

**`bash setup.sh` overwrites `main.c`, `Makefile`, and `.vscode/c_cpp_properties.json`.** Use it only when you intend to reset those files; it is not required to build the checked-in starter.

For Linux or Windows, follow the [raylib platform guides](https://github.com/raysan5/raylib/wiki) and replace the macOS framework flags and paths.

No license file is currently included.
