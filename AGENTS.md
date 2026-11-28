## WP-CLI for Local by Flywheel

When running WP-CLI commands against a Local by Flywheel site, **always use the `local-wp` wrapper** — never run bare `wp` commands. The wrapper resolves the correct PHP/MySQL binaries from Local's lightning-services and auto-detects the target site from the current working directory.

### How to invoke

```bash
# Preferred: the local-wp command (on PATH)
local-wp <wp-cli-command...>

# Fallback: the wrapper script itself
bash ~/.local/share/wp-cli-local/scripts/wp <wp-cli-command...>
```

### Targeting a site

- The wrapper auto-detects the site from the CWD. Run it from inside the site directory (for example `~/Local Sites/<site>/app/public`).
- If auto-detection fails, use `-s <name>` or `--site=<name>`. It is a case-insensitive substring match (`-s my` matches `my-site`, `myapp`, `amy-site`).
- Use `--list` to show all sites with their running/halted status.
- The target site **must be running** in Local. Its site-specific `php.ini` only exists while it runs.

### Examples

```bash
local-wp plugin list
local-wp -s my-site plugin list
local-wp cache flush
local-wp option get siteurl
local-wp db query "SELECT * FROM wp_options LIMIT 5;"
local-wp --list
```

### Requirements

- macOS (Apple Silicon or Intel)
- Local by Flywheel installed, with sites listed in `~/Library/Application Support/Local/sites.json`
- WP-CLI installed (`brew install wp-cli`)
- Python 3

If `local-wp` is not found, install the package (see `README.md`) or put the wrapper on your PATH:

```bash
mkdir -p ~/bin
ln -sfn ~/.local/share/wp-cli-local/scripts/wp ~/bin/local-wp
export PATH="$HOME/bin:$PATH"
```
