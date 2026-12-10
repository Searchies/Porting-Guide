# Porting-Guide
There are 2 ways you can port your mod to a different Minecraft version.
1. Completely change the codebase to only work for the changed Minecraft version.
2. Multiversion your mod using Stonecutter.
<br>

Personally I stick with Option 2 so I can make a Modrinth release with a bunch of different versions, however Option 1 is much easier if your mod is purely for Apostasy.

## Global Settings
Some things in the porting process are used in both options, so you'll need to follow these steps no matter which 
option you choose.

### Switch from Yarn to Mojang Mappings
- If you are still using Yarn (for some reason???) then follow this guide to migrate to Mojang
  Mappings - https://wiki.fabricmc.net/tutorial:migratemappings since 26.X+ all uses MojMaps

Starting with 26.1, Minecraft now requires Java 25+ so you'll need to first change that in your IntelliJ settings
### Change IntelliJ settings
- Go to File → Settings → Build, Execution and Deployment → Build Tools → Gradle → change Gradle JVM to Java 25
  ![java-gradle.png](images/java-gradle.png)
- Next go to File → Project Structure → under SDK: select Java 25 
  ![java-project-sdk.png](images/java-project-sdk.png)
<br>

Now that we have Java 25, we'll also need to upgrade our Gradle to the most recent version, to work with our new 
version of Loom too.
### Upgrade Gradle version
- In your current project delete the gradle-wrapper.jar and gradle-wrapper.properties files and replace it with the 
  [new versions](https://github.com/FabricMC/fabric-example-mod/tree/26.3/gradle/wrapper).

This is the end of the Global Settings, now go to your Option to carry on the steps of porting

# Option 1 - Complete Port
This is the process of completely porting your mod to the newest version.
### Change build.gradle
- Change your loom from -remap to the official loom
```java
plugins {
    //id 'net.fabricmc.fabric-loom-remap' version "${loom_version}"
    id 'net.fabricmc.fabric-loom' version "${loom_version}"
    id 'maven-publish'
}
```
- Because of this, you need to remove the "mappings" you need to change any <br>
modImplementation, modApi : implementation, api etc
```java
dependencies {
  minecraft "com.mojang:minecraft:${project.minecraft_version}"
  //mappings loom.officialMojangMappings()
  //modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"
  implementation "net.fabricmc:fabric-loader:${project.loader_version}" 
  //modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_api_version}"
  implementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_api_version}"
}
```
### Change gradle.properties
- I would recommend to check out the [develop](https://fabricmc.net/develop/) site on FabricMC as it'll just tell you 
  exactly what to put. Right now for 26.4 this is the gradle.properties to use.
```properties
minecraft_version=26.4
loader_version=0.20.1
loom_version=1.19-SNAPSHOT

# Fabric API
fabric_api_version=0.169.3+26.4
```
### Change fabric.mod.json
- Change the minecraft version to 26.4 by changing  "minecraft".
```json
"depends": {
  "fabricloader": ">=0.19.5",
//  "minecraft": "~1.21.11",
  "minecraft": "~26.4",
  "java": ">=21",
  "fabric-api": "*"
}
```

From here you can reload your Gradle project, switch to your version and runClient which should  show you every error you need to fix.

Go to **Useful Tools** to find out more about how to fix those errors.

# Option 2 - Multiversioning
This is the process of multiversioning your mod to the newest version.
### Create versions/
The versions/ folder will contain all of the versions you are multiversioning your mod for and a custom gradle.properties. The folder will need to be created in  your root folder and look something like this:
```
versions/
 1.21.11/
  gradle.properties
 26.1/
  gradle.properties
 26.2/
  gradle.properties
 26.3/
  gradle.properties
 26.4/
  gradle.properties
```
### Modify gradle.properties
Inside of each gradle.properties you'll need to specify the Minecraft Version, Fabric Loader version and Fabric API version which you can find [here](https://fabricmc.net/develop/).
This is an example for 26.4:
```properties
# Fabric Properties
minecraft_version=26.4
loader_version=0.20.1

# Dependencies
fabric_api_version=0.169.3+26.4
```

Now you can go to your global gradle.properties in your root folder and remove those fields and replace the loom 
version with the stonecutter one. Here's an [example](https://github.com/Searchies/Haze/blob/master/gradle.properties) of a global gradle.properties:
```properties
# Done to increase the memory available to gradle.
org.gradle.jvmargs=-Xmx1G
org.gradle.parallel=true

# intellij issue
org.gradle.configuration-cache=false

#minecraft_version=1.21.11
#loader_version=0.19.5
#loom_version=1.19-SNAPSHOT
loomx.loom_version=1.19-SNAPSHOT

# Mod Properties
#version=1.0.4+1.21.11
version=1.0.4
group=net.searchies.haze

# Dependencies
#fabric_api_version=0.141.6+1.21.11

```

### Add to settings.gradle
```java
pluginManagement {
    repositories {
        ... // default settings
        maven {
            url = "https://maven.kikugie.dev/releases"
            name = "KikuGie Releases"
        }
    }
}

plugins {
    id("dev.kikugie.stonecutter").version "0.9.8"
    id("dev.kikugie.loom-back-compat") version "0.3"
}

stonecutter {
    kotlinController = false
    centralScript = "build.gradle"
            
    create(rootProject) {
        // Put whichever versions you want
        versions '1.21.11', '26.1', '26.2', '26.3', '26.4'
    }
}
```

### Make stonecutter.gradle
In your root folder make a stonecutter.gradle file and paste in the following code
```java
plugins {
    id "dev.kikugie.stonecutter"
}

stonecutter.active "1.21.11"
```

### Modify build.gradle
Replace loom with Stonecutter one.
```java
plugins {
    //id 'net.fabricmc.fabric-loom-remap' version "${loom_version}"
    id("dev.kikugie.loom-back-compat")
    id 'maven-publish'
}
```
Replace dependencies using property().
```java
dependencies {
    //minecraft "com.mojang:minecraft:${project.minecraft_version}"
    //mappings loom.officialMojangMappings()
    //modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"
    minecraft "com.mojang:minecraft:${property('minecraft_version') as String}"
    loomx.applyMojangMappings()
    modImplementation "net.fabricmc:fabric-loader:${property('loader_version') as String}"
    
    //modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_api_version}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${property('fabric_api_version') as String}"
}
```
Specify Minecraft version using Stonecutter options.
```java
processResources {
    def version = project.version
    inputs.property "version", version
    
    filesMatching("fabric.mod.json") {
        //expand "version": version
        expand "version": version,
        "minecraft_version": "${sc.current.version as String}"
    }
}
```
Set base Minecraft version.
```java
base {
    // Replace 'haze' with Mod ID
    archivesName.set("haze+${property('minecraft_version') as String}")
}
```

### Modify fabric.mod.json
Replace your minecraft version with the minecraft_version variable
```json
...
"depends": {
  "fabricloader": ">=0.19.5",
  //"minecraft": "~1.21.11",
  "minecraft": "~${minecraft_version}",
  "java": ">=21",
  "fabric-api": "*"
}
```

From here you can reload your Gradle project, switch to your version and runClient which should  show you every error you need to fix.

Go to **Useful Tools** to find out more about how to fix those errors.

# Useful Tools
This is a list of tools you can use to convert your code from old versions to new versions <br> <br>
gradle.properties - https://fabricmc.net/develop/ <br>
Show Minecraft code changes - https://mcsrc.dev/2/diff/1.21.11/26.4/ <br>
Docs for difference in Minecraft code https://docs.neoforged.net/primer/docs/ <br>
Stonecutter guide - https://stonecutter.kikugie.dev/wiki/v2/guides/

Fabric version changes - https://fabricmc.net/blog/ <br>
Fabric API Events - https://stonecutter.kikugie.dev/wiki/v2/guides/tools/fabric-events

If you need any references for starting out in multiversioning, one of my simpler mods 
[Haze](https://github.com/Searchies/Haze/commit/eb76c7036e535b61f910848dc718cee5fd95b6e5) would be the perfect thing to 
look at. [Bauen](https://github.com/Searchies/Bauen/commit/bef55a921e9c79d2b1732897b1bba79935254933) is also a good reference since I had to replace a lot of code for the newer versions.

## Helpful Tips

### How do I switch versions?
I would recommend highly to install the 'Stonecutter Dev' IntelliJ plugin and you'll be able to change versions using 
the option at the top left. 
![img.png](images/switch-version.png)
Be patient as it doesn't switch versions instantly, because gradle needs to do it's thing.

### How does datagen work?
First delete the generated folder in your main src/main folder, otherwise it'll use that same datagen for all versions. 

Then click on your gradle, go to your version and runDatagen for it. 

![img.png](images/runDatagen.png)

Once done it'll appear inside of your versions/{version}/src/main/generated folder.

![img.png](images/generated.png)

### How do I use the Stonecutter syntax?
I would first recommend to check out the [Stonecutter Guide](https://stonecutter.kikugie.dev/wiki/v2/guides/). It is 
fairly simple, the only thing you'll need to learn is how to use **//?** properly.