# Getting Started - SpigotPlugin Explained

When you make a simple-spigot project, unless you're using simple-spigot extremely lightly, you'll most likely need to make your main class extend [SpigotPlugin](https://github.com/Hyfe-JavaDebug/simple-spigot/blob/master/src/main/java/me/hyfe/simplespigot/plugin/SpigotPlugin.java). This is a replacement for JavaPlugin (as [SpigotPlugin](https://github.com/Hyfe-JavaDebug/simple-spigot/blob/master/src/main/java/me/hyfe/simplespigot/plugin/SpigotPlugin.java) extends JavaPlugin). You should not receive any errors when you switch, it simply [adds some extra utilities](https://github.com/Hyfe-JavaDebug/simple-spigot/wiki/SpigotPlugin-Expanded:-All-Methods) and is used in some pieces of code.

> Here's an example using SpigotPlugin:
```java
package dev.titanlabs.punishment;

import me.hyfe.simplespigot.plugin.SpigotPlugin;

public final class PunishmentPlugin extends SpigotPlugin {

    @Override
    public void onEnable() {
        
    }

    @Override
    public void onDisable() {
        
    }
}
``` 