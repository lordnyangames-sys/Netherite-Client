# ForgeAPI and ForgeServers — Architecture Specification

**Status:** Design specification. This document records the intended architecture; it does not claim that these systems are implemented or working yet.

## Product roles

- **Forge** — developer and platform identity.
- **Netherite Client** — the Minecraft client through which users access the Forge ecosystem.
- **ForgeEngine** — the underlying Netherite Client engine.
- **ForgeAPI** — a separately installable command and gameplay framework for compatible Minecraft servers.
- **ForgeServers** — the server ecosystem for servers created and hosted by Netherite Client users.

## ForgeAPI package model

ForgeAPI is intended to ship as an integrated Minecraft Bedrock add-on with two coordinated packs:

1. **ForgeAPI Behaviour Pack** — scripts, gameplay systems, command registration/execution, permissions, entity and world actions.
2. **ForgeAPI Resource Pack** — textures, models, UI assets, sounds, animations and other presentation resources used by ForgeAPI features.

The two packs should be versioned together and distributed as one importable `.mcaddon` where the Bedrock packaging format permits. The Behaviour Pack should declare the appropriate dependency on its matching Resource Pack. Pack manifests, UUIDs, minimum engine versions, script module versions and dependencies must be validated for each supported Bedrock release.

The desired Netherite experience is for both ForgeAPI packs to be part of the integrated world experience from the beginning. A normal third-party Bedrock add-on cannot, by itself, force itself into every arbitrary new world or prevent a user from removing it. Enforcing permanent inclusion requires a controlled client/world-template integration and must be implemented and tested in the relevant client environment.

## ForgeAPI command availability

**Core rule: ForgeAPI commands are available only when ForgeAPI is installed, loaded and enabled on the server.**

- ForgeServers should include ForgeAPI by default.
- An independently operated Java or Bedrock server may install ForgeAPI separately.
- An ordinary server without ForgeAPI must not expose or execute ForgeAPI commands.
- Netherite Client alone does not make a remote server support ForgeAPI commands.
- The server is authoritative: command registration, permission checks, argument validation and execution must happen server-side. A client may provide command suggestions and UI, but cannot grant itself authority.

Example command concept:

```mcfunction
/Mannequin Steve Playanimation Attack
```

This represents a ForgeAPI command that targets a mannequin named `Steve` and requests the `Attack` animation. The intended animation source is the relevant Minecraft edition's native animation definitions where the target runtime supports them. The command and animation behaviour still require implementation and edition-specific verification.

## ForgeServers integration

ForgeServers uses the ForgeAPI command framework rather than defining an unrelated command system.

- ForgeServers bundles and enables the compatible ForgeAPI runtime by default.
- ForgeServers server administration and gameplay features should register through ForgeAPI's command and permission interfaces.
- Compatible external servers can obtain the same ForgeAPI command functionality by installing the matching ForgeAPI server package.
- ForgeAPI commands should be rejected with a clear message when ForgeAPI is absent, disabled, incompatible or the sender lacks permission.

## Java and Bedrock server editions

ForgeServers is intended to offer edition-specific server distributions:

- **Bedrock distribution:** a Bedrock-compatible package, with `.mcpack`/add-on packaging for client-side or world pack components where appropriate.
- **Java distribution:** a Java-compatible server/mod package, potentially distributed as a `.jar` when the chosen loader architecture supports that packaging.

A Bedrock `.mcpack` and Java `.jar` are not interchangeable. A ForgeServers deployment that offers both editions must maintain edition-specific adapters and packaging while keeping the public ForgeAPI command semantics as consistent as each edition permits.

The long-term compatibility goal is broad Minecraft-version and mod-loader coverage. This is a target, not a guarantee that every mod, plugin, loader, or historical game version can run unchanged. Compatibility must be declared and tested per edition, game version, loader and ForgeAPI build. Java loader integrations (for example, Fabric, Forge, NeoForge and Quilt where technically supported) require separate adapters. Bedrock integrations require their own supported scripting/runtime adapters.

## Command framework requirements

The ForgeAPI command framework should provide:

- Command registration, aliases and namespacing.
- Typed arguments and validation.
- Permission nodes and operator/server-owner controls.
- Suggestions and tab completion where the host interface supports them.
- Structured success/error feedback.
- Server-side execution and auditing for privileged operations.
- Edition-specific adapters behind a consistent API surface.
- Explicit API and game-version compatibility metadata.

## Security and compatibility requirements

- Treat the server as the authority for all world-changing commands.
- Never trust client-provided permission claims.
- Validate targets, arguments and resource identifiers before execution.
- Apply rate limits and permission checks to commands that affect entities, players or the world.
- Fail closed when a required ForgeAPI module or edition adapter is unavailable.
- Do not claim universal mod-loader or version compatibility until the relevant combinations have automated tests and published compatibility results.

## Implementation status

This repository currently contains Netherite Client/Cinnabar-derived client and protocol code. The presence of Java/Bedrock networking or resource-pack handling does not itself mean ForgeAPI or ForgeServers is implemented.

Implementation work should be tracked separately for:
1. ForgeAPI Bedrock Behaviour Pack.
2. ForgeAPI Bedrock Resource Pack and combined `.mcaddon` packaging.
3. ForgeAPI Java server adapter/package.
4. Shared command schema, permission model and compatibility metadata.
5. ForgeServers provisioning, hosting, discovery and management.
6. Netherite Client UI integration for ForgeServers and ForgeAPI-aware server status.

Each feature should be marked implemented only after code exists and the applicable edition/version tests pass.
