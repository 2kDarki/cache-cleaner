# Cache Cleaner 🧹

A beautiful terminal tool to clean cache from various package managers with rich visual feedback.

## Features

- **Beautiful UI**: Uses Rich for terminal beautification
- **Live Status**: See real-time progress with colored indicators
- **Multiple Package Managers**: Supports pip, npm, yarn, cargo, gem, composer, apt, brew, and go
- **Verbose Mode**: See detailed information about what's being cleaned
- **Dry Run**: Preview what would be cleaned without making changes
- **Force Mode**: Clean system caches that require sudo

## Installation

```bash
pip install cache-cleaner
```

Or install from source
```bash
git clone <repository-url>
cd cache-cleaner
pip install -e .
```

## Usage

```bash
# Clean all caches
cache-clean

# Preview what would be cleaned
cache-clean --dry-run

# Show detailed output
cache-clean --verbose

# Clean system caches (requires sudo)
cache-clean --force

# Show help
cache-clean --help
```

## Example output

### Normal Mode

```bash
$ cache-clean
✔ cleaned pip cache
✔ cleaned npm cache
✖ clean yarn cache (yarn not installed)
✔ cleaned cargo cache
✖ clean gem (No gem cache found)
⠼ cleaning composer cache
○ clean apt cache
○ clean brew cache 
○ clean go cache
```

### Verbose Mode

```bash
$ cache-clean --verbose
✔ pip - Cleaned 245.6MB
  Cache location: /Users/username/Library/Caches/pip
  Cache size: 245.6MB
  deleted path/to/file
  deleted path/to/file
  ...
✔ npm - Cleaned 128.3MB
  Cache location: /Users/username/.npm
  Cache size: 128.3MB
  deleted path/to/file
  deleted path/to/file
  ...
✖ yarn - yarn not installed
⠼ cargo - Cleaned 1.2GB
  Cache location: /Users/username/.cargo/registry
  Cache size: 1.2GB
  deleted path/to/file
  ...
  deleting path/to/file
```

## [Licence](LICENCE)

