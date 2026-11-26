# OPMAP

An interactive atlas of the 16 Boolean operations on binary words.

**Local historical-import pilot — not yet published.**

## Run

The application is a single file: `opmap.html`. Serve this folder on localhost
with a static HTTP server and open that file in a modern browser with WebGPU.
The published program is available at https://www.tempolux.life/?scene=CARTRIDGES&lang=en.

## History

Each archived version changes the same `opmap.html`. The default branch ends at
the archived v8 source. Use the file's Git history to inspect each version and diff.
`variant/3d` preserves the 3D alternative without inserting it into the 2D sequence.
Snapshot tags preserve the original filenames; identical copies do not add fake edits.

This repository was reconstructed on 2026-11-26 from preserved HTML files.
Historical author dates are **filesystem modification proxies**, not independently
verified creation dates. Committer dates record the real import. The selected
parent sequence is a provisional reading order, not recovered original Git lineage.
Every source hash, original filename, date basis, alias and exclusion is recorded
in `history.json`. The source bytes were preserved exactly, including line endings.

No license has been selected for this separate repository in this local pilot.
The MIT license of the earlier Tempolux repository is not automatically applied
to every independently archived program.

## Inspect locally

```sh
git log --all --graph --oneline
git log --format=fuller -- opmap.html
git diff snapshot/opmap-v7 snapshot/opmap-v8 -- opmap.html
git show snapshot/opmap-v6:opmap.html
```

No remote is configured. The author email must be checked against the owner's
GitHub account before publication. GitHub profile attribution is conditional on
its contribution rules: https://docs.github.com/en/account-and-profile/reference/profile-contributions-reference
