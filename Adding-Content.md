**This page has last been updated for v0.1.0**

If your plugin is used on Minecraft 1.21.8, you can add custom items and effects to the game.

### Creating mods

In order to add custom content, you need to bundle it under a `Mod`. Mods need a namespace and a version, and both are strings. To create a mod, simply do
```java
Mod mod = new Mod(namespace, version)
```

Next, you can add items and effects to your mod. Items and effects have many customization options, and it is recommended that you look at the classes for [ModdedItem](https://github.com/MythicalFlame/NetherReactor/blob/master/netherreactor-core/src/main/java/me/mythicalflame/netherreactor/content/ModdedItem.java) and [ModdedEffect](https://github.com/MythicalFlame/NetherReactor/blob/master/netherreactor-core/src/main/java/me/mythicalflame/netherreactor/content/ModdedEffect.java) for more information.

#### Items

To register an item, simply add it to your mod with a namespace and ID like below:
```java
mod.addItem(new ModdedItem(new ModdedItem.ItemProperties(Key.key("moreoresmod", "titanium_ingot"))));
```
You can also add [components](https://minecraft.wiki/w/Data_component_format#List_of_components) to items by specifying the component's key and then wrapping the value in a lambda:
```java
mod.addItem(new ModdedItem(new ModdedItem.ItemProperties(Key.key("moreoresmod", "odd_ingot")).setValuedComponent(Key.key("minecraft", "max_stack_size"), () -> 17)));
```

#### Effects

Adding effects follows a similar process as items:
```java
mod.addEffect(new ModdedEffect(Key.key("moreeffectsmod", "gigantism"), PotionEffectTypeCategory.BENEFICIAL, 0xFF00FF)
    .addAttributeModifier(Key.key("minecraft", "scale"), new NamespacedKey("moreeffectsmod", "effect.gigantism.step_height"), 4.0, AttributeModifier.Operation.ADD_NUMBER)
    .addAttributeModifier(Key.key("minecraft", "step_height"), new NamespacedKey("moreeffectsmod", "effect.gigantism.scale"), 5.0, AttributeModifier.Operation.ADD_NUMBER)
);
```

### Registering mods

To register a mod, simply call
```java
NetherReactorBootstrapper.registerMod(mod);
```
This must be done in the bootstrap phase.

### Item types

By default, any custom items disguise as `Material.SHULKER_SHELL` to any Bukkit plugins, in order to prevent errors. This can be changed in the item constructor. If your plugin relies on using `Material` to detect the type of an item, it may fail if custom items exist. Because of this, it is recommended to use `ItemType` instead. Note that you should not call `ItemStack#getType#asItemType`, as this relies on `Material`. Instead, to get the `ItemType` for an `ItemStack`, you should call `NetherReactorAPI#getItemType` or `NetherReactorAPI#getItemTypeOrThrow`.