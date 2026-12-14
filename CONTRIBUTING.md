# Contributing to vsdemake

Thank you for your interest in contributing to **vsdemake**! This document explains how to contribute, what we're looking for, and how to get started.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Style](#coding-style)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Architecture Overview](#architecture-overview)
- [Known Limitations](#known-limitations)

## Code of Conduct

We aim to foster a welcoming and inclusive community. Please be respectful to all contributors, regardless of experience level or background. If you encounter harassment or misconduct, please report it to the maintainers privately.

## How Can I Contribute?

### Reporting Bugs

**Before creating a bug report:**

- Check existing issues in the [issues](../blob/main/.github/ISSUE_TEMPLATE.md) list
- Verify you're using the supported build (Steam app 1794680, depot 1794681, manifest `8292959317163221061`)
- Ensure your pack was built with the current patcher version

**When you file a bug report, include:**

- A clear title and description
- Steps to reproduce the bug
- Expected vs actual behavior
- What happened instead
- Screenshots or logs if applicable
- Your platform (Xbox 360, PC test tool) and setup details

### Suggesting Enhancements

We welcome suggestions for new features, but please note:

- **Core gameplay** is fixed by the original game's behavior; changes must match v0.2.10
- **Cosmetic improvements** (UI tweaks, color schemes) are acceptable if they don't affect gameplay
- **New weapons/enemies** that break parity should not be implemented

### Pull Requests

We welcome well-tested PRs. See the [Pull Request Process](#pull-request-process) below.

### Documentation Improvements

- Fix typos, broken links, or unclear instructions
- Add missing sections (e.g., platform-specific build notes)
- Improve code comments and inline documentation

### Bug Fixes & Refactoring

- Keep changes minimal and focused
- Write or update tests for your changes
- Don't change unrelated parts of the codebase

## Development Setup

### Engine Development (PC Test Tool)

**Prerequisites:**

```bash
# Ubuntu/Debian example
sudo apt-get install build-essential cmake libsdl2-dev
```

**Build:**

```bash
cd engine
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
ctest --test-dir build
```

**Configure sanitizers (optional, recommended for debugging):**

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -g" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
```

### Patcher Development

**Prerequisites:**

- Node.js 20 or newer
- npm (usually comes with Node.js)

**Setup:**

```bash
cd patcher
npm install
npm test
```

### Building for Xbox 360

**This requires the official XDK.** See [XBOX360_GUIDE.md](docs/XBOX360_GUIDE.md) for:

- Obtaining the XDK (legal Microsoft products only)
- Setting up Visual Studio 2010 with XDK templates
- Building `default.xex`
- Deploying to Xbox 360

**We do not provide:**

- Instructions for obtaining unauthorized SDK copies
- Console modification instructions
- Alternative distribution methods beyond what the XDK license permits

## Coding Style

### C/C++ Code (Engine)

- **Indentation**: 4 spaces (no tabs)
- **Line length**: Maximum 100 characters
- **Bracing**: K&R style (`{` at end of `if`, `for`, `while`)
- **Naming**:
  - Functions: lowercase with underscores (`vs_player_move`)
  - Global variables: lowercase with underscores (`g_player_health`)
  - Struct members: lowercase (`player->health`)
- **Includes**: `<standard>` then project headers, alphabetical within each group
- **Comments**:

  ```c
  // Single-line comments describe the following line or logic
  /* Multi-line comments for larger blocks */

  /* Function documentation (when appropriate): */
  void vs_player_move(void)
  {
      /* Move player by input deltas, clamp to world bounds */
      ...
  }
  ```

### C99 Specifics

- Use `restrict` qualifier where safe and helpful
- Declare all variables at the top of their scope (traditional K&R style) for readability
- Avoid `static` unless it's clearly a singleton or internal helper function
- Prefer standard library functions from `<string.h>`, `<stdlib.h>`, etc.

### JavaScript Code (Patcher)

- **Linting**: ESLint recommended config (`.eslintrc.json`)
- **Formatting**: Prettier with 2-space indent, single quotes
- **Naming**: camelCase for variables/functions, UPPER_SNAKE_CASE for constants
- **Async**: Avoid unnecessary `async/await`; use callbacks where appropriate for simple ops

### Code Organization

**Engine (`engine/src/`):**

- `core/`: Core utilities (audio, RNG, pack loading, font handling)
- `game/`: Game systems (player, enemies, weapons, pickups, rendering)
- `platform/`: Platform-specific code (XDK, libxenon, test)
- `third_party/`: External dependencies with their licenses

**Patcher (`patcher/src/`):**

- `assets/`: Asset conversion utilities
- `tables.js`: Game data tables (weapons, enemies, items)
- `tools/`: Code generators and build helpers

## Testing

### Engine Tests

```bash
cd engine/build
ctest --output-on-failure          # Run all tests
ctest -R pack -V                   # Pack reader test specifically
```

### Patcher Tests

```bash
cd patcher
npm test                           # Run Node.js tests
node bin/vspatch.js verify "<game-dir>"  # Verify depot
node bin/vspatch.js build "<game-dir>" --out vsdata.vspack
```

### Regression Testing

The engine supports scripted runs for regression testing:

```bash
./vsdemake-test /path/to/vsdata.vspack \
  --no-render --frames 18000 \
  --seed 3 --input "R240 L240" --screenshot last.bmp
```

See [README.md](../blob/main/README.md) for more test options.

### Test Expectations

- **Pack tests**: Verify pack format, table layout consistency
- **Gameplay tests**: Run scripted input sequences, compare state hashes
- **Audio tests**: Verify sound loading and output (XDK only)
- **Visual tests**: Render frames to BMP for comparison (PC tool)

## Pull Request Process

### Before Submitting

1. **Sign the CLA** (if required by the project's license terms)
2. **Run tests locally**: Ensure all tests pass in your environment
3. **Update documentation**: If your change affects user-facing behavior, update docs
4. **Add/verify tests**: New features should have corresponding tests

### PR Guidelines

- Keep PRs focused on a single issue or feature
- Reference the relevant issue in the PR description
- Include a brief description of changes and any known limitations
- For engine changes: note platform differences (XDK vs libxenon vs test)
- For patcher changes: document new tables, assets, or formats

### Review Process

1. Maintainers review the PR (usually within 48 hours for active projects)
2. Feedback is provided inline on comments and code
3. Address all feedback before merging; don't force push unnecessarily
4. Squash commits if they address a single issue across multiple logical changes

### Style Guide Enforcement

We may use automated tools to enforce style:

- **C/C++**: `clang-tidy`, `cppcheck` (optional, lint CI)
- **JavaScript**: ESLint + Prettier in CI
- **Markdown**: `markdownlint` for consistent formatting

## Architecture Overview

### Engine Components

```
vsdemake (default.xex)
├── vs_pack.c/h          - Pack file loading and validation
├── vs_audio.c/h         - OGG Vorbis sound mixing (stb_vorbis)
├── vs_platform.c/h      - Xbox 360 XDK / libxenon / test backend
├── game/                - Core gameplay modules
│   ├── player.c/h       - Player movement, health, upgrades
│   ├── enemy.c/h        - Enemy spawning, AI, collision
│   ├── weapon.c/h       - Weapon behavior and damage calculations
│   ├── pickup.c/h       - Gem, heart, Orologion pickups
│   ├── shop.c/h         - Power-up shop system
│   ├── treasure.c/h     - Treasure chest scenes
│   ├── tilemap.c/h      - Stage map rendering
│   └── fx.c/h           - Particle effects, screen shakes
├── core/                - Shared utilities
│   ├── rng.c/h          - Pseudo-random number generator
│   ├── text.c/h         - String handling (if not standard library)
│   └── compat.h         - Platform compatibility macros
```

### Data Flow

```
Steam depot files
        ↓
vsdemake patcher
        ↓
Convert tables + extract assets
        ↓
Produce vsdata.vspack
        ↓
Engine loads pack at runtime
```

### Important: What NOT to Distribute

- Generated `.vspack` files (these are created per-user)
- Extracted Steam depot contents
- De-obfuscated game source code
- Original assets from the Steam copy (images, sounds, fonts)

The pack is intentionally not committed to version control. See [`.gitignore`](../blob/main/.gitignore).

## Known Limitations

### Core Gameplay

These are by design or technical constraints:

| Feature | Status | Notes |
|---------|--------|-------|
| Hyper mode / Green Acres stages | Save-only, not playable | XDK performance limits |
| libxenon backend | No sound, no alpha blending | Use XDK build on Xbox 360 |
| Pentagram weapon | Omitted | Intentional (not offered in v0.2.10) |

### Performance

- Console performance in long sessions is validated but not fully benchmarked
- Audio output is new in this release; monitor for memory leaks or stalls

### Platform Support

- **Primary**: Xbox 360 with XDK (official builds only)
- **Secondary**: PC as headless regression test tool
- **Experimental**: libxenon (limited features, use as fallback only)

## License & Attribution

- **vsdemake code**: MIT License (`LICENSE`)
- **Original game content**: Belongs to poncle; not distributed
- **Third-party code**: See `engine/src/third_party/` for individual licenses
- **Font files**: SIL Open Font License 1.1 (`engine/src/core/OFL.txt`)

See [README.md](../blob/main/README.md) for the full legal disclaimer and attribution details.

## Getting Help

- **Questions**: Open a GitHub issue with your question
- **Bug reports**: Use the bug template in the issues tab
- **Feature requests**: Discuss first on issues before implementing

---

Thank you for contributing to vsdemake! Your help makes this project better for everyone.
