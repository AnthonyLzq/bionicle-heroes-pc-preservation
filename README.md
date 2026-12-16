# BIONICLE Heroes PC Preservation (2006)

Working preservation and playability restoration for **BIONICLE Heroes** (2006, Windows, Traveller's Tales / Eidos), tested on the ROG Ally X.

- Portfolio guide: https://www.anthonylzq.dev/preservation/bionicle-heroes/
- Archive.org item: https://archive.org/details/bionicle-heroes-pc-preservation-pack

## Contents

- `preservation-guides/bionicle-heroes.md` - the working configuration: verified No DRM source with SHA-256, silent MSI install, the working-directory launch fix, controls, Steam Input and the problem/fix table.
- `preservation-guides/steam-layouts/` - the Steam Input layout (.vdf) for the ROG Ally X.
- `configs/bionicle-heroes/steam-input/` - the same layout plus the Steam grid art, with the mapping in its README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Source

`Bionicle-Heroes_Win_EN_ISO-Version-No-DRM.zip` (MyAbandonware), SHA-256 `7821fcb3e105710efad55334daaeaf5315bc17995e58926c4cc803c4c4b2f1d7`; the extracted `BIONICLE Heroes (PC) (No DRM).iso` is the identity anchor.
