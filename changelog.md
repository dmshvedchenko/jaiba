## 10 (2026.10, Cargo 2026.10.0)

- Press Ctrl+V at login or in the main list to choose a configured vault directly.
- Navigate with arrows, j/k or Home/End. Enter switches vaults and Esc cancels.
- Switching locks the previous vault and requires authentication for the selected vault.

## 9 (2026.9, Cargo 2026.9.0)

- Add optional per-vault YubiKey authentication with primary priority, backup selection and macOS disconnect locking.
- Pin the authenticated device and slot through all three save requests. Require fresh authentication after locking.
- Preserve supported KDBX 4.0 and 4.1 versions, verify encrypted candidates and detect external changes before atomic replacement.
- Add private encrypted backups with per-vault retention and explicit draft disposal consent for one edit or one unlocked tab.
- Document KeePassium Pro 2.6.177 interoperability with one key attached at a time and recovery precautions.

## 8

- Support for multiple vaultx
- Add archived list and shortcuts to toggle entries between the two lists

## 7

- Several adjustments for slim mode

## 6

- Change quit command from `^q` to `esc` on index and login screen
- Themes are now using the same names as `Coqui` and `Caiman` `catppucin-mocha` instead of `Catppuccin Mocha`
- Ability to work in small windows so you can have `Jaiba` like a floating window
- Dropping support for packages, now the official install is coming from cargo
- Trimming the readme file so it can actually be digested

## 5

- Add version and help flag
- Reusing themes from all the rama apps instead of creating new ones under `.config/jaiba/themes` now they belong to `.config/rama/themes`
- Removing extra space around the crab so resizing works better
- Migrating from command mode to using ctrl+key
- Using sample file instead of generating a new one on first run

## 4

- Moving to an individual organization
- Fix clipboard on wayland

## 3

- Fix first-run database creation showing a false "failed" error when a vault already exists but Jaiba lost track of it
- Prevent uppercase to break the commands flow. Now is case insensitive.
- Add optional KeePass keyfile support
- Fix esc doing nothing on the "save changes?" prompt when leaving the edit screen. Now esc cancels and returns you to editing (previously only Y/N worked)

## 2

- Fix enter into edit mode will always save changes