# Proxy Browser Launcher

This project launches Chrome, Safari, or Firefox with proxy settings configured from a `.env` file using Playwright.

## Prerequisites

This project uses [mise](https://mise.jdx.dev/) to install Bun and [hk](https://hk.jdx.dev/). The `mise.lock` file records tool versions, download URLs, and checksums. Bun installs dependencies and runs the TypeScript entry point directly.

### Installing mise

If you don't have mise installed, install it using one of the following methods:

- **macOS (with Homebrew):**

  ```bash
  brew install mise
  ```

- **Other platforms:**
  Refer to the [mise installation guide](https://mise.jdx.dev/getting-started.html).

After installation, ensure mise is activated in your shell (follow the post-installation steps in the mise documentation).

## Setup

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd proxy-browser
   ```

2. Install dependencies:

   ```bash
   mise install
   bun install --frozen-lockfile
   ```

3. Install Playwright browsers:

   ```bash
   bun --bun run playwright install --with-deps
   ```

4. Configure proxy settings in `.env` file (copy from `.env.example`):

   ```bash
   cp .env.example .env
   # Edit .env with your proxy details
   ```

   Set `NAVIGATION_TIMEOUT_MS` in `.env` to control the initial page navigation timeout in milliseconds (default: `30000`). Use `0` to disable the timeout. Unset or blank values use the default; invalid values cause an error before the browser launches. This setting does not affect the browser launch timeout.

5. Run the project with your preferred browser:

   **Chrome:**

   ```bash
   bun run chrome
   # With storage state:
   bun run chrome:storage
   ```

   **Safari (default):**

   ```bash
   bun run safari
   # With storage state:
   bun run safari:storage
   ```

   **Firefox:**

   ```bash
   bun run firefox
   # With storage state:
   bun run firefox:storage
   ```

   You can also run the launcher directly:

   ```bash
   bun index.ts [chrome|safari|firefox] [--with-storage]
   ```

This will launch the selected browser with the proxy settings applied. The `:storage` variants automatically load and save browser state (cookies, localStorage, etc.).

## Updating

Run the following commands from the repository directory to update the source, Bun, dependencies, and Playwright browsers:

```bash
git pull --ff-only
mise install
bun install --frozen-lockfile
bun --bun run playwright install --with-deps
```

## Git hooks

`mise install` automatically runs `hk install --mise` to register Git hooks for this clone. Before each commit, hk formats staged files with `bun fmt`, runs `bun lint --type-aware --max-warnings=0 index.ts`, and checks project types with `bun check`. Lint warnings fail both the commit and CI. Run `hk check --all` to run all checks without modifying files.

## Dependency updates

To upgrade Bun manually to the latest release, run `mise upgrade --bump bun` and commit the changes to `.mise.toml` and `mise.lock`. CI runs `mise lock --check` to catch missing lockfile updates.

Enable Renovate for this repository and require the `Format, lint and type check` status check on `main`. CI runs `hk validate` followed by `hk check --all --no-fail-fast` to report formatting, lint, and type errors in the same run. Renovate automatically merges minor updates, patch updates, and weekly lock file maintenance PRs after checks pass.

## License

This project is licensed under the [DO WHAT THE FUCK YOU WANT TO PUBLIC LICENSE, Version 2](LICENSE).

Copyright notice is as follows:

```txt
Copyright (C) 2025 horyu
```
