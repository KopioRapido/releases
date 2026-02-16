# KopioRapido

High-performance file copying with intelligent transfer optimization.

🌐 **Website:** [kopiorapido.com](https://kopiorapido.com)

## What is KopioRapido?

KopioRapido is an adaptive file transfer tool that analyzes your storage hardware to select the optimal strategy for every operation. Whether you're copying between SSDs, HDDs, USB drives, or network shares, KopioRapido automatically optimizes for your specific setup.

### Key Features

- **🧠 Intelligence Engine** - Automatic hardware analysis and strategy selection
- **⚡ Native Optimizations** - APFS cloning, ReFS block cloning, copy_file_range
- **🔄 Delta Sync** - Transfer only changed portions of large files
- **🗜️ Smart Compression** - Automatic compression for network transfers
- **📊 Adaptive Performance** - Real-time concurrency adjustment
- **✅ Integrity Verification** - Optional byte-by-byte verification
- **🎯 Multiple Operations** - Copy, Move, Sync, Mirror, BiDirectional Sync
- **💾 Resume Support** - Continue interrupted operations seamlessly

## Installation

### Package Managers (Recommended)

**macOS / Linux:**
```bash
# Homebrew
brew tap kopiorapido/kopiorapido
brew install kopiorapido                  # CLI
brew install --cask kopiorapido-gui       # GUI (macOS only)
```

**Windows:**
```powershell
# Winget (built into Windows 11)
winget install KopioRapido.KopioRapido

# Scoop (no admin required)
scoop bucket add kopiorapido https://github.com/KopioRapido/scoop-kopiorapido
scoop install kopiorapido                 # CLI
scoop install kopiorapido-gui             # GUI

# Chocolatey
choco install kopiorapido
```

### Manual Download

Download the latest release for your platform from the [Releases](https://github.com/KopioRapido/releases/releases) page.

## Quick Start

### CLI Usage

```bash
# Basic copy
kopiorapido copy /source /destination

# One-way sync (only newer/missing files)
kopiorapido sync /source /destination

# Mirror (exact replica)
kopiorapido mirror /source /destination

# Two-way sync
kopiorapido bidirectional-sync /path1 /path2

# Get help
kopiorapido --help
```

### GUI

Launch the KopioRapido application and follow the intuitive interface to select your operation type, source, and destination.

## Documentation

Full documentation, examples, and guides are available at [kopiorapido.com](https://kopiorapido.com).

## Licensing

- **Personal Use:** FREE for non-commercial, personal use
- **Commercial Use:** Requires a commercial license ($49/user)
  - Business, government, and academic environments
  - [Purchase a license](https://kopiorapido.com/#licensing) or contact sales@kopiorapido.com

See [LICENSE](LICENSE) for full terms.

## Support

- **Personal licenses:** Community support via [GitHub Issues](https://github.com/KopioRapido/releases/issues)
- **Commercial licenses:** Priority email support

## About This Repository

This is the public releases and issue tracking repository for KopioRapido. The source code is proprietary and maintained in a private repository.

**This repository contains:**
- 📦 Binary releases for all platforms
- 🐛 Issue tracking
- 📄 License and documentation
- 🔔 Release announcements

**For:** Installation, bug reports, feature requests, and discussions.

---

Made with ❤️ by KopioRapido

[Website](https://kopiorapido.com) • [Download](https://github.com/KopioRapido/releases/releases) • [Issues](https://github.com/KopioRapido/releases/issues)
