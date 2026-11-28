# wp-cli-local

A WP-CLI wrapper for [Local by Flywheel](https://localwp.com/) sites on macOS. Run it from your own terminal as `local-wp`, or let an AI coding agent run it for you: the instructions for agents are included.

Auto-detects the target site from your working directory, resolves the correct PHP/MySQL binaries from Local's lightning-services, and forwards commands through WP-CLI. Supports fuzzy site name matching, site status checks, and optional direnv setup.

## Features

- **Auto-detection** — matches your CWD against Local's `sites.json` to find the right site
- **Fuzzy matching** — use `-s mysite` to target a site by partial name
- **Site status check** — warns you if the target site isn't running
- **Architecture-aware** — works on both Apple Silicon and Intel Macs
- **direnv setup** — optional `setup-direnv` script for bare `wp` commands in your terminal

## Requirements

- macOS (Apple Silicon or Intel)
- [Local by Flywheel](https://localwp.com/) installed with sites
- [WP-CLI](https://wp-cli.org/) installed (`brew install wp-cli`)
- Python 3 (pre-installed on macOS)

## Install

### Option A — Installer (recommended)

Unzip the package, open Terminal in the unzipped folder, and run:

```bash
bash install.sh
```

The installer checks your requirements, copies the package to `~/.local/share/wp-cli-local`, and links the wrapper as `~/bin/local-wp`. It does not use sudo. If `~/bin` is not on your PATH, it prints the one line to add to your shell config.

If `~/.local/share/wp-cli-local` already exists, the installer keeps that copy. To update, replace the folder with the new package.

### Option B — Git clone

```bash
git clone https://github.com/dwindiramadhana/wp-cli-local.git ~/.local/share/wp-cli-local
chmod +x ~/.local/share/wp-cli-local/scripts/wp
mkdir -p ~/bin && ln -sfn ~/.local/share/wp-cli-local/scripts/wp ~/bin/local-wp
```

## Usage

### Your terminal

```bash
local-wp plugin list
local-wp -s my-site cache flush

# or, without the symlink
bash ~/.local/share/wp-cli-local/scripts/wp plugin list
```

### AI coding agents

The included `AGENTS.md` tells an agent to use the wrapper instead of bare `wp` commands. Copy it into the root of your project:

```bash
cp ~/.local/share/wp-cli-local/AGENTS.md /path/to/your/project/AGENTS.md
```

An agent that can run commands from your PATH can also call `local-wp` directly, so you can ask in plain words:

```
"list plugins on my site"
"flush the cache"
"run wp db query to find all draft posts"
"what's the siteurl option?"
```

If your agent looks for skill folders (`SKILL.md`), you can symlink this package into its skills directory instead of copying `AGENTS.md`.

## direnv setup (optional)

If you want bare `wp` commands in your terminal without the wrapper:

```bash
# Generate .envrc files for all Local sites
bash ~/.local/share/wp-cli-local/scripts/setup-direnv

# Then cd into a site directory and allow direnv
cd ~/Local\ Sites/my-site
direnv allow

# Now you can use wp directly
wp --path=./app/public plugin list
```

Requires [direnv](https://direnv.net/) (`brew install direnv`).

## Wrapper script usage

```bash
WP="bash ~/.local/share/wp-cli-local/scripts/wp"

# Auto-detect (run from inside a Local site directory)
$WP plugin list

# Explicit site
$WP -s my-site plugin list

# Fuzzy match
$WP -s my plugin list

# List all sites
$WP --list
```

## Limitations

- macOS only. The wrapper reads Local's own files (`sites.json`, `lightning-services`, `run/<site-id>/conf`). These are not a documented API, so a future Local update could change them.
- Tested with MySQL-based Local sites. MariaDB sites have not been tested; if the database binaries are missing the wrapper says so instead of failing silently.
- The target site should be running in Local, because its `php.ini` only exists while it runs.

## Tests

The test suite builds a fake Local layout in a temporary folder, so it needs no Local install and does not touch your real sites:

```bash
bash tests/test.sh
```

## License

MIT
