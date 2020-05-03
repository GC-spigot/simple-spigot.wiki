# Storage - Implementing Your Storage

So, by now you should have a storage class with a serializer and a deserializer allowing you to pass in an object and have it saved as well as ask for the object using its identifier. The following will help you to use this, although it's very simple.

# Saving
Simply put, you just want to use the instance of the storage class you should have made (e.g in your main class) and use the `Storage.save(String identifier, <T> object)` method. The identifier is what the file name will be then appended with .json (or used as a value to identify in a MySQL table, etc..). Here's a quick example:

```java
public void unload(User user) {
    this.userStorage.save(FastUUID.toString(user.getUuid()), user);
}
```
This isn't very practical to pass in as a user to something, this is only for example purposes. Note that the identifier has to be passed in as a string so here, we convert the UUID of the user to a string.

# Loading
This is similar to the saving method, but instead, we just use `load(String identifier)` which will return the generic type of the class (e.g User). See this basics example here:
```java
if (!maybeUser.isPresent()) {
    User user = this.userStorage.load(FastUUID.toString(uuid));
    return this.set(uuid, user == null ? new User(uuid) : user);
}
return maybeUser.get();
```