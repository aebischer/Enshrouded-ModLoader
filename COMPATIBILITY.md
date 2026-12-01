# Compatibility — 1 December 2026

| Component | Version |
| --- | --- |
| Enshrouded Windows x64 client | Steam build **27054636** |
| Enshrouded ModLoader | **0.6.16** |
| CarryOn | **0.1.57-dev** |
| Belt Lantern | **0.1.33-dev** |

Supported `enshrouded.exe` SHA-256:
`9DC2F50DBC4E1734E75BDFC1F76CBA141E5013529FA2B6B3F1AF04398470253C`.
The build number and executable hash identify the supported game precisely;
other builds are not certified by this release.

## Startup and installation

This combination was tested **standalone, without Kiln**, in a local solo world.
Install the loader first using its `Install.cmd`, then merge each mod ZIP's
`Mods` folder into the game directory. Keep each `.dll.mod` beside its DLL.
Existing profiles remain in `Mods/EnshroudedModLoader/worlds`; do not delete them.

The loader retains automatic standalone/Kiln detection and its single-DLL design.
This release does **not** certify Kiln on game build 27054636. The previously
checked Kiln 0.2.0-dev.32.3 did not verify this executable. Earlier successful
Kiln tests described elsewhere used the previous game build. Use standalone
mode for this tested combination. Do not overwrite Kiln's proxy manually.

## Validation and fixes

- ModLoader: updated native menu/settings bindings and executable checks;
  installer, profile preservation and dual-startup regression checks.
- CarryOn: updated native bindings, resource layouts and object families;
  corrected CurrentTransform and UsedItem type identities, which prevented
  grabbing objects after the game update. The user confirmed operation after
  this correction. Offline tests cover placement, interruptions and saved-state
  preservation; this is not a new exhaustive in-game certification of every object.
- Lantern: updated equipment/resource bindings and native VFX pointer path;
  fixed the crash when equipping the golden lantern. The user confirmed both
  lamps work. Offline tests include both variants and 400 save/load cycles.

Dedicated servers, multiplayer and interoperability with unrelated frameworks
are not certified. These ZIPs contain compiled DLLs and installation instructions;
no compiler is required. They contain no personal saves, profiles or logs.
