# Pack Pal in the home system

Written 2026-11-29. Part of the "Personal Data & Home System Plan". Pack Pal owns the family's
packing lists. The Personal Core does not keep packing lists of its own; it links here.

## Requirements

1. **Storage stays a JSON file** (`data/packing-data.json`, with `data/backups/`). It doesn't
   move to the home cluster.
2. **Backups.** `data/backups/` is copied nightly to the external drive and Google Drive.
   `data/` stays outside the Google Drive sync folder.
3. **Packing lists are reference lists, not tasks.** They never go into Google Tasks. A trip's
   "pack by Friday" reminder can be one Google Task that links to the trip in Pack Pal.
4. **Hosting.** Moves to the Ubuntu VM, starts on boot. It listens on 0.0.0.0 today so family
   phones on Wi-Fi can reach it; on the VM it keeps that on the home network and adds a
   Tailscale route for away from home.
5. **Family bookmarks** move once, with the VM's address and port 3300.

## Tasks

Filed as GitHub issues on 2026-11-29 (#9 to #11): [open issues](https://github.com/shawn-learn/pack-pal/issues). Issues labelled `needs-shawn` are waiting on Shawn. Moving this repo's other TODO lists into issues is #8.
Filed as GitHub issues on 2026-11-29 (#9 to #11): [open issues](https://github.com/shawn-learn/pack-pal/issues). Issues labelled `needs-shawn` are waiting on Shawn.
