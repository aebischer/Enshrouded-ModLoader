# Compatibility — 4 December 2026

| Component | Version |
| --- | --- |
| Enshrouded Windows x64 client | Steam build **27093864** |
| Enshrouded ModLoader | **0.6.18** |
| CarryOn | **0.1.60-dev** |
| Belt Lantern | **0.1.35-dev** |

Supported `enshrouded.exe` SHA-256:
`12360F808CD3116E4169269E7F8FFD012CDB37ED38956C8DBFEBF3BC0BB4BC33`.
Every runtime adapter rejects other executables before installing native hooks.

## Installation

Use standalone ModLoader for this build. Close the game, run the loader's
`Install.cmd`, then merge each mod's compiled `Mods` directory into the game
directory. Keep `.dll.mod` files beside their DLLs. Preserve
`Mods/EnshroudedModLoader/worlds` and Lantern's existing character settings.
No inventory, character save or world-profile migration is introduced.

The same loader DLL retains automatic Kiln/standalone startup and installer
detection. This update does not certify Kiln on build 27093864; previous Kiln
gameplay results apply to earlier builds. Do not overwrite Kiln's proxy manually.

## Native compatibility review

- Compared the executable against build 27063612, including complete functions,
  caller relationships, internal return sites and the global UI context.
- All 11,263 reflected layouts are unchanged. Field offsets used by equipment,
  transport and light remain intact. All 100 resource fixtures are unchanged.
- Reviewed relocated switch tables and native UI-state identifiers separately
  from field displacements; no speculative offset adjustments.
- Re-extracted 100 resource fixtures and 5,935 decor fixtures from the new build.
- Preserved native resource batching, transport type hashes, renderer VFX holder
  at offset 0xa0, and existing inventory/equipment persistence logic.

## Validation boundary

Completed before local installation:

- Compiled all three DLLs; CarryOn/Lantern warning-as-error builds passed.
- CarryOn full offline suite: content, native adapters, placement, interruptions,
  memory regressions, eleven chest variants and the current decor corpus.
- Lantern: both content variants, native equipment transfers, full-bag cases,
  400 save/load cycles, localization and independent model decoding.
- Loader: catalogue, hardening, 15-language messages, profiles/settings,
  new worlds and simulated standalone/Kiln startup.
- Installer: install/update/uninstall, conflict refusal, rollback, package/profile
  migration, interrupted recovery and profile export/import.
- All 63 unique hook sites: create/enable/disable/remove on a private copy of
  this executable, with original bytes restored. No game function was executed.
- Installed-file hashes match compiled outputs; existing package data/settings
  were checked byte-for-byte and left unchanged. Previous DLLs were backed up.

Gameplay validation on build 27093864 is pending. The tester previously
confirmed the mods and corrected transport commands on build 27063612.
Offline tests do not certify every in-game object or interruption scenario.
Dedicated servers, multiplayer and unrelated frameworks are not certified.

## Transport HUD correction — 0.1.59-dev

The native footer hierarchy now owns anchoring, visibility and its size result;
only command content is replaced. Placement item substitution is scoped by
renderer and pincer identity, so Lantern's intervening lookup hook cannot hide
the panel. Added regressions cover the second-mod wrapper, native footer
visibility/result preservation and scope restoration. Full offline validation
passed; the tester subsequently confirmed that the HUD correction works in game.
