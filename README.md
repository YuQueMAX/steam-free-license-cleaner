# Steam Free License Cleaner

[English](README.md) | [简体中文](README.zh-CN.md)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)

A zero-dependency static HTML generator that creates a browser script or one-click bookmarklet to batch-remove free game licenses on Steam.

## Features

- Visual controls for request delay, HTTP `429` backoff delay, max retries, and item limit
- Optional keyword include/exclude filtering (e.g. remove only `Demo` or `Playtest` licenses)
- Dry-run preview mode (`dryRun`) that logs matching items without deleting anything
- Generates both a DevTools Console script and a draggable one-click **Bookmarklet**
- Optional floating progress HUD on the Steam licenses page with pause, resume, and stop buttons
- Automatic `PackageID` extraction, deduplication, and dimmed rows for successfully removed items

## Usage

1. Open `index.html` (or host it on GitHub Pages) and adjust the options.
2. Open the signed-in [Steam Licenses page](https://store.steampowered.com/account/licenses/).
3. Run the tool in either way:
   - Drag **拖到书签栏：清除喜加一** to your bookmarks bar and click it on the Steam licenses page, **or**
   - Copy the generated script, press `F12` → **Console**, paste, and press Enter.

## How It Works

Due to browser CORS and Cookie security policies, a standalone webpage cannot directly send authenticated removal requests to `store.steampowered.com`. This tool generates a script that runs strictly locally on Steam's official page—no third-party server is involved and no account credentials are collected.

## License

[**MITNC-1.0** (`LicenseRef-MITNC-1.0`, MIT + NO CLAUDE)](LICENSE) — free to use, modify, and distribute, subject to the Section 2 NO CLAUDE exclusion.
