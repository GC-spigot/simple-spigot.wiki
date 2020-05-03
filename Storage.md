# Explaining [Storage](https://github.com/Hyfe-JavaDebug/simple-spigot/blob/master/src/main/java/me/hyfe/simplespigot/storage/storage/Storage.java) in simple-spigot

Simple-spigot's storage is completely JSON based as it is a fast and efficient method of loading. Because of this, it will help a lot if you use used JSON Objects as well as Gson before, however, it's not hard to learn for use here.

To start off, make sure your class extends Storage<Object> where the object is what you want to save. Once you have done this, add the require constructors and methods and you should have a class looking a bit similar to this:

```java
package dev.titanlabs.punishment.storage;

import dev.titanlabs.punishment.objects.User;
import me.hyfe.simplespigot.plugin.SimplePlugin;
import me.hyfe.simplespigot.storage.*;

import java.util.function.Function;

public class UserStorage extends Storage<User> {

    public UserStorage(SimplePlugin plugin, Function<BackendFactory, Backend> backend) {
        super(plugin, backend);
    }

    @Override
    public Serializer<User> serializer() {
        return null;
    }

    @Override
    public Deserializer<User> deserializer() {
        return null;
    }
}
```

In this example, we're using the storage to get and save a User object from a file.

Please follow these other steps to learn more:
1. [Storage - Serialization and Deserialization](https://github.com/Hyfe-JavaDebug/simple-spigot/wiki/Storage:-Serialization-and-Deserialization).
2. [Storage - Implementing Your Storage](https://github.com/Hyfe-JavaDebug/simple-spigot/wiki/Storage:-Implementing-Your-Storage)