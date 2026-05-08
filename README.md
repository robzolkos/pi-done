# pi-done

[![npm version](https://img.shields.io/npm/v/pi-done.svg)](https://www.npmjs.com/package/pi-done)

A small [pi](https://pi.dev) package that adds a `/done` command.

`/done` is for wrapping up work in a git repository. It checks that the working tree is clean, returns to the repository's default branch, pulls the latest changes, and starts a fresh pi session.

## What it does

When you run `/done`, the extension:

1. Runs `git status --porcelain` and stops if there are uncommitted or untracked changes.
2. Finds the default branch from `origin/HEAD`, then falls back to `main` or `master`.
3. Checks out that branch.
4. Runs `git pull --ff-only`.
5. Starts a new pi session.

## Installation

### From npm

```bash
pi install npm:pi-done
```

Try it for one run without installing:

```bash
pi -e npm:pi-done
```

### From a local checkout

```bash
git clone https://github.com/robzolkos/pi-done.git
cd pi-done
pi install ./
```

Or use it temporarily:

```bash
pi -e ./
```

## Usage

Inside pi, run:

```text
/done
```

If your working tree is dirty, `/done` will refuse to switch branches. Commit or stash first, then run `/done` again.

## Package layout

This package uses pi's npm package manifest format:

```json
{
  "keywords": ["pi-package"],
  "pi": {
    "extensions": ["./src/index.ts"]
  }
}
```

Pi loads TypeScript extensions through its runtime loader, so the package ships the source file directly.

## Development

```bash
npm install
npm run check
npm run pack:dry-run
```

The extension entry point is [`src/index.ts`](src/index.ts).

## License

MIT

## Publishing

This repository is ready to publish as an unscoped npm package:

```bash
npm publish
```

After publication, pi users can install it with:

```bash
pi install npm:pi-done
```
