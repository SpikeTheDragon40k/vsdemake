# Installation Guide

This guide covers installing **vsdemake** on your Xbox 360. It assumes you have the required hardware and software. For background information, see [README.md](README.md).

## Prerequisites

### For Patching (Required)

- **Steam account**: Owns *Vampire Survivors* on Steam
- **Steam client**: Installed on a Windows, Linux, or macOS system
- **Node.js 20+**: Install from https://nodejs.org/ or your package manager
- **Supported build only**: Steam app ID 1794680 (the current version)

### For Building on Xbox 360

- **Xbox 360 console**: Capable of running unsigned code (modified dashboard, XeXMenu, etc.)
- **Windows PC with Visual Studio 2010**: With Xbox 360 XDK installed
  - **Note**: The XDK must be obtained through official Microsoft channels and used in accordance with its license. This project does not provide or distribute the XDK.
- **Transfer method**: USB stick, network share, or compatible homebrew tool to copy files to console

### For PC Development (Optional)

To run regression tests or debug on PC:

- **C compiler**: GCC or Clang 7+
- **CMake 3.16+**
- **SDL2 development libraries** (`libsdl2-dev` on Debian/Ubuntu)
- See [Development Setup](CONTRIBUTING.md#development-setup) for details

## Step-by-Step Installation

### Step 1: Download the Steam Build

On your PC, launch Steam and install the *Vampire Survivors* depot:

```bash
# Windows (Steam Console):
steam://open/console
# Enter in console:
download_depot 1794680 1794681 8292959317163221061

# Linux/MacOS:
steam steam://open/console
download_depot 1794680 1794681 8292959317163221061

# Windows Steam client GUI:
# Right-click game → Properties → Install → Choose location
```

**Verify the download completed**. You should see a path like:
```text
C:\Program Files (x86)\Steam\steamapps\content\app_1794680\depot_1794681
```

Keep this path handy; you'll need it later.

### Step 2: Build the Data Pack

From your local checkout of this repository:

```bash
cd patcher
npm install

# Verify the depot matches the supported build
node bin/vspatch.js verify "<path-from-step-1>"

# Build the data pack
node bin/vspatch.js build "<path-from-step-1>" --out vsdata.vspack
```

**Output**: This creates `vsdata.vspack` (about 32 MB) containing:
- Converted gameplay tables
- Texture assets and atlases
- Game sounds (OGG Vorbis, decoded at runtime)
- Title texture derived from your copy's art

The pack file is generated locally and must not be uploaded to GitHub.

### Step 3: Build the Executable (Xbox 360)

#### On Windows with Visual Studio 2010 + XDK:

```batch
cd engine\xdk
call build-xex.bat
# Produces default.xex in the output directory
```

This builds against the Xbox 360 XDK. See [docs/XBOX360_GUIDE.md](docs/XBOX360_GUIDE.md) for troubleshooting and deployment instructions.

#### On Linux or macOS (libxenon fallback only):

```bash
cd engine
cmake -S . -B build -DPLATFORM=libxenon
cmake --build build
```

**Note**: The libxenon build is a fallback without sound or alpha blending. For full compatibility, use the XDK build on Xbox 360.

### Step 4: Deploy to Xbox 360

Copy the following files to your Xbox 360's hard drive or USB stick:

- `default.xex` (the built executable)
- `vsdata.vspack` (from Step 2)
- Optionally, a writable folder for saves (e.g., `/dev_hdd0/vsdemake/`)

**Recommended directory structure**:
```text
Xbox360:/dev_hdd0/vsdemake/
├── default.xex
└── vsdata.vspack
```

Then launch `default.xex` from your dashboard (Aurora, XeXMenu, FreeStyle Dash, etc.).

### Updating the Game

When a new release is available:

1. Download the latest engine source and build a new `default.xex`
2. Copy it over the existing file on your Xbox 360
3. Rebuild `vsdata.vspack` **only if** [CHANGELOG.md](CHANGELOG.md) says so
4. Keep `vsdemake.sav`: your save data is backward compatible

**Don't edit the save file manually**: This breaks its checksum. If corrupted, delete it and start fresh (previous version kept as `.bak`).

## Troubleshooting Installation

### Steam Depot Issues

| Error | Solution |
|-------|----------|
| `download_depot` produces no output | Wait a few minutes; depot is ~200 MB |
| Steam reports access error | Confirm your account owns the game and internet connection |
| Depot downloads to wrong location | Delete it and redownload if needed |

### Patcher Issues

| Error | Solution |
|-------|----------|
| `unknown build` | Verify depot/manifest IDs match the supported version in README |
| `modified files` | Redownload into a clean directory; don't skip Steam updates |
| `table-layout mismatch` | Rebuild the pack with the current patcher version |

### Build Issues

| Error | Solution |
|-------|----------|
| CMake fails to configure | Ensure XDK tools are in PATH and licenses accepted |
| linker errors (`XLFQueue…`) | Use latest `vsdemake.vcxproj` which links `xmcore.lib` |
| libxenon build silent | Check sound volume in options; this is expected on libxenon |

### Console Issues

| Error | Solution |
|-------|----------|
| "NO SOUNDS IN THE PACK" title screen message | Rebuild the pack (old versions missing sound entries) |
| "SAVE FAILED" on title screen | Ensure target folder is writable; check permissions |
| Black screen or crash on boot | Follow first-boot checks in [docs/FIRST_XEX_TEST.md](docs/FIRST_XEX_TEST.md) |

## Legal Notes

- **vsdemake** is an unofficial fan project. Not affiliated with poncle or Microsoft.
- Original game content belongs to its rights holders.
- Xbox and related names belong to their respective owners.
- The XDK must be used in accordance with Microsoft's license terms.

See [LICENSE](LICENSE) for the vsdemake code license and [README.md](README.md) for full legal disclaimers.

## Getting Help

If you encounter issues:

1. Check [CHANGELOG.md](CHANGELOG.md) and [README.md](README.md) troubleshooting section
2. Search existing GitHub issues before creating a new one
3. For engine bugs or patcher issues, file a GitHub issue with details
4. For Xbox 360-specific problems, consult XDK documentation and community resources

Happy gaming! 🎮
