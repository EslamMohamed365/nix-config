# NIXOS-BTW — nix-config/ — 2026-12-19

- **Skill:** nixos-btw
- **Mode:** audit
- **Target:** `/home/eslam/nix-config`
- **Started:** 2026-12-19
- **Findings:** 10 (P0:1, P1:3, P2:4, P3:1, info:1)
- **Verification:** static review only — sandbox is Arch Linux with no `/nix/store`, so `nix flake check` / `nixos-rebuild` could not run.

---

## P0 — Must fix

- [ ] **#1 Plaintext initialPassword committed in repo**
  - **File:** `modules/nixos/users.nix:6`
  - **Description:** `initialPassword = "mypasswd"` stores a weak, publicly known password in the repository and uses it on first boot. If the account is not changed after install, anyone with the repo can log in.
  - **Suggested action:** Remove the literal password. Use `hashedPasswordFile` (sops-nix/agenix or a secret file) or `initialHashedPassword` generated from a secret, and document/rotate it after first boot. Consider `users.mutableUsers = false` once the password is managed declaratively.
  - **Fix applied:** _to be filled by implementer_

## P1 — Should fix

- [ ] **#2 `accept-flake-config = true` trusts arbitrary flake config**
  - **File:** `modules/nixos/nix-config.nix:11`
  - **Description:** Accepting `nixConfig` from any flake lets an untrusted flake influence store settings during evaluation/use. It is not needed for the normal rebuild flow.
  - **Suggested action:** Remove the setting or set it to `false`. Keep the one-off `--option accept-flake-config true` in `install.sh` only for the trusted installer path.
  - **Fix applied:** _to be filled by implementer_

- [ ] **#3 Screenshot Edit action passes multi-word `$MODE` as one argument**
  - **File:** `scripts/fuzzel/screenshot.sh:32`
  - **Description:** `hyprshot "$MODE" --raw -s` quotes a string like `-m region -z`, so hyprshot receives one invalid argument. Save & Copy and Clipboard Only work, but the Edit (Satty) action is broken.
  - **Suggested action:** Build an argument array (`MODE=(-m region -z)` and `"${MODE[@]}"`) or use an unquoted expansion consistently; then test all three actions.
  - **Fix applied:** _to be filled by implementer_

- [ ] **#4 Wildcard `safe.directory '*'` configured as root in installer**
  - **File:** `install.sh:23`
  - **Description:** `sudo git config --global --add safe.directory '*'` disables Git's repository ownership protection for every repository root touches.
  - **Suggested action:** Add only the checkout path (`sudo git config --global --add safe.directory "$SCRIPT_DIR"`) and remove the broad wildcard entry.
  - **Fix applied:** _to be filled by implementer_

## P2 — Nice to fix

- [ ] **#5 Installer uses unpinned `disko/latest`**
  - **File:** `install.sh:24-25`
  - **Description:** The flake pins a `disko` revision, but the installer runs `github:nix-community/disko/latest#disko-install`, so the installer can behave differently from the locked configuration.
  - **Suggested action:** Pin the installer URL to the same `disko` rev in `flake.lock`, or expose/use the already-locked `inputs.disko` package/overlay.
  - **Fix applied:** _to be filled by implementer_

- [ ] **#6 Hyprland binds point at mutable repo scripts with unmanaged runtime deps**
  - **File:** `modules/home-manager/active-config/hyprland.nix:434,446`; `scripts/fuzzel/*.sh`
  - **Description:** Keybinds execute scripts from `$HOME/nix-config/scripts/...` instead of a store path. Moving/renaming the checkout breaks binds, and scripts rely on ambient tools (`gawk`, `cliphist`, `fuzzel`, `hyprshot`, `satty`, `wl-copy`) that may not all be on `PATH`.
  - **Suggested action:** Package the scripts with `pkgs.writeShellApplication` (or `callPackage` with `runtimeInputs`) and install them via `home.packages` or `xdg.configFile`; reference the Nix store paths in Hyprland binds.
  - **Fix applied:** _to be filled by implementer_

- [ ] **#7 No automatic Nix store GC or optimisation**
  - **File:** `modules/nixos/nix-config.nix`
  - **Description:** Store cleanup relies on manually running `nh clean`; `nix.gc.automatic` and automatic optimise are not configured. The store will grow between manual cleanups.
  - **Suggested action:** Enable `nix.gc.automatic = true` (for example weekly, `--delete-older-than 14d`) and either `nix.settings.auto-optimise-store = true` or `nix.optimise.automatic = true`; keep `nh clean` for manual runs.
  - **Fix applied:** _to be filled by implementer_

- [ ] **#8 Dead/duplicate Nix surfaces and unused flake input**
  - **File:** `flake.nix:22-25,56-68`; `modules/wrappers/nvim.nix`; `modules/wrappers/tmux.nix`; `modules/home-manager/deactivate-config/*.nix`
  - **Description:** `llm-agents` is declared but never referenced. There are two Neovim setups (`packages.neovim` wrapper and the active Home Manager `programs.nvf`), plus a tmux wrapper output that is not installed. `deactivate-config/` is outside the active import tree. This makes intent unclear and increases maintenance/build surface.
  - **Suggested action:** Drop `llm-agents` from `flake.nix` and lockfile; choose one Neovim configuration (nvf is active in Home Manager); either install or remove `flake.wrappers.tmux`; document or delete `deactivate-config/` so inactive configs are not confused with active ones.
  - **Fix applied:** _to be filled by implementer_

## P3 — Backlog

- [ ] **#9 Thunar lacks gvfs and tumbler services**
  - **File:** `modules/nixos/thunar.nix`
  - **Description:** Thunar archive/volume plugins are enabled, but `services.gvfs` (trash/network mounts) and `services.tumbler` (thumbnails) are not enabled. The inline comment `# optional, add if needed` on `thunar-volman` is stale.
  - **Suggested action:** Add `services.gvfs.enable = true;` and `services.tumbler.enable = true;`, and remove the stale comment.
  - **Fix applied:** _to be filled by implementer_

## Info

- [ ] **#10 Working tree has deleted/untracked skill files**
  - **File:** `.agents/skills/`
  - **Description:** 75 tracked skill files are deleted in the working tree and `.agents/skills/nix-best-practices/` is untracked. Because flakes and `install.sh` evaluate the Git tree, uncommitted state is easy to lose or accidentally exclude.
  - **Suggested action:** Commit the intended skill deletions/additions (or restore them), and keep the tree clean before rebuilds/installs. Consider ignoring local audit output if it should not be committed.
  - **Fix applied:** _to be filled by implementer_

---

## Conclusion

| #  | Type   | Priority | Summary                                | Action     |
|----|--------|----------|----------------------------------------|------------|
| 1  | found  | P0       | Plaintext initialPassword committed    | recommend  |
| 2  | found  | P1       | accept-flake-config trusts any flake   | recommend  |
| 3  | found  | P1       | Screenshot Edit mode broken by quoting | recommend  |
| 4  | found  | P1       | Wildcard git safe.directory installer  | recommend  |
| 5  | found  | P2       | Installer uses unpinned disko latest   | recommend  |
| 6  | found  | P2       | Hyprland scripts unmanaged repo paths  | proposed   |
| 7  | rec    | P2       | No automatic Nix GC or store optimise  | proposed   |
| 8  | rec    | P2       | Dead/duplicate surfaces; unused input  | proposed   |
| 9  | rec    | P3       | Thunar lacks gvfs/tumbler services     | proposed   |
| 10 | found  | info     | Dirty tree: deleted/untracked skills   | recommend  |
