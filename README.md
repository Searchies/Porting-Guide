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

## Option 1 - Complete Port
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
```java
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

From here you can reload your Gradle project and run runClient which should then show you every 
error you need to fix. 

Go to **Useful Tools** to find out more about how to fix those errors.

## Option 2 - Multiversioning

## Useful Tools
This is a list of tools you can use to convert your code from old versions to new versions <br> <br>
gradle.properties - https://fabricmc.net/develop/ <br>
Show Minecraft code changes - https://mcsrc.dev/2/diff/1.21.11/26.4/ <br>
Docs for difference in Minecraft code https://docs.neoforged.net/primer/docs/ <br>

Fabric version changes - https://fabricmc.net/blog/ <br>
Fabric API Events - https://stonecutter.kikugie.dev/wiki/v2/guides/tools/fabric-events

