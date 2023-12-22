Here's a list of missing implementations that I've been trying to keep track of.

Note: Features are backported, so it is safe to assume that all features missing in a version are also missing in older versions, unless specified otherwise. If you find an inconsistency here, feel free to raise an issue.

## Commands

### Sponge 8+

- `BrigadierCommandRegisterEvent.getDispatcher()` does not return a usable dispatcher, as Sponge does not expose on as far as I'm aware.

## Events

### Bukkit latest

- `AbstractAdvancementProgress` requires Paper's `PlayerAdvancementCriterionGrantEvent` to fire

### Bukkit 1.7.10

- `BukkitPlayerDeathEvent`'s `hasKeepInventory` and `setKeepInventory` are not implemented
- `PlayerAdvancementProgressEvent` can not be implemented

### Bukkit 1.6.4

- `PlayerAdvancementFinishedEvent` can not be implemented

### Bukkit beta 1.7.3

- `PlayerDeathEvent` needs an improved `getDeathMessage`
- `onEntityDamageByEntity` and `onEntityDamageByBlock` need a proper listener
- Doesn't support messaging channels

### Bungee

- `PlayerMessageEvent` needs `recipients` and `setRecipients`

### Fabric 1.20.2

- `EntityDeathEvent` needs `getDrops`, `setDrops`, `clearDrops`, and `setDroppedExp`
- need `EntityDamageByEntityEvent` and `EntityDamageByBlockEvent`
- `PlayerDeathEvent` needs `setDeathMessage`, `hasKeepInventory`, and `setKeepInventory`
- `PlayerMessageEvent` needs `recipients` and `setRecipients`
- `PlayerRespawnEvent` needs `isBedSpawn` and `isAnchorSpawn`

### Fabric 1.18

- `EntityDeathEvent` needs `getDroppedExp`

### Fabric 1.12 and below

- `FabricPlayerAdvancementProgressMixin` and `FabricPlayerAdvancementFinishedMixin` need to be implemented

### Forge 1.20.2

- need `EntityDamageByEntityEvent` and `EntityDamageByBlockEvent`
- `PlayerDeathEvent` needs `hasKeepInventory`, and `setKeepInventory`
- `PlayerMessageEvent` needs `recipients` and `setRecipients`
- `PlayerRespawnEvent` needs `isBedSpawn` and `isAnchorSpawn`

### Forge 1.18

- `EntityDeathEvent` needs `getDroppedExp`
- `PlayerDeathEvent` needs `getDroppedExp`

### Sponge 11

- `EntityDeathEvent` needs `getDrops`, `setDrops`, `clearDrops`, `getDroppedExp`, and `setDroppedExp`
- `PlayerMessageEvent` needs `recipients` and `setRecipients`
- `PlayerRespawnEvent` needs `isAnchorSpawn`
- `PlayerAdvancementProgressEvent` needs `getCriterion` to be implemented

### Sponge 6

- `EntityDeathEvent` needs `hasKeepInventory`, and `setKeepInventory`

### Velocity

- `PlayerMessageEvent` needs `recipients` and `setRecipients`

## Gamemodes

- No Adventure mode below 1.3.1
- No Spectator mode below 1.8

## Items

- Forge 1.12 and below needs player inv handling

## Permissions

- Forge 1.9.4 and below do not have a string-based permissions API

## Plugin Messages

- Fabric All lacking an event listener server-side
- Forge All lacking an event listener server-side
- Forge 1.12.2 lacking a method to send
- Sponge All lacking an event listener server-side

## Player

### Bukkit b1.7.3

- Missing `Player.getPing`

### Bukkit 1.8-1.17

- Set up NMS and use that for `Player.getPing` instead of reflection

### Sponge 4

- Missing `PlayerInventory` implementation

### Sponge All

- Missing `Player#setSpawn`