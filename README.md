# CalSuite

CalSuite is a lightweight Calcite plugin for Minecraft servers that adds player utility commands for homes, teleport requests, home sharing, and request permissions.

> [!IMPORTANT]
> CalSuite targets the Calcite plugin API and tracks the latest available nightly Calcite builds whenever possible. To ensure full compatibility, keep your Calcite server build as up to date as you can.

## Features

- **Homes**: set, teleport, rename, delete, list, and inspect homes.
- **Home sharing**: share homes permanently (with recipient acceptance), send one-time home invites, and manage/cancel sharing relationships.
- **Teleport requests**: send `/tpu` or `/tph` requests with accept/deny/cancel/list flows and timeout handling.
- **Request controls**: per-player block rules, whitelist/blacklist request modes, and per-player allow/deny lists.
- **Cross-dimension teleports**: cross-dimension home/TP teleports are supported with XP-cost confirmation (`/tpconfirm` / `/tpdecline`).
- **Safety checks**: destination safety checks, combat/death cooldown restrictions, and 5-second teleport countdowns.
- **Teleport cancellation:** pending teleports are cancelled on container open or combat-related events (with appropriate notifications).

## Commands

| Command | Alias | Description | Arguments |
| --- | --- | --- | --- |
| `/sethome` | `/sh` | Save your current location as a named home (max 5 homes per player). Existing homes must be replaced with `override` (or deleted first). | `name` *(optional, default: `home`)*, `override` *(optional)* |
| `/home` | `/h` | Teleport to one of your homes or a shared home (`owner:home`). | `name` *(optional, default: `home`)* |
| `/deletehome` | `/delhome` | Delete a saved home. | `name` *(required)* |
| `/listhomes` | `/homes` | List your homes and homes shared with you. | *(none)* |
| `/homeinfo` | `/hinfo` | Show a home's dimension and coordinates. | `name` *(optional, default: `home`)* |
| `/renamehome` | `/renhome` | Rename an existing home. | `home` *(required)*, `new_name` *(required)* |
| `/sharehome` | `/hshare` | Request to share a home with another player. | `home` *(required)*, `user` *(required)*, `override` *(optional)* |
| `/unsharehome` | `/hunshare` | Remove an existing share or cancel a pending home share/invite request. | `home` *(required)*, `user` *(required)* |
| `/invitehome` | `/hinvite` | Send a one-time home teleport invite (no permanent share). | `home` *(required)*, `user` *(required)*, `override` *(optional)* |
| `/homeyes` | `/hyes` | Accept a pending home share/invite request. | `requester` *(required)* |
| `/homeno` | `/hno` | Deny a pending home share/invite request. | `requester` *(required)* |
| `/listhomeshare` | `/lhshare` | Show shared homes, homes shared with you, and pending home requests. | *(none)* |
| `/tpuser` | `/tpu` | Request to teleport to another player. | `target` *(required)*, `override` *(optional)* |
| `/tphere` | `/tph` | Request another player to teleport to you. | `target` *(required)*, `override` *(optional)* |
| `/tpaccept` | `/tpyes` | Accept a pending teleport request. | `requester` *(required)* |
| `/tpdeny` | `/tpno` | Deny a pending teleport request. | `requester` *(required)* |
| `/tpcancel` | `/tpcan` | Cancel your outgoing teleport request. | *(none)* |
| `/tplist` | `/tpl` | List pending teleport requests. | `filter` *(optional: `in` \| `out` \| `all`, default: `all`)* |
| `/tpconfirm` | *(none)* | Confirm a pending cross-dimension teleport cost prompt and start the teleport countdown. | *(none)* |
| `/tpdecline` | *(none)* | Decline/cancel a pending cross-dimension teleport cost prompt. | *(none)* |
| `/block` | *(none)* | Add/remove/list block restrictions for a player (mutual). | `user` *(required)*, `action` *(required: `teleportRequests` \| `shareRequests` \| `all` \| `list`)*, `state` *(optional: `on` \| `off`, default: `on`)* |
| `/unblock` | *(none)* | Remove block restrictions for a player. | `user` *(required)*, `action` *(required: `teleportRequests` \| `shareRequests` \| `all` \| `list`)* |
| `/allow` | *(none)* | Approve a player for whitelist-mode incoming requests (one-way). | `user` *(required)*, `action` *(required: `teleportRequests` \| `shareRequests` \| `all`)* |
| `/deny` | *(none)* | Remove whitelist approval for a player (one-way). | `user` *(required)*, `action` *(required: `teleportRequests` \| `shareRequests` \| `all`)* |
| `/settings` | *(none)* | Configure personal settings and request modes. | See below |

### `/settings` options

- `/settings allowOfflineShareTeleports <true|false>`  
  Allows teleporting to shared homes when the owner is offline (uses the saved share snapshot).
- `/settings blacklist <teleportRequests|shareRequests>`  
  Blacklist mode (default): requests are allowed unless blocked by explicit block rules.
- `/settings whitelist <teleportRequests|shareRequests>`  
  Whitelist mode: only explicitly approved players can send that request type to you.

## Behavior notes

- **Home limit:** players can store up to 5 homes.
- **Teleport countdown:** home teleports and accepted teleport requests use a 5-second countdown.
- **Cooldowns:** normal teleport/home command cooldowns apply (60s). Death applies a 6-minute restriction. Combat applies a 30-second cooldown (refreshed on qualifying combat actions).
- **Cross-dimension teleports:** supported for homes and teleport requests. If the destination is in another dimension, the player being teleported must have visited that dimension (Nether: `minecraft:story/enter_the_nether`, End: `minecraft:story/enter_the_end`; Overworld is always allowed) and have enough XP points (Overworld: 100, Nether: 250, End: 500). The player is prompted to confirm with `/tpconfirm` or decline with `/tpdecline`; XP is deducted only after a successful teleport.
- **Teleport cancellation:** pending teleports are cancelled if the moving/destination participant opens a container or is involved in combat-related damage/attack events. The triggering player gets a specific reason; the other participant gets a generic message. Teleport cooldown is not applied when a teleport is cancelled this way.
- **Request expiry:** pending teleport and home share/invite requests expire after 60 seconds.
- **Blocks:** block restrictions are mutual and apply to both sending and accepting requests.
- **Whitelist/blacklist:** request mode is evaluated per category (`teleportRequests`, `shareRequests`). In whitelist mode, only players approved with `/allow` can send requests to you. Explicit blocks take precedence.
- **Shared homes:** shared homes appear as `<owner>:<home>` and can be used with `/home`.
- **Name/UUID cache:** player names are cached to UUIDs when players join, allowing some block/allow/deny operations to resolve previously-seen offline players.

## Build & Install

This project is a native Calcite (Calx) plugin (`main.calx` + `plugin.toml`).

### Prerequisites

- Calcite/Calx toolchain installed (`calx` available) — install guide: https://calxlang.com/guide/install/
- Calcite SDK dependency path in `calx.toml` is valid (`../../calcite/plugins/sdk` in this repo layout)
- Calcite server binary available for packaging (`--pack-plugin`)

### 1) Build the native plugin library

```bash
calx build --plugin main.calx -o libcustom_commands.so
```

This compiles `main.calx` using `plugin.toml` (plugin ID/version/capabilities).

### 2) Package as a `.calcite` bundle (recommended for installation)

Calcite plugin bundles use the `.calcite` extension (a zip archive containing `plugin.toml` and native libraries under `native/`).

```bash
mkdir -p package/native
cp plugin.toml package/
cp libcustom_commands.so package/native/linux-x64.so

# Pack using the Calcite server binary
path/to/calcite --pack-plugin package
```

This creates `package.calcite` next to the `package/` directory. You can rename it, for example:

```bash
mv package.calcite calsuite-v1.1.0.calcite
```

> Use the native library path that matches the target server platform (examples: `native/linux-x64.so`, `native/linux-arm64.so`, `native/windows-x64.dll`, `native/macos-arm64.dylib`).

### 3) Install on a Calcite server

1. Stop the server.
2. Copy the `.calcite` bundle into the server `plugins/` directory (do not unpack it).
3. Start the server.

> Note: Native Calcite plugins run unsandboxed. Depending on your server configuration, you may need to trust the plugin ID/capabilities in your Calcite server config.
>
> Example (`calcite.properties`):
> ```properties
> # trusted-plugins: comma-separated plugin IDs allowed to load prebuilt native libraries (loose
> # or bundled) or build with --allow-unsafe. They get every requested capability except
> # session_op, which requires an explicit grant in plugins/capabilities.toml.
> trusted-plugins=calsuite
> ```

### Development quick check

For a quick local compile check (without packaging):

```bash
calx build --plugin main.calx -o /tmp/calsuite_test.so
```

## Known limitations / roadmap

- Some safety checks and planned PVP controls may still need expansion.
- Offline-player handling is limited by the available Calcite player/save APIs (some cleanup is deferred until the player rejoins or interacts again).
- Command argument autocomplete is static where supported by the current Calcite SDK (dynamic suggestions such as home names are not available).