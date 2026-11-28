<!-- PORTFOLIO_STATE:START company=Wicked Sick hash=795900a0 last_sync=2026-11-28T20:53Z -->
## Portfolio context (auto-generated — do not edit between the markers)

Repo company: **Wicked Sick**. Full inventory at `wicked-repo-inventory/PORTFOLIO_STATE.md` (canonical in Notion → Engineering Inventory).

**Secrets:** API credentials live in 1Password (Wicked Sick account), never in committed files. Map env vars to `op://vault/item/field` references in a committed `.env.op` (paths only, no secret values) and run via `op run --env-file=.env.op -- <cmd>` so secrets exist only for that process. Don't hardcode keys or commit real values.

Portfolio lists are omitted because this repo is public. See the inventory for related repos.
<!-- PORTFOLIO_STATE:END -->


# Repository Guidelines

## Project Structure

- `plugin.json` & `mcp.json` — canonical plugin metadata and remote Streamable HTTP MCP endpoint.
- `skills/` — seven astronomy workflows and bundled reference documents.
- `scripts/package.py` — generator, validator, and archive builder for multi-vendor client manifests.
- `tests/` — offline regression test suite (`unittest`).

## Development and Validation

Edit `plugin.json` and `mcp.json`, then regenerate and validate:

- `python3 scripts/package.py generate`
- `python3 scripts/package.py check`
- `python3 -m unittest discover -s tests -v`
- `git diff --check`

## Cloud agent environment

Cursor Cloud Agents run `bash .cursor/install.sh` (see `.cursor/environment.json`). The script is idempotent and non-interactive. It requires Python 3.11 or newer and creates `.venv`. This repository has no lockfile and no third-party dependencies, so the virtualenv is not seeded with packages. There is no local server to start.

From the repository root, after install:

- `.venv/bin/python scripts/package.py check`
- `.venv/bin/python -m unittest discover -s tests -v`
- `.venv/bin/python scripts/package.py --help`
- `git diff --check`

Packaging and the test suite stay offline. They do not read API keys or database URLs, and they do not call the remote MCP endpoint. The installer does not read API keys or database URLs, and it does not call the remote MCP endpoint. Creating `.venv` is offline when `ensurepip` is already present. When `ensurepip` is missing, `.cursor/install.sh` runs `apt-get update` and installs the matching `python3-venv` packages from the package mirror.
