# smartbox2mqtt

- **Feature tracking and Helki protocol history (`PROJECT.md`):** Read before changing socket reconnection, per-node availability, or offline command queuing. Track new work as `## Feature N: Name` with `- [x] <task> @done(YYYY-MM-DD)` items (nested checklists allowed).
- **Upstream references (`reference/`):** Gitignored checkouts of `hass-smartbox`, `smartbox`, `homebridge-technotherm`, and `jandado-smartbox` for checking Helki API behavior. Populate or update with `./scripts/pull-references.sh`.
- **Runtime on `minix`:** `smartbox2mqtt.service` (`../home-configuration/nix/hosts/minix/home.nix`) runs `node src/index.js` directly from this checkout with sops-managed config at `~/.config/smartbox2mqtt/config.json`.
