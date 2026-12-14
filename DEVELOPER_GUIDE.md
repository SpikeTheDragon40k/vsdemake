# Developer Guide

This guide is for contributors who want to build, test, or modify vsdemake. For general contributions, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Repository Structure

```
vsdemake/
├── engine/                      - C99 game engine
│   ├── src/                     - Source code
│   │   ├── core/               - Core utilities (audio, RNG, fonts)
│   │   ├── game/               - Game systems (player, weapons, etc.)
│   │   └── platform/           - Platform backends (XDK, libxenon, test)
│   ├── tools/                   - Code generators (font bitmap, title bg)
│   ├── assets/                  - Engine artwork (title background only)
│   ├── xdk/                     - Xbox 360 XDK build configuration
│   ├── xenon/                   - libxenon fallback build
│   └── CMakeLists.txt           - Build system for PC test tool
├── patcher/                     - Node.js asset converter
│   ├── src/                     - Patching logic
│   ├── tools/                   - Code generators (schema, C headers)
│   ├── bin/                     - CLI entry point (vspatch.js)
│   └── test/                    - Node.js tests
├── schema/                      - JSON data schemas for game content
├── notes/                       - Technical documentation and analysis
├── docs/                        - User-facing guides
└── work/                        - Generated output (ignored in git)
```

## Building from Source

### Engine Build Commands

**For PC test tool (default):**

```bash
cd engine
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build
```

**Debug with sanitizers:**

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -g" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
cmake --build build
```

**For XDK (Xbox 360):**

See `engine/xdk/` and [INSTALL.md](INSTALL.md) for building with Visual Studio 2010 + XDK.

**For libxenon fallback:**

```bash
cd engine
cmake -S . -B build -DPLATFORM=libxenon
cmake --build build
```

### Patcher Build Commands

**Initial setup:**

```bash
cd patcher
npm install                    # Download dependencies
npm test                       # Run tests
```

**Generate C headers from tables:**

```bash
node bin/vspatch.js deob "<game-dir>"  # De-obfuscate original source
node tools/gen-c-header.js            # Generate header files
```

## Development Workflow

### Adding New Game Content (e.g., a new passive item)

1. **Define the schema** in `schema/`:

   ```json
   // schema/powerups.json example entry
   {
     "id": "NEW_POWERUP",
     "name": "Example Power Up",
     "description": "An example passive item",
     "stat_boost": {"strength": 5},
     "max_level": 10,
     "base_cost": 100
   }
   ```

2. **Update the tables** in `patcher/src/tables.js` to handle the new content

3. **Regenerate C headers:**

   ```bash
   node patcher/tools/gen-c-header.js
   ```

4. **Test with the engine:**

   ```bash
   cd engine/build
   # Run with --give flag for manual testing
   ./vsdemake-test /path/to/vsdata.vspack \
     --give NEW_POWERUP:5 --no-render --frames 1800
   ```

### Modifying Engine Code

**Recommended tools:**

- **Code editing**: VS Code, Vim, or your favorite editor
- **Static analysis** (optional): `clang-tidy`, `cppcheck`
- **Linting**: Configure via CMake for debug builds

**Before committing:**

1. Build the code and run all tests
2. Ensure no warnings with `-Wall -Wextra -Werror`
3. Update comments/docstrings as needed
4. Run `git diff` to preview changes before pushing

### Debugging on PC Test Tool

The PC test tool is ideal for debugging:

```bash
# With hitbox overlays (visual collision testing)
./vsdemake-test /path/to/vsdata.vspack \
  --hitboxes --no-render --frames 300

# Record output for analysis
./vsdemake-test /path/to/vsdata.vspack \
  --record frames/ --audio-dump debug.wav

# Stay on title screen to inspect menus
./vsdemake-test /path/to/vsdata.vspack --menu
```

### Debugging on Xbox 360

For XDK builds:

- Use the console's debug output (if your dashboard supports it)
- Check logs in `engine/xdk/build-xex.bat` output directory
- Monitor for crashes or audio glitches during gameplay

## Platform-Specific Notes

### XDK Backend (Primary Target)

- Uses **XAudio2** for sound mixing
- Has full alpha blending and additive blending support
- Target: Xbox 360 with XDK installed
- Build system: Visual Studio 2010 + XDK templates

### libxenon Fallback (Secondary)

- No sound support (use as-is without audio complaints)
- No alpha or additive blending
- Useful for testing gameplay logic only
- Includes embedded shaders from libxenon examples (BSD licensed)

### PC Test Tool (Development)

- Headless: no window, no controls, no sound output by default
- Used for regression tests with scripted input
- Can dump audio to WAV for analysis (`--audio-dump`)
- Renders frames as BMP for visual testing (`--record DIR/`)

## Code Organization Guidelines

### Engine Modules

See [CONTRIBUTING.md](CONTRIBUTING.md#architecture-overview) for module descriptions. Key points:

- **Keep modules small and focused** (single responsibility per file)
- **Core utilities** in `core/`: platform-independent code
- **Game systems** in `game/`: gameplay mechanics
- **Platform backends** in `platform/`: XDK, libxenon, or test-specific code

### Data Tables (Patcher)

`patcher/src/tables.js` contains gameplay data:

- Weapons, enemies, items, stages, characters
- Define the schema first in `schema/`
- Implement behavior based on original game's rules
- Generate C headers with `gen-c-header.js`

## Testing Your Changes

### Engine Tests

```bash
cd engine/build
ctest --output-on-failure

# Specific test (e.g., pack reader)
ctest -R pack -V
```

### Patcher Tests

```bash
cd patcher
npm test

# Manual verification
node bin/vspatch.js verify "<game-dir>"
node bin/vspatch.js build "<game-dir>" --out vsdata.vspack
```

### Regression Testing

For long-running tests to ensure stability:

```bash
./vsdemake-test /path/to/vsdata.vspack \
  --no-render --frames 18000 \
  --seed 3 --input "R240 L240" --screenshot last.bmp
```

This runs a fixed-seed game for 5 minutes (approximately) and compares state hashes.

## Code Review Checklist

Before submitting a PR:

- [ ] Build passes on all platforms (XDK, libxenon, PC test)
- [ ] All tests pass (`ctest`, `npm test`)
- [ ] No compiler warnings with strict flags (`-Wall -Wextra -Werror`)
- [ ] Code follows the style guide in [CONTRIBUTING.md](CONTRIBUTING.md#coding-style)
- [ ] Comments added/updated for non-obvious logic
- [ ] Documentation updated (README, INSTALL, or inline docs)
- [ ] No game-derived assets committed (see `.gitignore`)
- [ ] Changes limited to the scope of the issue/PR

## Performance Considerations

### Xbox 360 Constraints

The XDK has limited resources:

- **Memory**: Shared with OS; avoid excessive allocations
- **Audio**: 32 simultaneous sound voices max (enforced in mixer)
- **Rendering**: Limited GPU cycles; reuse textures where possible
- **Physics**: Use AABB or simple collision for large enemy counts

### Benchmarking

Add a `benchmark` target to CMakeLists.txt:

```bash
# Example benchmark run
./vsdemake-test /path/to/vsdata.vspack \
  --no-render --frames 60000 \
  --seed <large-number> --input "R240 L240"
```

Measure frame time, audio mixing cost, and memory usage.

## Common Pitfalls

### Memory Management

- **C/C++**: Always `free()` or return to allocator pool for temporary data
- **Audio**: Don't hold onto decoded buffers; stream from OGG on-demand
- **Textures**: Upload once; don't re-upload every frame

### Build System Gotchas

- Clean builds if switching between XDK and PC targets
- Regenerate `vsdata.vspack` when tables change (checksum will differ)
- Use `--allow-unknown` only in development, never for releases

### Platform Differences

| Feature | XDK | libxenon | Test |
|---------|-----|----------|------|
| Sound | Yes (XAudio2) | No | Dump to file |
| Alpha blend | Yes | No | N/A |
| Save system | Files on HDD | Filesystem | Memory-only |

## Additional Resources

- **Original game source**: Analyze for inspiration (but don't copy)
- **XDK documentation**: Microsoft's official SDK docs
- **libxenon**: https://github.com/Free60/libxenon
- **stb libraries**: Sean Barrett's public domain image/audio decoders

## Getting Help as a Developer

- **Code review feedback**: GitHub PR comments
- **Architecture questions**: Discuss in issues before implementing
- **Build issues**: Check `build-xex.bat` output or CMake logs

Happy coding!
