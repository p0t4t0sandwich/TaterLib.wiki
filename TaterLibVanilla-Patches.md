Effectively "patches", minor changes to the common vanilla implementation are implemented as mixins.
(This list has gone by the wayside and needs updating, more serves as a fun notes section)

## 1.14.4 -> 1.15
- `VanillaPlayer.setSpawn` -- now uses `BlockPos,boolean,boolean` instead of `BlockPos,boolean`

## 1.15 -> 1.16
- `VanillaLivingEntity.setMaxHealth` -- `SharedMonsterAttributes` changed to `Attributes`
- `VanillaCommandRegisterEvent,VanillaBrigadierCommandRegisterEvent` -- `Commands.CommandSelection` enum added in 1.16
- `VanillaWorld.dimension` -- Transition from using the registry to getting the `ResourceLocation` from the level directly via `level.location()`
- `VanillaItemStack.setDisplayName` -- changed from `TextComponent::new` to `Component::nullToEmpty` 
- `VanillaEntity.setCustomName` -- changed from `TextComponent::new` to `Component::nullToEmpty` 
- `VanillaEntity.biome` -- chaned from `entity.getCommandSenderBlockPosition()` to `entity.blockPosition()`
- `VanillaEntity.teleport` -- `entity.changeDimension` now takes a server level rather than a dimentiontype
- `VanillaPlayer.sendMessage,kick` -- changed from `TextComponent::new` to `Component::nullToEmpty`
- `VanillaPlayer.setSpawn` -- `setRespawnPosition` now takes an additional  `Dimension` argument
- `VanillaCommandSender.sendMessage` -- changed from `TextComponent::new` to `Component::nullToEmpty`
- `PlayerRespawnMixin` -- params changed from `player, dimensionType, alive` to `player, alive`
- `ServerStartingMixin,ServerStartedMixin` -- target `MinecraftServer.run` renamed to `MinecraftServer.runServer`

## 1.16.1 -> 1.16.5
- `VanillaEntity.biome` -- `Registry` replaced by `BuiltinRegistries`
- `VanillaPlayer.setSpawn` -- `setRespawnPosition` uses an added float parameter

## 1.16.5 -> 1.17
- `VanillaEntity.teleport` -- Java version changes, and now uses `entity.getRotationVector()`
- `VanillaEntity.removed` -- Now uses 
- `VanillaEntityDeathEvent.droppedExp` -- Java version changes
- `VanillaLocation#new(Entity)` -- `entity.remove()` is parameterless
- `VanillaPlayer.inventory` -- Uses `player.inventory` property
- `VanillaPlayer`
  - `allowFlight,canFly,isFlying,setFlying` -- uses `player.abilities` property
- `PlayerMessageMixin,PlayerLogoutMixin` -- uses `ServerboundChatPacket.player` instead of `ServerboundChatPacket.getPlayer`
- `CustomPayloadPacket` -- no longer requires an accessor for `identifier`
- `CustomPayloadMixin` -- uses `player` instead of `getPlayer`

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
- `PlayerRespawnMixin` `onPlayerRespawn(ServerPlayer player, boolean alive)` -> `onPlayerRespawn(ServerPlayer player, boolean alive, Entity.RemovalReason removalReason)`

## 1.21 -> 1.21.2
### `Entity_API` Mixin
- `Entity#changeDimension(DimensionTransition)` -> `Entity#teleport(TeleportTransition)`
- changed `entity1 -> {}` to `TeleportTransition.DO_NOTHING`
- `Entity#hasPermissions(int)` no longer exisits, moved API impl to `Player_API`
- `Entity#sendSystemMessage(Component)` no longer exisits, moved API impl to `Player_API`

### `LivingEntity_API` Mixin
- `LivingEntity#hurt` -> `LivingEntity#hurtServer`

### `Player_API` Mixin
- Now implements `permissible$hasPermission` instead of `Entity_API`
- Now implements `cmdSender$sendMessage` instead of `Entity_API`

### Scheduler
- `net.minecraft.Util#backgroundExecutor` returning `ExecutorService` -> `TracingExecutor`