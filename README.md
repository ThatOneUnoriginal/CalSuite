# CalSuite

> A lightweight Calcite plugin for Minecraft servers — simple, configurable player utilities built to grow.

## ✨ Current Commands

| Command | Alias | What it does | Arguments |
| --- | --- | --- | --- |
| `/sethome` | `/sh` | Save your current location as a named home. | `name` *(optional, default: `home`)* |
| `/home` | `/hm` | Teleport to a saved home in the same dimension. | `name` *(optional, default: `home`)* |
| `/deletehome` | `/delhome` | Delete a saved home. | `name` *(optional, default: `home`)* |
| `/tpuser` | `/tpu` | Send a teleport request to another player (only if they allow requests, same dimension only). Only one outgoing request can be pending at a time. | `target` *(required)*, `override` *(optional)* |
| `/tpaccept` | `/tpa` | Accept a pending teleport request from another player. | `requester` *(required)* |
| `/tpdeny` | `/tpd` | Deny a pending teleport request from another player. | `requester` *(required)* |
| `/tpcancel` | `/tpc` | Cancel your pending teleport request to another player. | `target` *(required)* |
| `/tprequest` | `/tpr` | Enable or disable teleport requests from other players. | `setting` *(required: `on` \| `off`)* |

## 🧭 Planned Commands

| Command | What it does | Arguments |
| --- | --- | --- |
| `/listhomes` | List all saved homes. | *(none)* |
| `/homeinfo` | Show details for a saved home. | `name` *(required)* |
| `/renamehome` | Rename an existing home. | `old_name` *(required)*, `new_name` *(required)* |
| `/sharehome` | Share a home with another user, allowing them to teleport to it as though it were their own. If home limits are introduced, shared homes should have separate limits. Each user should have a limit on how many homes they can share and how many shared homes they can access. | `name` *(required)*, `<user>` *(required)* |
| `/usharehome` | Remove a user's access to a previously shared home. | `name` *(required)*, `<user>` *(required)* |
| `/ihome` | Send a user an invitation to visit a home. The invited user can teleport to the home, but it is not added to their shared homes. They cannot teleport to it again unless they receive another invitation. | `name` *(required)*, `<user>` *(required)* |
| `/pvp` | Enable or disable player-vs-player combat (off by default; PVE unaffected). | `setting` *(required: `on` \| `off`)* |

## 🛠️ To Implement

### 🛡️ Teleport Safety

> Applies to `/sethome`, `/home`, and `/tpuser` (both requester and target, where relevant).

- [ ] Block teleport-related actions when the player is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [ ] Block teleport-related actions when the player has recently died.
- [ ] Block teleport-related actions when the player is dead.
- [ ] Block teleport-related actions when the player is swimming.
- [ ] Block teleport-related actions when the player is in lava.
- [ ] Block teleport-related actions when the player is crawling, or when the spawn/destination area would suffocate the player.
- [ ] Block teleport-related actions when the player is flying or falling.

### 📬 Teleport Requests

- [ ] Add a delay between command call and command execution for `/home` and `/tpuser`.
- [x] Add a request flow for `/tpuser` so the target can accept specific requests.
- [x] Add `/tpdeny <user>` to reject a teleport request.
- [x] Add `/tpcancel <user>` to cancel an outgoing teleport request.
- [ ] Automatically cancel a teleport request if the target does not explicitly accept or deny it within a timeout.
- [ ] Apply a cooldown for the target of `/tpuser`.
- [ ] Add a block command to prevent specific users from requesting teleports (possible name: `/tpblock <user>`).
- [ ] Add an unblock command to allow users back (possible name: `/tpublock <user>`).
- [ ] Add a reverse teleport request feature where target can request teleport to requester (possible name: `/tphere <user>`).

### 🏠 Homes

- [ ] Add `/listhomes` List all saved homes. Homes the user can teleport to will be highlighted. 
- [ ] Add `/homeinfo <name>` Show details for a saved home.
- [ ] Add `/renamehome <old_name> <new_name>` Rename an existing home.
- [ ] Add per-player limit for homes. A per-user `/sethome` limit may be created (limit unset). Limits may also be per dimension, meaning the Overworld, Nether, and End could each have their own limit.
- [ ] Add `/sharehome <name> <user>` Share a home with another user, allowing them to teleport to it as though it were their own. If home limits are introduced, shared homes should have separate limits. Each user should have a limit on how many homes they can share and how many shared homes they can access.
- [ ] Add `/usharehome <name> <user>` Remove a user's access to a previously shared home.
- [ ] Add `/ihome <name> <user>` Send a user an invitation to visit a home. The invited user can teleport to the home, but it is not added to their shared homes. They cannot teleport to it again unless they receive another invitation.

### 🌌 Cross-Dimension Travel (Considered)

- [ ] Optionally allow cross-dimension teleports for `/home` and `/tpuser`, with restrictions:
  - The player must have already visited the destination dimension; teleport commands cannot be used to enter a dimension for the first time.
  - Cross-dimension teleports may require a cost (likely a costly XP-point cost), keeping natural travel methods (Nether/End portals) as the default/expected path.

### ⚔️ PVP

- [ ] Add `/pvp <on|off>` toggle. PVP is off by default.
  - When off, players cannot attack other players directly.
  - PVE interactions are unaffected.
