# Commands

| Command | Purpose | Arguments |
| ------- | ------- | --------- |
| `/sethome` | Save your current location as a named home. | `name` (optional, default: `home`) |
| `/home` | Teleport to a saved home in the same dimension. | `name` (optional, default: `home`) |
| `/deletehome` | Delete a saved home. | `name` (optional, default: `home`) |
| `/teleportto` | Teleport to another player if they have teleport requests enabled (same dimension only). | `target` (required) |
| `/teleportrequests` | Allow or deny teleport requests from other players. | `setting` (required: `on` or `off`) |

## Planned Commands

| Command | Purpose | Arguments |
| ------- | ------- | --------- |
| `/listhomes` | List all saved homes. | *(none)* |
| `/homeinfo` | Show details for a saved home. | `name` (required) |
| `/renamehome` | Rename a saved home. | `old_name` (required), `new_name` (required) |

## To Implement

### General
- [ ] Add a delay between command call and command execution for `/home` and `/teleportto`.
- [ ] Add a request flow for `/teleportto` so the target can accept or reject specific requests.
- [ ] Add commands for handling teleport requests (possible names: `/tpaccept`, `/tpdeny`).
- [ ] Add a command to cancel an outgoing teleport request (possible name: `/tpcancel`).
- [ ] Automatically cancel a teleport request if the target does not explicitly accept or deny it within a timeout.
- [ ] Introduce a per-player limit for homes.
- [ ] Allow users to share homes with others (shared homes would not count toward the normal home limit; may use separate limits for homes shared by a user and homes shared with a user).

### `/sethome`
- [ ] Block command use if the player is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [ ] Block command use if the player has recently died.
- [ ] Block command use if the player is swimming.
- [ ] Block command use if the player is in lava.
- [ ] Block command use if the player is crawling, or if the spawn area would suffocate the user.
- [ ] Block command use if the player is flying or falling.
- [ ] Block command use if the player is dead.

### `/home`
- [ ] Block teleport if the player is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [ ] Block teleport if the player has recently died.
- [ ] Block teleport if the player is swimming.
- [ ] Block teleport if the player is in lava.
- [ ] Block teleport if the player is crawling, or if the spawn area would suffocate the user.
- [ ] Block teleport if the player is flying or falling.
- [ ] Block teleport if the player is dead.

### `/teleportto` (requester)
- [ ] Block teleport if the requester is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [ ] Block teleport if the requester has recently died.
- [ ] Block teleport if the requester is swimming.
- [ ] Block teleport if the requester is in lava.
- [ ] Block teleport if the requester is crawling, or if the spawn area would suffocate the user.
- [ ] Block teleport if the requester is flying or falling.
- [ ] Block teleport if the requester is dead.

### `/teleportto` (target)
- [ ] Block being teleported to if the target is in combat (attacking users or non-passive mobs, or being attacked by users or non-passive mobs).
- [ ] Block being teleported to if the target has recently died.
- [ ] Block being teleported to if the target is swimming.
- [ ] Block being teleported to if the target is in lava.
- [ ] Block being teleported to if the target is crawling, or if the spawn area would suffocate the user.
- [ ] Block being teleported to if the target is flying or falling.
- [ ] Block being teleported to if the target is dead.
- [ ] Apply a cooldown for the target of `/teleportto`.
