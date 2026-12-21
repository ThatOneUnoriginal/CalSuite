# CalSuite

> A lightweight Calcite plugin for Minecraft servers — simple, configurable player utilities built to grow.

## ✨ Current Commands

| Command | Alias | What it does | Arguments |
| --- | --- | --- | --- |
| `/sethome` | `/sh` | Save your current location as a named home (max 5 homes per player). Existing homes must be replaced with `override` or deleted first. | `name` *(optional, default: `home`)*, `override` *(optional)* |
| `/home` | `/h` | Teleport to a saved home in the same dimension. | `name` *(optional, default: `home`)* |
| `/deletehome` | `/delhome` | Delete a saved home. | `name` *(required)* |
| `/listhomes` | `/homes` | List all saved homes (colored by dimension). | *(none)* |
| `/homeinfo` | `/hinfo` | Show a saved home's dimension and coordinates. | `name` *(optional, default: `home`)* |
| `/renamehome` | `/renhome` | Rename an existing home. | `home` *(required)*, `new_name` *(required)* |
| `/sharehome` | `/hshare` | Send a request to share a home with another player (includes home location/dimension; pending requests expire after 60s). | `home` *(required)*, `user` *(required)*, `override` *(optional)* |
| `/unsharehome` | `/hunshare` | Remove a home share or cancel a pending home share/invite request. | `home` *(required)*, `user` *(required)* |
| `/invitehome` | `/hinvite` | Send a temporary invite to teleport another player to your home once on acceptance (5s countdown; pending requests expire after 60s). | `home` *(required)*, `user` *(required)*, `override` *(optional)* |
| `/homeyes` | `/hyes` | Accept a pending home share/invite request. | `requester` *(required)* |
| `/homeno` | `/hno` | Deny a pending home share/invite request. | `requester` *(required)* |
| `/listhomeshare` | `/lhshare` | Show home-sharing relationships and pending home requests/invites. | *(none)* |
| `/tpuser` | `/tpu` | Send a teleport request to another player (request to teleport to them). Only one outgoing request (`/tpu` or `/tph`) can be pending at a time. Requests expire after 60 seconds if not answered. | `target` *(required)*, `override` *(optional)* |
| `/tphere` | `/tph` | Send a teleport request asking another player to teleport to you. Uses the same request/cooldown rules as `/tpuser`. | `target` *(required)*, `override` *(optional)* |
| `/tpaccept` | `/tpyes` | Accept a pending teleport request from another player (teleports the correct player based on request type). | `requester` *(required)* |
| `/tpdeny` | `/tpno` | Deny a pending teleport request from another player. | `requester` *(required)* |
| `/tpcancel` | `/tpcan` | Cancel your pending outgoing teleport request. | *(none)* |
| `/tplist` | `/tpl` | List pending teleport requests (incoming and/or outgoing). | `filter` *(optional: `in` \| `out` \| `all`, default: `all`)* |
| `/block` | *(none)* | Add/list per-user block restrictions (`teleportRequests`, `shareRequests`, `all`, `list`). | `user` *(required)*, `action` *(required)*, `state` *(optional, default: `on`)* |
| `/unblock` | *(none)* | Remove per-user block restrictions. | `user` *(required)*, `action` *(required)* |
| `/settings` | *(none)* | Configure player settings and request modes. | `allowOfflineShareTeleports <true|false>`, `blacklist <teleportRequests|shareRequests>`, `whitelist <teleportRequests|shareRequests>` |
| `/allow` | *(none)* | Approve a user for whitelist-mode incoming requests (one-way). | `user` *(required)*, `action` *(required: `teleportRequests` \| `shareRequests` \| `all`)* |
| `/deny` | *(none)* | Remove whitelist approval for a user (one-way; cancels pending affected requests). | `user` *(required)*, `action` *(required: `teleportRequests` \| `shareRequests` \| `all`)* |

## 🧭 Planned Commands

| Command | What it does | Arguments |
| --- | --- | --- |
| `/pvp` | Enable or disable player-vs-player combat (off by default; PVE unaffected). | `setting` *(required: `on` \| `off`)* |

## 🛠️ To Implement

### 🛡️ Teleport Safety

> Applies to `/sethome`, `/home`, `/tpuser`, and `/tphere` (both requester and target, where relevant).

- [ ] Block teleport-related actions when the player is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [x] Block teleport-related actions when the player has recently died (death cooldown: 6 minutes).
- [ ] Block teleport-related actions when the player is dead.
- [ ] Block teleport-related actions when the player is swimming.
- [ ] Block teleport-related actions when the player is in lava.
- [ ] Block teleport-related actions when the player is crawling, or when the spawn/destination area would suffocate the player.
- [ ] Block teleport-related actions when the player is flying or falling.

### 📬 Teleport Requests

- [x] Add a 5-second interruptible countdown before teleport execution for `/home` and accepted `/tpuser`/`/tphere` requests.
- [x] Add a request flow for `/tpuser` so the target can accept specific requests.
- [x] Add `/tpdeny <user>` to reject a teleport request.
- [x] Add `/tpcancel` to cancel an outgoing teleport request.
- [x] Automatically cancel a teleport request if the target does not explicitly accept or deny it within a timeout (60 seconds).
- [x] Apply a teleport cooldown after accepted, denied, or expired requests (prevents immediate re-requesting/accepting after resolution).
- [x] Add `/tplist` to view pending incoming/outgoing teleport requests.
- [x] Invalidate pending teleport requests on player join/quit (quit notifies the other party; join silently cleans up stale requests).
- [x] Add `/block <user> <action> [state]` to manage per-user restrictions (`teleportRequests`, `shareRequests`, `list`, `all`; `all` applies individual restrictions).
- [x] Add a reverse teleport request feature where a user requests another player to teleport to them (`/tphere <user>`).

### 🏠 Homes

- [x] Add `/listhomes` (alias `/homes`) to list all saved homes, colored by dimension (including homes shared with you as `<user>:<home>`).
- [x] Add `/homeinfo` (alias `/hinfo`) to show a saved home's dimension and coordinates.
- [x] Add `/sharehome` (alias `/hshare`) to request sharing a home with another player.
- [x] Add `/unsharehome` (alias `/hunshare`) to remove a share or cancel a pending home share/invite request.
- [x] Add `/invitehome` (alias `/hinvite`) to send a one-time home teleport invitation (accepted via `/homeyes`).
- [x] Add `/homeyes` / `/homeno` to accept/deny home share and invite requests.
- [x] Add `/listhomeshare` (alias `/lhshare`) to show sharing relationships and pending home requests/invites.
- [x] Add `/renamehome` (alias `/renhome`) to rename an existing home.
- [x] Add per-player limit for homes (max 5). A per-user `/sethome` limit may be created (limit unset). Limits may also be per dimension, meaning the Overworld, Nether, and End could each have their own limit.
- [x] Add `/sharehome <name> <user>` Share a home with another user, allowing them to teleport to it as though it were their own. If home limits are introduced, shared homes should have separate limits. Each user should have a limit on how many homes they can share and how many shared homes they can access.
- [x] Add `/usharehome <name> <user>` Remove a user's access to a previously shared home.
- [x] Add `/invitehome <name> <user>` Send a user an invitation to visit a home. The invited user can teleport to the home, but it is not added to their shared homes. They cannot teleport to it again unless they receive another invitation.

### 🌌 Cross-Dimension Travel (Considered)

- [ ] Optionally allow cross-dimension teleports for `/home` and `/tpuser`, with restrictions:
  - The player must have already visited the destination dimension; teleport commands cannot be used to enter a dimension for the first time.
  - Cross-dimension teleports may require a cost (likely a costly XP-point cost), keeping natural travel methods (Nether/End portals) as the default/expected path.

### ⚔️ PVP

- [ ] Add `/pvp <on|off>` toggle. PVP is off by default.
  - When off, players cannot attack other players directly.
  - PVE interactions are unaffected.
