# Ringworld releases

Built Ringworld apps and the version list. No source code.

- `data/versions.json` — the version list the launcher reads.
- `releases/ringworld-<id>.zip` — a built `Ringworld.app`.

The launcher fetches `data/versions.json` and installs a chosen version under
`~/Library/Application Support/Ringworld/versions/<id>/`.
