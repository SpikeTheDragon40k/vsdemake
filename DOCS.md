# Documentation Index

This page provides an overview of all documentation in the **vsdemake** repository and how to navigate it.

## Quick Links

- **[README.md](README.md)** - Project overview, features, installation summary
- **[INSTALL.md](INSTALL.md)** - Detailed installation guide for Xbox 360
- **[CONTRIBUTING.md](CONTRIBUTING.md)** - How to contribute, coding style, PR process
- **[DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md)** - Building from source, development workflow
- **[CHANGELOG.md](CHANGELOG.md)** - Release notes and version history

## Technical Documentation

### User Guides

**For new users:**

1. Start with [README.md](README.md) to understand what vsdemake is
2. Follow [INSTALL.md](INSTALL.md) for step-by-step setup on Xbox 360
3. Check the [pause and options](README.md#pause-and-options) section for controls
4. Read [docs/FIRST_XEX_TEST.md](docs/FIRST_XEX_TEST.md) for first-boot troubleshooting

**For updates:**

- [CHANGELOG.md](CHANGELOG.md) tells you what changed between releases
- Check if `vsdata.vspack` needs rebuilding per changelog notes
- See [notes/progress.md](notes/progress.md) for detailed development updates

### Developer Documentation

**For contributors:**

1. **[CONTRIBUTING.md](CONTRIBUTING.md)** - Contribution guidelines, code of conduct, bug reports
2. **[DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md)** - Building from source, debugging workflows
3. See [notes/toolchain.md](notes/toolchain.md) for platform-specific build notes

**For engine development:**

- [engine/CMakeLists.txt](engine/CMakeLists.txt) - Build configuration
- `engine/src/core/` - Core module documentation (via inline comments)
- `engine/src/game/` - Game system modules with behavior descriptions
- `notes/behaviour/` - Detailed behavioral specifications per game feature

**For patcher development:**

- `patcher/src/tables.js` - Gameplay data tables and schema definitions
- `patcher/tools/gen-c-header.js` - Header generation tool
- `patcher/tools/gen-schema.js` - Schema generation for JSON definitions

### Technical Notes

**Notes in `/notes/`:**

- **Behaviour documentation** (`notes/behaviour/`):
  - Per-feature behavior specifications (e.g., evolutions, pickups, shop)
  - Audio plan and implementation status
  - Physics, spawning, stage events
  
- **Pack format** (`notes/pack-format.md`):
  - Data pack structure and validation rules
  - Table layouts and entry formats
  
- **Depot report** (`notes/depot-report.md`):
  - Original game depot contents (for reference only)
  
- **Audio plan** (`notes/audio-plan.md`):
  - Sound mixing architecture and voice management
  
- **Toolchain** (`notes/toolchain.md`):
  - Cross-platform build configurations

## Documentation by Topic

### Installation & Setup

| Doc | Audience | Purpose |
|-----|----------|---------|
| README.md#install | All users | Quick install overview |
| INSTALL.md | Xbox 360 users | Detailed step-by-step installation |
| docs/XBOX360_GUIDE.md | Xbox users | Console-specific setup and troubleshooting |
| CONTRIBUTING.md#development-setup | Developers | PC development environment setup |

### Gameplay & Features

| Topic | Documentation |
|-------|--------------|
| Weapons & evolutions | README.md#weapons, notes/behaviour/evolutions.md |
| Enemies & spawning | notes/behaviour/enemies.md, notes/behaviour/spawning.md |
| Pickups and drops | notes/behaviour/pickups.md |
| Treasure chest scene | notes/behaviour/treasure.md, README.md#treasure-chests |
| Level-up screen | notes/behaviour/levelup.md, notes/behaviour/levelup-ui.md |
| Power-up shop | notes/behaviour/shop.md |
| Collection/Achievements | notes/behaviour/collection.md |
| Saves and unlocks | notes/behaviour/saves.md |
| Stage unlock logic | README.md#stages |

### Technical Implementation

| System | Documentation |
|--------|--------------|
| Audio (sound mixing) | notes/audio-plan.md, notes/behaviour/audio.md |
| Save system format | notes/behaviour/saves.md |
| Data pack format | notes/pack-format.md |
| Platform backends | engine/src/core/vs_platform.h, notes/toolchain.md |
| RGB rendering | engine/src/game/render.c |

### Build & Testing

| Doc | Purpose |
|-----|---------|
| engine/CMakeLists.txt | CMake build configuration |
| DEVELOPER_GUIDE.md | Development workflow and build commands |
| CONTRIBUTING.md#testing | How to run tests locally |
| README.md#development-and-tests | Regression testing and example scripts |

## File Purpose Quick Reference

**Main documentation (human-readable):**

- `README.md` - Project overview, features, quick install
- `INSTALL.md` - Detailed installation guide
- `CONTRIBUTING.md` - Contribution guidelines
- `DEVELOPER_GUIDE.md` - Build from source and development
- `CHANGELOG.md` - Release notes
- `DOCS.md` - This documentation index

**Technical documentation (notes/):**

- `notes/pack-format.md` - Data pack structure
- `notes/toolchain.md` - Cross-platform build info
- `notes/audio-plan.md` - Audio system design
- `notes/depot-report.md` - Original game depot reference
- `notes/progress.md` - Development log and status updates

**Behaviour documentation (notes/behaviour/):**

Per-feature specifications including:
- `evolutions.md`, `pickups.md`, `shop.md`, `levelup.md`
- `player.md`, `enemy.md`, `treasure.md`, `options.md`
- `physics.md`, `spawning.md`, `stage-map.md`, `audio.md`

**User guides (docs/):**

- `XBOX360_GUIDE.md` - Console setup and deployment
- `FIRST_XEX_TEST.md` - First-boot verification checklist

**Schema files (schema/):**

JSON schemas defining game content:
- weapons, enemies, pickups, powerups
- characters, stages, achievements, hitvfx
- destructibles, tilemaps

**Engine source (engine/src/):**

C/C++ implementation with inline comments documenting behavior.

## Documentation Standards

### Writing New Documentation

If you're adding new documentation:

1. **Update this index** (`DOCS.md`) to include your new doc
2. **Follow existing style**: Clear headings, consistent formatting
3. **Include usage examples**: Especially for technical docs
4. **Cross-reference**: Link to related documentation when appropriate
5. **Keep it practical**: Focus on what users need to know

### Documentation Locations

- **User-facing**: `README.md`, `INSTALL.md`, `docs/*.md`
- **Contributor-facing**: `CONTRIBUTING.md`, `DEVELOPER_GUIDE.md`
- **Technical notes**: `notes/**/*.md` (reference for developers)
- **Schema/JSON**: `schema/*.json` (data definitions, not docs)

## Feedback and Updates

**To suggest documentation improvements:**

1. File a GitHub issue describing what's missing or unclear
2. Or submit a PR directly with documentation updates
3. See [CONTRIBUTING.md](CONTRIBUTING.md#pull-requests) for the PR process

**Documentation is living**: As vsdemake evolves, docs will be updated. Check:

- [CHANGELOG.md](CHANGELOG.md) for release-related changes
- `notes/progress.md` for development updates
- Individual feature notes for behavior changes

---

**Last updated**: 2026-12-14 (with rc1 release candidate)
