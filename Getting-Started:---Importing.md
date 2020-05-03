# Getting Started - Importing

To add simple-spigot, simply add the following into your pom.xml or build.gradle depending on the software you use. You can also find examples for other software at [JitPack](https://jitpack.io/#Hyfe-JavaDebug/simple-spigot).

> Adding with Maven:
```xml
<repositories>
    <repository>
	<id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>com.github.Hyfe-JavaDebug</groupId>
        <artifactId>simple-spigot</artifactId>
        <version>1.0.5</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

> Adding with Gradle:
```gradle
allprojects {
    repositories {
        ...
	maven { 
	    name 'jitpack-repo'
	    url 'https://jitpack.io' 
	}
    }
}
dependencies {
    implementation 'com.github.Hyfe-JavaDebug:simple-spigot:1.0.5'
}
```

Additionally, we highly recommend you relocate simple-spigot to prevent conflicts between plugins that use simple-spigot. Here's an example for Gradle:

```gradle
buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath 'com.github.jengelman.gradle.plugins:shadow:5.2.0' // Add the shading plugin to the build script.
    }
}

apply plugin: 'com.github.johnrengelman.shadow' // Add the shading pluin.

shadowJar {
    relocate 'me.hyfe.simplespigot', "your.package.structure.shade.simple-spigot" // Creates a module to build that relocates the library.
}
```

**You can see a full build.gradle example [here](https://zak.pink/2020/05/simple-spigot-build.gradle.txt)**