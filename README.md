# Custom Commands

> A lightweight Calcite plugin for Minecraft servers — simple, configurable player utilities built to grow.

## ✨ Current Commands

| Command | What it does | Arguments |
| --- | --- | --- |
| `/sethome` | Save your current location as a named home. | `name` *(optional, default: `home`)* |
| `/home` | Teleport to a saved home in the same dimension. | `name` *(optional, default: `home`)* |
| `/deletehome` | Delete a saved home. | `name` *(optional, default: `home`)* |
| `/teleportto` | Teleport to another player (only if they allow requests, same dimension only). | `target` *(required)* |
| `/teleportrequests` | Enable or disable teleport requests from other players. | `setting` *(required: `on` \| `off`)* |

## 🧭 Planned Commands

| Command | What it does | Arguments |
| --- | --- | --- |
| `/listhomes` | List all saved homes. | *(none)* |
| `/homeinfo` | Show details for a saved home. | `name` *(required)* |
| `/renamehome` | Rename an existing home. | `old_name` *(required)*, `new_name` *(required)* |

## 🛠️ To Implement

### 🛡️ Teleport Safety

> Applies to `/sethome`, `/home`, and `/teleportto` (both requester and target, where relevant).

- [ ] Block teleport-related actions when the player is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [ ] Block teleport-related actions when the player has recently died.
- [ ] Block teleport-related actions when the player is dead.
- [ ] Block teleport-related actions when the player is swimming.
- [ ] Block teleport-related actions when the player is in lava.
- [ ] Block teleport-related actions when the player is crawling, or when the spawn/destination area would suffocate the player.
- [ ] Block teleport-related actions when the player is flying or falling.

### 📬 Teleport Requests

- [ ] Add a delay between command call and command execution for `/home` and `/teleportto`.
- [ ] Add a request flow for `/teleportto` so the target can accept or reject specific requests.
- [ ] Add commands for handling teleport requests (possible names: `/tpaccept`, `/tpdeny`).
- [ ] Add a command to cancel an outgoing teleport request (possible name: `/tpcancel`).
- [ ] Automatically cancel a teleport request if the target does not explicitly accept or deny it within a timeout.
- [ ] Apply a cooldown for the target of `/teleportto`.

### 🏠 Homes

- [ ] Introduce a per-player limit for homes.
- [ ] Allow users to share homes with others (shared homes would not count toward the normal home limit; may use separate limits for homes shared by a user and homes shared with a user).
