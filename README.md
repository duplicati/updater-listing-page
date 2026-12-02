# updater-listing-page

A Single Page Application (SPA) that loads Duplicati release data and displays a filterable table of available downloads.

This page is used to show the contents on https://updates.duplicati.com/stable/

## Overview

This application fetches release information and presents it in an interactive interface where users can filter by:

- **Operating System**: Windows, macOS, Linux, or All
- **Package Type**: GUI, CLI, Agent, or All
- **Architecture**: x64, x86, ARM64, ARMv7, or All

## Files

### Main Application

- **`loader-v4-index.html`** - The current version (v4) of the download listing page. Adds a "Most common" section, explained package types, separate Synology and QNAP platforms, a Linux package format filter, and an "Other versions" section linking to the other release channels.

- **`loader-v3-index.html`** - The previous version (v3) of the listing page, with the card layout and OS, type and architecture filters.

- **`loader-v2-index.html`** - The original version (v2) of the listing page. This was the initial implementation.

### Testing Assets

- **`latest-v2.json`** - Sample release data file used for local testing purposes.

- **`duplicati-logo.png`** - The Duplicati logo included for easier local testing when running the page directly.

## Usage

The page can be accessed directly via URL parameters:

- `?channel=stable` - Select release channel (stable, beta, canary, experimental, debug)
- `?version=latest` - Select specific version or "latest"

When running locally (via `file://` protocol or `localhost`), the application will automatically use `latest-v2.json` for testing.

In v4, adding an explicit `?channel=` while running locally loads the live data for that channel from `https://updates.duplicati.com` instead of the sample file, which makes it possible to test the channel switching. Serve the folder over HTTP for local testing (for example `python3 -m http.server`), since browsers block `fetch` from `file://` pages.

## Features

- Light and dark themed responsive design
- "Most common" shortcuts for Windows (x64 MSI), macOS (ARM64 DMG) and Linux (x64 DEB and RPM)
- Tab-based platform filtering, with Synology and QNAP as their own platforms
- Type and architecture filtering, with an explanation of each package type
- Linux package format filtering (DEB, RPM, AppImage, ZIP)
- "Other versions" links to the other release channels, with their latest version
- Download links with file size display
- MD5 and SHA256 hash verification
- One-click hash copying to clipboard
- Direct links to Docker images and source code
