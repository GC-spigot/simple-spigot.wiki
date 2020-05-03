# Storage - Serialization and Deserialization

By now, you should have a storage class for some kind of object used to hold data that you want to save to a file such as a User.

Simply put, the purpose of the serializer and deserializer is to specify how the object is going to be converted into JSON to save to a file and how it will be converted back from the file into an object.

## Serialization

To get started, you're going to want to create a return in your serializer as such with a lambda body:
```java
@Override
public Serializer<User> serializer() {
    return ((user, json, gson) -> {
        return json;
    });
}
```
Now we're going to want to insert data into the JsonObject (called json). This is what is going going to be converted to be saved into a JSON file. You can add simple values into the json using `json.addProperty(propertyName, value)` as shown in an example here:
```java
@Override
public Serializer<User> serializer() {
    return ((user, json, gson) -> {
        json.addProperty("uuid", FastUUID.toString(user.getUuid()));
        json.addProperty("kills", user.getKills());
        return json;
    });
}
```
If you're trying to save a map or slightly more complex data, you can use gson.toJson (provided from the lambda) to convert this to a string. Here's an example of that:
```java
@Override
public Serializer<User> serializer() {
    return (user, json, gson) -> {
        json.addProperty("uuid", user.getUuid().toString());
        json.addProperty("kills", user.getKills());
        json.addProperty("options", gson.toJson(user.getSerializableOptions())); // This method returns a map of <String, String>
        return json;
    };
}
```

## Deserialization

The deserializer method is expected to return the object in the generic type of the class (e.g User). You'll want to create a body as shown here:
```java
@Override
public Deserializer<User> deserializer() {
    return (json, gson) -> {
        return new YourObject();
    };
}
```
Now all you need to do is extract the values from the JsonObject called json and put them into the new user object. How you handle the data insertion is however you choose, but here's an example:
```java
public Deserializer<User> deserializer() {
    return (json, gson) -> {
        UUID uuid = FastUUID.parse(json.get("uuid").getAsString());
        int kills = json.get("kills").getAsInt();
        return new YourObject(uuid, kills);
    };
}
```