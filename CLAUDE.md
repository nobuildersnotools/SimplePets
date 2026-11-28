# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

SimplePets is a Spigot/Paper (and Folia-aware) Minecraft pets plugin. It supports multiple Minecraft versions from a single jar by shipping one NMS module per version and picking the right one at startup. Version is tracked in `gradle.properties` (`version=R5-B###`, `build=###`); README also carries the version.

## Build

Gradle (Kotlin DSL), wrapper included. Root project uses JDK 21 toolchain; `versions/*` modules use a Java 25 toolchain (compiling for MC 26.x) but emit Java 21 bytecode.

```
./gradlew build                   # builds everything and the merged jar (multiprojectJar)
./gradlew multiprojectJar         # merged SimplePets.jar only
./gradlew :main:compileJava       # compile one module
./gradlew :versions:v26_2:compileJava
./gradlew release                 # clean + build + publish :api (needs repo credentials)
```

There are no tests in the repo. Dependency versions live in `gradle/libs.versions.toml`; shared Java config is in `buildSrc` (`org.bsdevelopment.java-conventions`). Extra `gradle/*.gradle.kts` files are auto-applied by the root build.

## Module architecture

- `:api` (`plugin-modules/api`) — public API published to Maven (pets, entities, events, inventory, user wrappers). Keep it free of NMS.
- `:main` (`plugin-modules/main`) — the plugin itself (`simplepets.brainsynder.PetCore`): commands, listeners, managers, GUI/menu, config/message files, hooks (PlaceholderAPI, ProtocolLib), pet owner/user handling.
- `:versions` (`versions/src`) — **shared, version-agnostic NMS source** (`simplepets.brainsynder.nms.*`: `EntityPet`, `EntityBase`, pathfinders, `SpawnerUtil`, `CitizensFixer`, entity `list/` per mob type, etc.).
- `:versions:vX_Y` (e.g. `v26_2`, `v1_21_11`) — one module per supported Minecraft version. Each compiles against that version's NMS (via the `spigotweight` userdev plugin, `minecraftVersion` set in its build file), depends on `:versions`, and its shadowJar **relocates** `simplepets.brainsynder.nms` → `simplepets.brainsynder.versions.v<mc_version>`. Version-specific overrides (e.g. `EntityPetOverride`, `NMSVersionTranslator`) live in these modules.
- `versions/build.gradle.kts` is the project for the shared `:versions` source; its `latestMinecraft` is the version compiled against for that shared code.
- Root `multiprojectJar` merges all subproject jars (excluding per-module `plugin.yml`, which comes from `:main`'s processed resources).

### Runtime version selection

`PetCore.fetchSupportedVersions()` uses `HelperUtilities.resolveTargetVersion("SpawnerUtil")` to find the relocated `...versions.v<ver>.SpawnerUtil` class via reflection. For MC 26+, patch versions link to the newest same major/minor module not newer than the server; 1.21.x requires an exact match.

### Adding/removing a Minecraft version

Edit `settings.gradle.kts` (the `include(":versions:vX_Y")` list, delimited by `// AUTOMATION END`; removed versions are kept as comments with the build they were dropped in), add/remove the `versions/vX_Y` module (copy an existing `build.gradle.kts`, change `mcVersion`), and update the README requirements table. Bump `latestMinecraft` in `versions/build.gradle.kts` when targeting a newer shared baseline.

## Notes

- Folia compatibility matters: position pets before applying NBT/entity data so the correct region thread is resolved (see recent commit history).
- The branch `R5` is the main branch and tracks upstream `brainsynder-Dev/SimplePets`.
