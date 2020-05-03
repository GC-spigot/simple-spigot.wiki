# Explaining All Added Methods of the SpigotPlugin class

Here we'll explain all the added methods to the [SpigotPlugin](https://github.com/Hyfe-JavaDebug/simple-spigot/blob/master/src/main/java/me/hyfe/simplespigot/plugin/SpigotPlugin.java) class.

```java
public void runAsync(Runnable runnable)
```
Just executes `Bukkit.getScheduler().runTaskAsynchronously(this, runnable);`. A shorter way to run tasks asynchronously (not using completable futures). 
***
```java
public <T> CompletableFuture<T> asyncCallback(Supplier<T> supplier)
```
Performs a callback asynchronously (async run with a result).
***
```java
public void runSync(Runnable runnable)
```
Just executes `Bukkit.getScheduler().runTask(this, runnable);`. A shorter way to run tasks synchronously.
***
```java
public <T> CompletableFuture<T> syncCallback(Supplier<T> supplier)
```
Performs a callback synchronously (sync run with a result).
***
```java
public void registerRegistries(Registry... registries)
```
Allows you to register multiple simple-spigot registries in a clean way.
***
```java
public void registerListeners(Listener... listeners)
```
A much cleaner way to register listeners than default Spigot.
***
```java
public void registerCommands(SimpleCommand... commands)
```
Allows you to register lots of SimpleCommands in a clean way.

The rest of the methods are getters related to other features that simple-spigot has (e.g ConfigStore and CommandBase)