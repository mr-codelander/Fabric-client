# MW Fabric Client 1.17.1

A Fabric Loader 1.17.1 profile that keeps the normal Minecraft game directory while using a profile-specific mods folder.

## Folder behavior

- **Game Directory:** your usual `.minecraft` folder.
- **Dedicated mods folder:** `.minecraft/versions/<profile-id>/mods`.
- **Shared game data:** saves, resourcepacks, shaderpacks, config, screenshots, options and other normal game data stay in `.minecraft`.
- **Shared mods folder:** this profile is configured to use its dedicated mods folder instead of `.minecraft/mods`.

The generated profile adds the JVM property `-Dfabric.modsFolder=${game_directory}/versions/<profile-id>/mods`. The build checks that the selected Fabric Loader JAR contains support for this property before packaging.

## Build

1. Open the **Actions** tab.
2. Select **Build MW Fabric Client 1.17.1**.
3. Press **Run workflow**.
4. When the run finishes, download the `MW-Fabric-Client-1.17.1` artifact.

## Install

1. Close TLauncher.
2. Extract the ZIP.
3. Merge the included `.minecraft` folder into your existing `.minecraft` folder. Do not delete existing files.
4. Select the generated Fabric 1.17.1 profile in TLauncher.
5. Keep Game Directory set to your normal `.minecraft` folder.
6. Put this profile's mods in `.minecraft/versions/<profile-id>/mods`, not in `.minecraft/mods`.

**TLauncher note:** substitution of `${game_directory}` in JVM arguments can vary by launcher version. If the dedicated folder is not used, inspect the actual launched JVM command line before adding mods.
