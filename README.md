# Template Mod
A multiloader mod template for everyone

Since this repository is a template, you will need to customize some things.
Here is some help for you:
This is here to help you:

## Gradle Properties
They are located in the file `gradle.properties`.

- `name` stands for the name of your project

- `version` is the version of your project. I recommend using https://semver.org/

- `description` is a short description of what your project does

- `minecraft_version` is the Minecraft version target of your mod. It define what version of Minecraft is used to compile.
- `minecraft_version` is the targeted Minecraft version of your mod. It defines what version of Minecraft is used to compile the jar.

- `java_target` is the Java target of your mod. You usually want to have this as the same value as the minimal Java version of the associated Minecraft version. With higher values you can use newer Java features but force the user to use the Java version or newer.
- `java_target` is the target Java version of your mod. You want to have this as the same value as the minimal Java version of the associated Minecraft version. With higher values you can use newer Java features but force the user to use the target Java version or newer.

- `loader_version` Is the Fabric Loader version you're compiling with. I recommend using the latest version.

- `loom_version` Is the Fabric Loom version you're using to compile. There is no reason to use anything else than the latest version.

- `constraint_fabric_loader` sets the minimum Fabric Loader version

- `constraint_minecraft` sets the supported Minecraft version range

- `maven_minecraft` defines the supported Minecraft range, but using the Maven version range convention.
    
The rest is self-explanatory or explained in other sections of this README.

## Mod ID
Your Mod ID is a unique identifier for your project, matching the ^[a-z][a-z0-9_]{1,63}$ regular expression. Best practice is that mod ID's are in snake_case. (Forge and NeoForge don't accept dashes `-`).
Your Mod ID is a unique identifier for your project, matching the ^[a-z][a-z0-9_]{1,63}$ regular expression. Best practice is that mod ID's are in snake_case. (Forge and NeoForge doesn't accept dashes `-`).

Once your picked a mod id, don't forget to update:
- Your main class name
- The `MOD_ID` variable in your main class
- The `@Mod("template")` in your main class
- The subfolder of `src/resourcess/assets/`
- The accessWidener file name in `src/resources/`
- The mixin file name in `src/resources/`
- The Gradle property `id`

## Maven Group
The package name should be unique to you. If you are unsure about this use `domain.username.modid` (e.g. `io.solmey.uncapfov`).
Update the `group` Gradle property according to your choice. It is used to automatically change metadata.

Also don't forget to update your source folders according to your new package name.

## Update checker
By default, this mod is configured to use Modrinth API to know whether or not there is an update with NeoForge and Forge.
That's why you should update your Gradle property `modrinth_id`, that is used to complete the URL or the update checker.
By default, this mod is configured to use Modrinth API to know whether or not there is an update with NeoForge or Forge.
That's why you should update your Gradle property `modrinth_id`, that's used to complete the URL or the update checker.
If you don't have your project on Modrinth, and don't want to use another link, comment the `updateJSONURL` property in `mods.toml` and `neoforge.mods.toml`.

## License
The license file is named `LICENSE`, at the root of the repository.
You can create your own license or pick one already made.
Here is the full list of licenses with their SPDX identifier: https://spdx.org/licenses/

Don't forget to update your Gradle Property `license` to the SPDX equivalent

Also check out
- https://choosealicense.com/
- https://modrinth.com/news/article/licensing-guide/

## Icon
The icon is in `src/main/resources/assets/modid/icon.png`

I strongly recommand using square PNG files (64x64, 256x256, 512x512...)

## Backporting
If you want to backport your mod to Minecraft 1.21.11 or older, follow the following steps:

- Check the minimal Java version of the Minecraft target (you can check on the Wiki) and change the `java_target` Gradle property to it.
- Then, in build.gradle, rename the `net.fabricmc.fabric-loom` to `net.fabricmc.fabric-loom-remap`, rename every `implementation` to `modImplementation` and add in the `dependency` section `mappings loom.officialMojangMappings()`.
- Check the minimal Java version of the Minecraft target (you can check on the Wiki) and change the `java_target` Gradle property to the target version.
- Then, in build.gradle, rename the `net.fabricmc.fabric-loom` to `net.fabricmc.fabric-loom-remap`, rename every `implementation` to `modImplementation` and add in the `dependency` section of `mappings loom.officialMojangMappings()`.
- Replace `accessWidener v2 official` per `classTweaker v1 named` in your accessWidener.
- Add the following block at the end of your `build.gradle`
```
remapJar {
    archiveFileName = "${id}-${version}+${minecraft_version}.jar"
}
```

Everything above is already made for you on the `1.21.11` branch.

### Porting
Update the `minecraft_version` to your target version, same for `constraint_minecraft` and 

### Maintenance
Try to keep updated your dependencies as much as possible, as they generally embed bug fixes, new functionnalities or security fixes.
Try to keep your dependencies updated as much as possible, as they generally embed bug fixes, new functionalities or security fixes.

## APIs
This repository is here to help you create a multiloaded mod.
If you use an api specific to a loader, e.g. Fabric API, it'll only work for the loader in question.

## Environments & entrypoints
The mod starts any physical environment by default. You can change this behavior modifying the mod metadata yourself, but I would recommand using `mixins`, `client` and `server` options in the mixin config file (`template.mixins.json` by default), for a reason that'll explain below.
The mod starts any physical environment by default. You can change this behavior modifying the mod metadata yourself, but I would recommend using `mixins`, `client` and `server` options in the mixin config file (`template.mixins.json` by default), for a reason that'll explain below.
`mixins` loads both on the physical client and physical server
`client` loads only on the physical client
`server` loads only on the physical server

> The physical sides or the environment refer to the two distributions (jars) of Minecraft, the client (what the vanilla launcher launches), and the server (download available on https://minecraft.net for free). A physical side refers to which code is available in the current environment.
> The physical sides or the environment refer to the two distributions (jars) of Minecraft, the client (what the vanilla launcher launches), and the server (download available on https://minecraft.net for free). A physical side refers to the code that is available in the current environment.

Note that a physical client both have the client logic code and the server logic code. Be careful when modding, because your code may also be running on the logical server of your client. And easy way to prevent this is to cancel a mixin with `if (!world.isClient()) return;` if applicable.
Note that a physical client has both the client logic code and the server logic code. Be careful when modding, because your code may also be running on the logical server of your client. And easy way to prevent this is to cancel a mixin with `if (!world.isClient()) return;` if applicable.

> The logical sides are responsible for the actual game logic. The logical client does rendering, sends player inputs to the server, handles resource packs, and partially simulates the game world. The server handles the core game logic, data packs, and maintains the true state of the game world.

That's why metadata environment's options is misleading.

Since each loader use a different way to handle entrypoints, I used mixins instead, `MinecraftMixin` for the physical client loading and `MinecraftServerMixin` for the physical server loading, like an regular mod entrypoint.

NeoForge and Forge both natively loads data and resource packs, but Fabric and Quilt need fabric-resource-loader (included in Fabric API).
You might want to remove the dependency in fabric.mod.json and quilt.mod.json

## Resources
- https://docs.fabricmc.net/develop/loader/fabric-mod-json
- https://github.com/QuiltMC/quilt-mod-spec/blob/main/src/main/resources/quilt_mod_spec/quilt.mod.json.v1.md
- https://docs.neoforged.net/docs/gettingstarted/modfiles/
- https://docs.minecraftforge.net/en/latest/gettingstarted/modfiles/
- https://docs.fabricmc.net/develop/loader/fabric-mod-json#license
- https://spdx.org/licenses/
- https://choosealicense.com/
- https://modrinth.com/news/article/licensing-guide/
- https://wiki.fabricmc.net/tutorial:side
