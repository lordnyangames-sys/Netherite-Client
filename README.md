# Netherite Client

**Netherite Client** is a custom Minecraft Bedrock client project developed under the **Forge** identity and powered by **ForgeEngine**.

> **Forge** — Developer / platform identity  
> **Netherite Client** — The Minecraft Bedrock client  
> **ForgeEngine** — The underlying client engine

## Project vision

The goal is to develop Netherite Client as a cross-platform Minecraft Bedrock client, starting with Android and expanding to desktop platforms as the project and its dependencies allow.

The project is being developed from the Cinnabar codebase. Cinnabar is an independent, non-vanilla Minecraft Bedrock client built with a Rust client, Bevy/wgpu, and a Go-based core for services such as Xbox sign-in, encryption, and network transports.

Netherite Client is an independent project. It is not an official Mojang or Microsoft product, and it is not endorsed by either company.

## Platform roadmap

Development is planned in stages:

1. **Android first** — Build and test an ARM64 Android APK.
2. **Windows** — Investigate and implement a Windows desktop build.
3. **Linux** — Investigate and implement supported Linux desktop builds.
4. **Additional platforms** — Consider macOS and other platforms where the engine and dependencies support them.

These are development goals, not claims that every platform is currently supported.

## Architecture direction

The intended approach is to maintain one shared client and engine wherever practical, with platform-specific build and packaging configurations. This avoids maintaining separate gameplay implementations for each platform unless a technical requirement makes that necessary.

## Current development status

The immediate development target is Android. The existing Cinnabar build system and dependencies will be inspected and adapted before changes are made to the client itself.

Minecraft version compatibility follows the version pinned by the codebase until the project explicitly updates and tests that target.

## Important notes

- This is an independent, non-vanilla client project. Behaviour may differ from the official Minecraft Bedrock client.
- Compatibility with individual servers, server rules, and anti-cheat systems is not guaranteed. Servers may restrict or ban the use of third-party clients.
- Users must own Minecraft and comply with the applicable Minecraft terms and EULA when using game resources.
- Do not describe or distribute this project as an official Minecraft, Mojang, or Microsoft product.

## License

This repository includes code from the Cinnabar project, which is licensed under the **PolyForm Noncommercial License 1.0.0**. The applicable license and notices must be retained and followed.

The upstream project states that commercial use requires separate permission or a commercial license from its maintainers. Renaming or modifying the project does not remove the original license obligations. Review the [LICENSE](LICENSE) file before using, modifying, or distributing this repository.

Upstream project: [cinnabar-mc/cinnabar](https://github.com/cinnabar-mc/cinnabar)

---

**Forge · Netherite Client · Powered by ForgeEngine**
