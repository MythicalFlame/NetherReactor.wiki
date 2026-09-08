**This page has last been updated for v0.1.0**

If you wish to modify the game's code, you can use the instrumentation features from NetherReactor.

### Constructing patches

There are many types of patches. You can see the full list [here](https://github.com/MythicalFlame/NetherReactor/tree/master/netherreactor-instrumentation/src/main/java/me/mythicalflame/netherreactor/instrumentation/patches). For this section, I will go over how to create a `MethodOverwritePatch`. First, you need the full class name (including the package) of the class you want to patch, in addition to the full method name and full name of all of the classes of the parameters of the method you want to overwrite.

For example, let's try to make a chicken breedable with any item and not just seeds in Minecraft 1.21.8. Looking at the `net.minecraft.world.entity.animal.Chicken` class in [the game's code](https://minecraft.wiki/w/Tutorial:See_Minecraft%27s_code), we see that there is a method called `isFood` taking in `net.minecraft.world.item.ItemStack` as a parameter. We want this to always return `true`. Therefore, we want the method's content to be `{ return true; }`. Note that there are braces, just like you are writing the method yourself. Note that if you want to call any methods you should also use the full name of any classes. You will also need to use `$1` to reference the first parameter, etc. You can see more info on the format [here](https://www.javassist.org/tutorial/tutorial2.html#alter) (disregard the code on that page).

Here is the full patch construction for the chicken example:
```java
Patch patch = new MethodOverwritePatch(
    "net.minecraft.world.entity.animal.Chicken",
    "isFood",
    new String[]{"net.minecraft.world.item.ItemStack"},
    "{ return true; }"
);
```

### Registering patches

To register a patch, simply call
```java
NetherReactorBootstrapper.registerPatch(patch);
```
Note that if your patch is registered after a class is loaded, NetherReactor will try to redefine the class, which restricts some behaviour. Redefined classes may not add new fields, methods, or implement new interfaces, however, you can still modify existing methods. Therefore, you should ideally register patches during the bootstrapper phase if possible.