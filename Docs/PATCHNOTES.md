# 2.0.16 - Store Packaging & Dependency Alignment
* **Dual-Flavor Store Build Pipeline**:
  * Updated internalized dependency `Vapok.Valheim.Common` to `3.1032.2`.
  * Added MSBuild `StoreTarget=Hexium` configuration so Thunderstore `Release` builds link the clean public NuGet package while Hexium, Nexus Mods, and GitHub Releases link the guarded `Hexium` build.

# 2.0.15 - Valheim 1.0.32 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1032.1.
  * Updated `JotunnLib` to 2.30.3 and aligned game assembly references to Valheim 1.0.32.

# 2.0.14 - Valheim 1.0.30 Update & Dependency Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1030.1.
  * Aligned game assembly references to Valheim 1.0.30.

# 2.0.13 - Valheim 1.0.21 Update & Config Save Fix
* **Configuration Save Batching (`DOOROPENERBRUH-6`)**:
  * Updated internalized `Vapok.Valheim.Common` to 3.1021.2 to batch initial `ConfigSyncBase` bindings into a single guarded `Save()` call.
* **Dependency & Engine Alignment**:
  * Inherited `VapokModBase` to declare `[BepInIncompatibility("IAmOnTheInternetAndItIsScary.NoPopUpsInMyValheim")]`.
  * Aligned game assembly references to Valheim 1.0.21 and BepInEx 5.4.2360.

# 2.0.12 - Dependency Updates & Valheim 1.0.20 Alignment
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1020.1.
  * Aligned game assembly references to Valheim 1.0.20.

# 2.0.11 - Dependency Updates & Stability
* **Dependency & Engine Alignment**:
  * Updated internalized dependency `Vapok.Valheim.Common` to 3.1017.1.
  * Aligned game assembly references to Valheim 1.0.17.

# 2.0.10 - Compatibility Stability
* **Compatibility Stability**: Updated dependencies for third party mod compatibilities.

# 2.0.9 - Dedicated Server & Door Detection Hardening
* **DoorStatus Headless Destruction & Null Checks (`DoorStatus.cs`)**:
  * In `DoorStatus.Awake`, added `if (GUIManager.IsHeadless()) { Destroy(this); return; }` to ensure client tracking components do not run on headless dedicated servers.
  * In `DoorStatus.IsDoorClosed`, added explicit null verification for `_trackedDoor` and `_trackedDoor.GetZDO()` before querying state properties, eliminating unhandled `NullReferenceException` on destroyed or invalid door instances (resolves Sentry issue [DOOROPENERBRUH-4](https://vapok-gaming.sentry.io/issues/DOOROPENERBRUH-4)).

# 2.0.8 - Expanded Door Support, Dedicated Server Support & Stability
* **Expanded Door Piece Classes**:
  * Added dedicated classes and configuration sections for buildable pieces using the vanilla `Door` component: `WindowShutter.cs` (`Buildable: Wood Shutter`), `WoodFenceGate.cs` (`Buildable: Wood Fence Gate`), and `StaveGate.cs` (`Buildable: Stave Gate`).
* **Dedicated Server Support & Safeguards**:
  * In `DoorOpenerBruh.cs` `Awake()`, added immediate headless initialization (`InitializeModule`) when `GUIManager.IsHeadless()`, ensuring `DoorFactory` registers all synchronized door configurations and ServerSync serves them on dedicated servers.
  * Implemented fail-before-patching via `[HarmonyPrepare]` returning `!GUIManager.IsHeadless()` across all client-only patch classes (`DoorPatches`, `ZNetScenePatches`, `PlayerPatches`, `FejdStartupPatches`), ensuring Harmony never touches or hooks game methods on dedicated servers.
  * In `DoorStatus.cs`, added `GUIManager.IsHeadless()` bypass in `Start()` to prevent active polling on headless servers.
  * Wrapped `_trackedDoor.Interact` in defensive try/catch blocks with guarded logging, preventing third-party ward crashes (e.g. `LegacyWard` / `WackyWard`), resolving [DOOROPENERBRUH-2](https://vapok-gaming.sentry.io/issues/DOOROPENERBRUH-2).
  * Upstream SafePatch hardening and headless bypass in `Vapok.Valheim.Common` resolves [DOOROPENERBRUH-3](https://vapok-gaming.sentry.io/issues/DOOROPENERBRUH-3).
  * Enforced explicit typing across `DoorStatus.cs`, `DoorOpener.cs`, `AssetItem.cs`, and all door piece classes, eliminating lazy `var` declarations.
* **Library Updates**:
  * Synchronized `Vapok.Valheim.Common` to `3.21.1015`.
  * Synchronized `JotunnLib` to `2.30.2`.

# 2.0.7 - Valheim 1.0.15 Alignment & Internalized Dependency Updates
* **Valheim 1.0.15 Alignment**:
  * Aligned publicized game assembly and UnityEngine references to Valheim 1.0.15.
  * Updated internalized `Vapok.Valheim.Common` dependency to 3.13.1015.
* **Stability & Localization**:
  * Synchronized all 35 game localizations for splash screen and configuration registry.
  * Audited door collider proximity triggers and network RPC interactions against game version 1.0.15.

# 2.0.6 - Splash Window Updates & Valheim 1.0.14 Alignment
* **Splash Window Updates**:
  * Updated telemetry default to unchecked on first launch (Opt-In).
  * Added Send Error Logs toggle (Opt-Out) to capture anonymous crash diagnostics and error reports.
  * Added in-game scrollable Privacy Policy overlay with responsive mouse wheel support.
  * Added interactive tooltip data disclaimers on checkbox hover.
* **Valheim 1.0.14 Alignment**:
  * Aligned publicized game assembly and UnityEngine references to Valheim 1.0.14.
  * Updated internalized  dependency to 3.12.1014.

# 2.0.5 - Jewelcrafting Font Compatibility
* **Compatibility Fix**: Fixed issue where Jewelcrafting packages its own font which was overriding part of a vanilla font, causing the Splash screen to appear blank.
* **Vapok.Common Dependency Bump**: Updated internalized dependency to `Vapok.Valheim.Common` 3.11.1012.

# 2.0.4 - Updated README with Telemetry Information
* **Documentation Update**: Updated the README.md with Anonymous Telemetry and Privacy section per request of mod stores.
* **Vapok.Common Dependency Bump**: Updated internalized dependency to `Vapok.Valheim.Common` 3.9.1012.

# 2.0.3 - Unified Splash Screen & Telemetry Controls
* **Unified Startup Splash Screen & Telemetry**:
  * Updated `Vapok.Valheim.Common` dependency reference to `v3.5.1012`.
  * Registered mod metadata with centralized `ModSplashManager`.
  * Added `ShowSplashOnStartup` and `Enable Anonymous Telemetry` configuration bindings to `ConfigRegistry`.

# 2.0.1 - Dependency & Compatibility Maintenance
* **Runtime & Dependency Updates**:
  * Synchronized package manifest and project references with Jotunn `2.30.0` and BepInEx `5.4.2350`.
  * Verified build pipeline and ILRepack bundling with `Vapok.Valheim.Common` `3.2.1012`.
* **Compatibility & Documentation**:
  * Validated door collider detection and player proximity trigger hooks against current Valheim 1.0 builds.
  * Standardized mod documentation, changelog tiers, and release staging.

# 2.0.0 - Valheim 1.0, Ashlands Doors and Deep North Drawbridges
* **Valheim 1.0 Compatibility & Core Updates**:
  * Updated references and dependencies for Valheim 1.0 (`1.0.12`), BepInEx 5.4.2350, and Jotunn 2.30.0.
  * Rebuilt on .NET Framework 4.8.
  * Bundled `Vapok.Valheim.Common` 3.2.1012 via ILRepack.
* **Networking & Multiplayer RPC Synchronization**:
  * Resolved critical networking and RPC synchronization issues for remote multiplayer clients when doors auto-close.
  * Fixed live ZDO state inspection on door entities and resolved local player reference caching issues across character respawn and world reconnect events.
* **New Biome Doors & Drawbridge Support**:
  * Added prefab detection and dedicated configuration settings for Timberwood Drawbridge (`piece_drawbridge`) and Rustic Drawbridge (`piece_drawbridge_log`).
  * Added support for Ashwood Door (`ashwood_door`), Flametal Gate (`flametal_gate`), Grausten Door (`piece_grausten_door`), and Grausten Gate (`piece_grausten_gate`).
* **Collider-Aware Bounds Detection & Distance Config**:
  * Implemented structure bounds proximity checking across large entities (such as drawbridges) to prevent structures from auto-closing while players are actively traversing them.
  * Added per-door configurable `Open Distance` and `Close Distance` settings with hysteresis thresholds to eliminate edge jitter.
  * Eliminated stale state polling intervals in favor of direct proximity triggers for instantaneous approach/departure response.

# 1.2.4 - PieceManager and Buildable Nature Compatibility
* Added initialization ordering guardrails to ensure `DoorStatus` components are not attached before `DoorOpener` is fully initialized.
* Updated Jotunn to 2.29.0.

# 1.2.3 - Local Configuration Change & Dependency Maintenance
* Shifted to client-side local configuration architecture, allowing individual client customization without forcing server-wide door rules.
* Updated to Valheim 0.221.12 references and `Vapok.Valheim.Common` 2.11.22112.
* Updated Jotunn to 2.27.1.

# 1.2.2 - Default Setting Updates
* Enabled automatic door opening by default on initial installation.
* Updated dependencies.

# 1.2.1 - Dedicated Server Config Syncing Fix
* Resolved regression preventing server configuration synchronization from enforcing client settings on dedicated servers.
* Added `BepInDependency` flags for graceful handling when dependencies are missing.

# 1.2.0 - Jotunn Migration & ServerSync Transition
* Migrated configuration sync from standalone ServerSync to Jotunn JVL framework.
* Updated for Valheim 0.221.4.

# 1.1.4 - Valheim 0.217.28 Maintenance
* Updated for Valheim 0.217.28.
* Fixed issue where doors failed to open following player death and respawn.

# 1.1.3 - Valheim 0.217.24 Maintenance
* Updated for Valheim 0.217.24.

# 1.1.2 - Spawn & Death Error Handling
* Fixed error logs generated during player death and respawn events.

# 1.1.1 - Per-Door Configuration & Ward Respect
* Introduced per-door configuration settings for all door prefabs in the game.
* Implemented ward check validation and private area permission verification before triggering door open actions.
* Added key check validation allowing doors to open automatically if the player carries the required crypt/dungeon key.

# 1.0.0 - Initial Release of DoorOpenerBruh
* Initial release of automatic door opening and closing mechanics for Valheim.
