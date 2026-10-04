# Credits and License

> Applies to every version of Mystical Realms Modpack Fixes.

## License

Mystical Realms Modpack Fixes is released under the **MIT License**, copyright (c) 2026 Stalking Dragons.

The full text is in the `LICENSE` file of the [source repository](https://github.com/codex-skd/mystical-realms-modpack-fixes).

## Credits

- **Stalking Dragons** — Mystical Realms Modpack Fixes is original work.

## Attribution

The mod patches the following projects, and **never modifies any of their JARs**. Every patch lives entirely in this mod's own mixins and class-loading. Each retains its own authorship and licence:

| Project | What this mod does for it |
| --- | --- |
| **Iris** and **Sodium** | Supplies a stub class so Iris's compatibility mixin can be loaded against Sodium builds that renamed an internal class |
| **Better Party** | Prevents a server crash when a player's health attribute is corrupted |
| **Better Villager Animations** | Overlays its villager dialogue with Spanish, when a resource pack supplies the translations |
| **Dangerous NeoForge** | Keeps its boss health scaling linear for Apotheosis-affixed mobs |
| **Apotheosis** and **Apothic Attributes** | Named as the root cause of two problems this mod guards against; neither is patched nor required |

Mystical Realms Modpack Fixes is not affiliated with, nor endorsed by, the authors of any of these mods.

## Provenance of the patches

Two of the fixes were originally written for another mod in the same family and ported here: the Nether return-portal fix, which was ported verbatim in behaviour from a 26.2 build of `utility_core_fixes`.

## Renamed from Utility Nexus Fixes

Up to and including version 1.4.0 this mod was called **Utility Nexus Fixes**, with the mod id `utility_nexus_fixes` and the config at `config/utility_nexus/fixes/config.toml`. It was renamed to Mystical Realms Modpack Fixes in 2.0.0 so it could stand on its own as part of a modpack rather than as part of a library family. Behaviour is unchanged.

The separate `utility_nexus_admin`, `utility_nexus_qol` and `utility_core` mods are unrelated and keep their names.