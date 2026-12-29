# vcvrack-reference

The reference library for the StrayAlien VCV Rack plugins (the sibling `vcvrack` repo): service manuals, schematics, catalogues, brochures and photographs of the Roland System-100m, the Moog 900 series and Behringer's re-creations. **Third-party copyright: this repo stays private.**

- `roland-100m/`, `moog-system-55/`, `behringer/`, `behringer-900/`: as they were under `vcvrack/refs/`.
- **The manifest** of every file (size, sha256, title, source URL, date retrieved, rights, which notes cite it) is `vcvrack/docs/refs-manifest.csv`; see `vcvrack/docs/refs.md`. `vcvrack/tools/refs_manifest.py check` verifies this folder against it; `update` adds new files and drops removed ones.
