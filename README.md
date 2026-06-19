# Caught Demo Archive

Demo archive for caught archive entries.

## Statistics

| Metric | Value |
| :-- | --: |
| Maps | 1 |
| Archived PBs | 1 |
| Latest Update | 2025-12-13 |

## Structure

| Path | Contents |
| :-- | :-- |
| `manifest.json` | Repository summary and per-map manifest pointers |
| `maps/<map>/manifest.json` | Runs archived for one map |
| `maps/<map>/*.zip` | Demo archive files |

## Access

Use `manifest.json` as the entry point. Each map manifest contains archive filenames and byte ranges for files inside each zip.
