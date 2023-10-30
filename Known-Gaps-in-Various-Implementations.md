Here's a list of missing implementations that I've been trying to keep track of.

Note: Features are backported, so it is safe to assume that all features missing in a version are also missing in older versions, unless specified otherwise. If you find an inconsistency here, feel free to raise an issue.

### Bukkit latest

- `AbstractAdvancementProgress` requires Paper's `PlayerAdvancementCriterionGrantEvent` to fire

### Bukkit 1.7.10

- Doesn't seem to be an `EntitySpawnEvent`
- `BukkitPlayerDeathEvent`'s `hasKeepInventory` and `setKeepInventory` are not implemented
- `PlayerAdvancementProgressEvent` can not be implemented

### Bukkit 1.6.4

- `PlayerAdvancementFinishedEvent` can not be implemented

### Bukkit beta 1.7.3

- `PlayerDeathEvent` can not be implemented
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