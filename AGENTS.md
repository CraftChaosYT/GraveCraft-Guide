# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML site (GraveCraft Guide) with no build tools, package managers, or backend services.

### Running the site

Serve the files with Python's built-in HTTP server:

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/index.html` in a browser.

### Pages

- `index.html` — Homepage
- `mods.html` — Mod list with CurseForge links
- `spawn.html` — Mob spawning by biome
- `tips.html` — Beginner tips
- `controls.html` — Referenced in navigation but does not exist yet

### Notes

- There are no dependencies, build steps, linters, or automated tests.
- No package manager files exist (`package.json`, `requirements.txt`, etc.).
- The site uses inline CSS with no external stylesheets or JavaScript.
