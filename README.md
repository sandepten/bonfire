# Bonfire

A native Linux game save manager and sync vault built in [Blood](https://github.com/anomalyco/blood), with a dark Heroic Games Launcher–inspired desktop UI and a JSON-capable CLI for distro-hop-proof backups over an rclone cloud mount (such as Google Drive).

## Screenshots

### Library
![Bonfire Library with real game posters, status badges, and Google Drive mount status](docs/screenshots/library.jpg)

### Game Detail & Multi-Profile Saves
![Bonfire Game Detail view with hero poster, profile switcher, snapshots, archives, and Heroic wrapper snippet](docs/screenshots/game-detail.jpg)

## Why

Symlinking Wine/Proton save folders directly into an rclone FUSE mount risks file-locking issues and save corruption if connectivity drops mid-game. Bonfire keeps saves on fast local storage and syncs them atomically to a clean, human-readable per-game vault on your cloud mount, with three-way conflict detection and pre-overwrite snapshots.

## Cloud Vault Layout

```text
<cloud_root>/                     # default: ~/drive/Backups/GameSaves
├── registry.json
└── games/
    └── <slug>/
        ├── game.json             # metadata, live save paths, engine, archives
        ├── state.json            # last-synced file hashes for conflict detection
        ├── latest/               # uncompressed mirror of live saves
        ├── snapshots/            # timestamped backups taken before overwrites
        └── archive/              # legacy .zip/.rar/.7z save archives
```

## Features

- **Native GPU UI** (`pkg/ui` + `wgpu-native` v29 Vulkan):
  - Library grid with search, status filter chips, and deterministic geometric cover art
  - Attention view for modified, conflicted, or missing saves
  - Game Detail page with `Sync Now`, `Push`, `Pull`, `Snapshot`, `Restore`, conflict resolution, folder shortcuts, and a copyable launch-wrapper snippet
  - Discover view scanning Heroic sideload libraries, Wine/Proton prefixes, Steam `appmanifest_*.acf` / `compatdata`, and local game folders
  - Archives viewer, chronological activity log, and Settings view
- **Agent-friendly CLI** with `--json` on all commands (`list`, `status`, `add`, `remove`, `discover`, `onboard`, `sync`, `snapshot`, `restore`, `migrate`, `registry rebuild`, `config show`, `wrap`, `ui`).
- **Safe by default**: copy-only migration, dry-run defaults, pre-overwrite snapshots, atomic temp-write plus rename, and explicit conflict handling.

## Project Layout

```text
src/
├── main.blood                  # CLI vs desktop UI entrypoint
├── core/{model,store,sync}.blood
├── discover/{discover,art}.blood
├── cli/cli.blood
└── ui/{theme,app}.blood
tests/
├── store_sync_tests.blood
├── discover_cli_tests.blood
└── ui_tests.blood
```

## Build & Run

Requires Blood `0.0.24+`, Clang 19+, a Vulkan driver, `wgpu-native` v29 in `/usr/local`, and development headers for Wayland, XCB, `xkbcommon`, FreeType, HarfBuzz, and Fontconfig.

```sh
blood check
blood test
blood build -o bonfire
install -m 755 bonfire ~/.local/bin/bonfire
```

Run the desktop UI:

```sh
bonfire ui
bonfire ui --tab discover
bonfire ui --game <slug>
```

Run headless CLI commands:

```sh
bonfire discover --json
bonfire list
bonfire sync <slug> --dry-run
bonfire sync --all
bonfire profile list <slug>
bonfire profile add <slug> --id playthrough-2 --name "Playthrough 2"
bonfire art fetch --all
bonfire wrap --game <slug> -- <command...>
```

## Configuration

Optional config at `~/.config/bonfire/config.json`:

```json
{
  "cloud_root": "/home/you/drive/Backups/GameSaves",
  "local_vault": "/home/you/.local/share/bonfire/vault",
  "heroic_config": "/home/you/.config/heroic",
  "steam_root": "/home/you/.local/share/Steam",
  "state_dir": "/home/you/.local/state/bonfire",
  "games_roots": ["/home/you/Games"],
  "max_snapshots": 10
}
```
