**This page has last been updated for v0.1.0**

*NOTE: In order to use NetherReactor, your plugin must be a [Paper plugin](https://docs.papermc.io/paper/dev/getting-started/paper-plugins/).*

*NOTE: As of v0.1.0, some capabilities of NetherReactor, like adding custom items and effects, are only available on Minecraft 1.21.8. Modifying the game's code is available on any version.*

### Adding NetherReactor as a dependency

#### Gradle

First, add [JitPack](https://jitpack.io/) to your `build.gradle`:
```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```

Next, add NetherReactor as a dependency:
```gradle
dependencies {
    compileOnly 'com.github.MythicalFlame:NetherReactor:v0.1.0'
}
```

#### Maven

First, add [JitPack](https://jitpack.io/) to your `pom.xml`:
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

Next, add NetherReactor as a dependency:
```xml
<dependency>
    <groupId>com.github.MythicalFlame</groupId>
    <artifactId>NetherReactor</artifactId>
    <version>v0.1.0</version>
</dependency>
```

### Using NetherReactor

Once you have added NetherReactor as a dependency, you can call the methods `registerMod` and `registerPatch` from `NetherReactorBootstrapper` in your [plugin bootstrapper](https://docs.papermc.io/paper/dev/getting-started/paper-plugins/#bootstrapper).

For more details on how to use NetherReactor see the other pages on this wiki.