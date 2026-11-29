# The Toolshed

Two searchable, categorised directories: The Toolshed (273 entries) and OSINT4ME (632 entries).
Open `index.html` to switch between them in one self-contained page. Each catalog has its own search, collapsible tree, per-tool "Details", and interactive graph view.

## Files

```
index.html             combined page with both catalogs
toolshed_src/
├── tools.json         The Toolshed data
├── osint4me.json      OSINT4ME data
├── template.html      page layout, CSS and JS (rarely touched)
├── index_template.html combined-page tabs and embedded catalog views
└── toolshed.py        generator, validator and `add` command
README.md              this file
```

`tools.json` and `osint4me.json` are the catalog sources. The build creates `index.html` with both catalogs embedded. Generated HTML is overwritten on every build, so hand edits are lost. Requires Python 3 (standard library only).

## Adding an entry

```bash
python3 toolshed_src/toolshed.py add \
  --name "Name" --url https://example.com --desc "One-line description." \
  --group "Developer & IT Ops/Regex" \
  --insight "Optional tip shown under Details." \
  --related "Regex101" "Regexper" --new
```

The command adds the entry to `tools.json`, sorts it alphabetically, validates the data,
and rebuilds all three HTML outputs. Counts and the graph update automatically.

- **New subgroup:** use `--group "Domain/New Subgroup"` and add `--use_for "what you would use it for"`.
- **New domain:** use a new name before the slash; it is created automatically.
- **NEW tag:** `--new` marks the entry. Tags are not dated, so remove `"new": true` in `tools.json` when no longer wanted.

You can edit either catalog JSON by hand and run:

```bash
python3 toolshed_src/toolshed.py build
```

To validate both catalogs without writing HTML: `python3 toolshed_src/toolshed.py check`.

### Entry format in tools.json

```json
{
  "name": "Regex101",
  "url": "https://regex101.com/",
  "desc": "One-line description.",
  "insight": "Optional text shown under Details.",
  "related": ["Regexper"],
  "new": true
}
```

Only `name`, `url` and `desc` are required for linked entries. An entry with no URL is retained as plain text and produces a warning. A related link only needs to be listed on one of the two tools.

## What the validator checks

Errors (block the build):
- duplicate tool names in `tools.json`, or an invalid non-empty URL
- a related name that does not exist (catches typos)
- a tool related to itself
- a missing description

Warnings (build continues):
- missing URLs and duplicate tool names in `osint4me.json`
- a missing insight
- a subgroup with fewer than 3 tools
- a duplicate URL

## What updates automatically vs. manually

| Item | Behaviour |
|---|---|
| Search index, total and per-group counts | Automatic |
| Graph node, colour by domain, same-group links | Automatic |
| "Use it for" text under Details | From the subgroup's `use_for` |
| Solid "related" lines in the graph | Needs `related` entries |
| Insight text | Needs `insight`; otherwise only "Use it for" is shown |
| Removing the NEW tag | Manual |

A subgroup with a single entry gets no same-group links in the graph, so avoid tiny groups.

## Exporting bookmarks

Generate a browser-importable bookmarks file from the Toolshed catalog (`tools.json`) with:

```bash
python3 toolshed_src/bookmarks.py
```

This writes `bookmarks.html` in the project root, organized into domain and subgroup folders. Import that HTML file through your browser bookmark manager. Run the command again after changing `tools.json` to refresh the export. This script does not export `osint4me.json`.

## Copying the page to another machine

Copy `index.html` itself (scp, email, download). Do **not** use the browser's "Save page as":
that stores the page after its script has run, and the saved copy opens with duplicated buttons.
The script now removes leftover injected elements and guards against running twice, but a plain file copy is the safe way.

## Layout of the domains

1. Security: Attack & Defense (threat intel, malware, vulnerabilities, offensive references, web/TLS/email checks, courses, labs and CTFs)
2. Security: Recon & OSINT
3. Security: Privacy & Secure Sharing
4. Developer & IT Ops
5. Design & Media
6. Learning & Research
7. Productivity & Workspace
8. Everyday Life & Fun
9. Directories & Discovery

Each tool has one home; cross-links live in search and in the graph view.

## Notes

- The "Content review" line (28 November 2026) lives in the `meta` section of `tools.json`. Update it when you re-check links.
  Link reachability has not been exhaustively verified.
- The title ("The Toolshed") is also in `meta` and can be changed there.
