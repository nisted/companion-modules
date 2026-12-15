# companion-modules

An optional offline bundle of Nige's Bitfocus Companion modules. Each module lives, builds and downloads on its
own; this repo only builds them together, for installing everything on a rig in one go.

| Module | Repo |
| --- | --- |
| OBS Audio | [companion-module-obs-audio](https://github.com/nisted/companion-module-obs-audio) |
| ATEM Audio (pre-release, untested on hardware) | [companion-module-atem-audio](https://github.com/nisted/companion-module-atem-audio) |
| Allen & Heath SQ rebel (on the official 4.0): Grid faders with pickup, Grid presets, A&H remote link for names and channel processing | [companion-module-allenheath-sq, `grid-4` branch](https://github.com/nisted/companion-module-allenheath-sq/tree/grid-4) |
| Intech Studio Grid surface | [companion-surface-intech-grid](https://github.com/nisted/companion-surface-intech-grid) |
| Logitech MX Creative Dialpad surface | [companion-surface-logitech-mx-dialpad](https://github.com/nisted/companion-surface-logitech-mx-dialpad) |
| Akai APC surface (all models) | [companion-surface-akai-apc](https://github.com/nisted/companion-surface-akai-apc) |
| Roland V-160HD rebel (Input 1-20 everywhere, named or low-level commands, paced polling, presets; pre-release) | [companion-module-roland-v160hd, `rebel` branch](https://github.com/nisted/companion-module-roland-v160hd/tree/rebel) |
| OSCPoint rebel (several PowerPoint machines in one connection, main/backup sync, [OSCPoint Droid](https://github.com/nisted/oscpoint-droid/releases/latest); pre-release) | [companion-module-zinc-oscpoint, `rebel-point` branch](https://github.com/nisted/companion-module-zinc-oscpoint/tree/rebel-point) |
| Avolites Titan rebel (expressions on every field, Set connection settings, playback names/pictures/levels presets; pre-release) | [companion-module-avolites-titan, `rebel` branch](https://github.com/nisted/companion-module-avolites-titan/tree/rebel) |
| Comms Remote (mic mute and volume box, OSC) | [companion-module-comms-remote](https://github.com/nisted/companion-module-comms-remote) |
| Comms Remote surface (the box's 3x2 touch grid, USB) | [companion-surface-comms-remote](https://github.com/nisted/companion-surface-comms-remote) |

## Downloads

The Build workflow publishes two artifacts on every push (and attaches them to a release for `v*` tags). A push to
`main` with a version in `BUNDLE_VERSION` that hasn't been released yet publishes it as a pre-release, with notes from
`.github/RELEASE_NOTES.md`:

- **companion-nige-modules**: each module as its own `.tgz`. In Companion: Modules → **Import module package**,
  one at a time.
- **companion-nige-modules-bundle**: one `.tgz` with every module. In Companion: Modules → **Import offline module
  bundle**. Companion installs each module version it doesn't already have and skips ones it does.

Use the bundle with **Import offline module bundle** only. Given to **Import module package**, Companion rejects it
with "Doesn't look like a valid module, missing manifest", because that option expects a single module.

## Adding a module

Add its public repo and branch as a line in `bundle-modules.txt`.

## Rebel Watch 🍹

Every module here is one of **the Rebels**: some are Nige's own originals, and some are built on someone else's module. Those ones are listed in `rebels.json`, and they need to keep up with the original. Every morning, Rebel Watch (`.github/workflows/rebel-watch.yml`) checks each original module for a new release. When one turns up, it merges the new version into the rebel on a fresh `rebel-watch/<version>` branch in the rebel's repo, and:

- **merges cleanly:** opens a pull request there, so the build runs and you get an email
- **clashes:** opens an issue listing the clashing files, so it can be ported by hand

It remembers what it has already seen in `rebel-state.json`. Run it any time from **Actions → Rebel Watch → Run workflow**.

### The one-off token

Rebel Watch needs a GitHub token that can write to the rebel repos:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name it `rebel-watch`, and pick an expiry.
3. **Repository access:** *Only select repositories* → every repo named in `rebels.json`.
4. **Permissions:** *Contents*, *Pull requests* and *Issues*, all **Read and write**.
5. Copy the token, then in this repo: **Settings → Secrets and variables → Actions → New repository secret**, named `REBEL_WATCH_TOKEN`.

To add a rebel, add it to `rebels.json` (and its repo to the token).
