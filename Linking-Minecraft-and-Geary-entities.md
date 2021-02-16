The vanilla server code is very inheritance based so they simply have a hierarchy of classes that get instantiated when a new mob gets spawned. 

# Minecraft

The server also registers `EntityTypes` objects that associate with each entity type. These are used across the NMS codebase, for instance in a map of types to mob attributes (like max health, or knockback resistance). Mobzy mainly handles injecting new types into the server for our custom entities.

Inheritance gets rather painful to work with, which is why we started this ECS in the first place, but inevitably we will need to interact with Minecraft code. We call these vanilla Minecraft entities bukkit entities. The rest of this page will explain some logic about how we link geary entities to bukkit entities.

# Wrapping bukkit entities

Currently, we may wrap around existing bukkit entities and attach our own components to them. To the end user converting between the two looks like:

```kotlin
geary(bukkitEntity)    // bukkit -> geary
gearyEntity.toBukkit() // geary -> bukkit
```

### bukkit -> geary

Internally, BukkitEntityAccess manages a map of `UUID`s to boxed `GearyEntity` objects. The geary extension DSL allows us to register things that should happen to the ECS entity when a bukkit entity gets added or removed. 

There are listeners to add players into the ECS on login, and remove geary entities from the ECS when the bukkit entity is removed. Currently we `DO NOT` add all entities into the ECS when they are added to the world due to performance reasons.

To actually convert from bukkit to geary, we just use the UUID map. Currently, extensions may also register additional steps for getting the entity, with the final step being to just add a new entity into the ECS (we can also use `gearyOrNull` to not do this step).

### geary -> bukkit

When we create a wrapper for a bukkit entity, we add a `BukkitEntityComponent` that just holds the corresponding bukkit entity in our ECS. `toBukkit` is just an extension function that goes through this component and can optionally attempt to cast the returned entity.
