Effectively "patches", minor changes to the common vanilla implementation are implemented as mixins.

## 1.18 -> 1.19 changes:

- `ServerStartingMixin_1_18`
  - specifically the AW entry for `MinecraftServer.resources`
- `VanillaEntity#biome()`
- `VanillaEntityDeathEvent#droppedExp()`
  - added AW for protected `LivingEntity#getExperienceReward(Player)`)
- `VanillaBrigadierCommandRegisterEvent#getPlayer(CommandSourceStack)`

## 1.18 -> 1.18.2

Changes to command registration

## 1.19 -> 1.19.1

### TaterLib Classes

- VanillaCommandSender.sendMessage

### Mixins

- PlayerMessageMixin

## 1.19.1 -> 1.19.3

### TaterLib Classes

- VanillaEntity.teleport
- VanillaPlayer.setSpawn

## 1.19.3 -> 1.19.4

### Events

- VanillaEntityDamageEvent.getCause

### Mixins

- ServerStartedMixin

## 1.19.4 -> 1.20

### TaterLib Classes

Entity#getLevel() -> Entity#level()
- VanillaEntity.getDimension
- VanillaEntity.getBiome

### Mixins

- EntityDamageMixin

## 1.20 -> 1.20.4

### TaterLib Classes

- VanillaPlayer.getPing
- VanillaPlayer.sendPluginMessage

### Events

Notable change: Advancement ->  AdvancementHolder
- VanillaPlayerAdvancementEvent
- VanillaPluginMessageEvent

### Mixins

- PlayerAdvancementFinishedMixin
- PlayerAdvancementProgressMixin
- PlayerLoginMixin
- CustomPayloadMixin

## 1.20.4 -> 1.20.6

### TaterLib Classes

- VanillaItemStack.hasDisplayName
- VanillaItemStack.setDisplayName

### Mixins

- CustomPayloadMixin

## 1.20.6 - 1.21

- `ResourceLocation.of` -> `ResourceLocation.bySeparator`
- `Entity#teleport`: `serverLevel.get()` -> `DimensionTransition`
- `PlayerLogoutMixin` `onLogout(Component reason` -> `onLogout(DisconnectionDetails details)`
- `VanillaEntityDeathEvent` `getExperienceReward` -> `getExperienceReward((ServerLevel) entity.level(), entity)`
- `PlayerRespawnMixin` `onPlayerRespawn(ServerPlayer player, boolean alive)` -> ``onPlayerRespawn(ServerPlayer player, boolean alive, Entity.RemovalReason removalReason)`