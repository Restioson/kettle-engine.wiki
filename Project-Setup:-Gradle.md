To include this repository, you need use [jitpack](https://jitpack.io). 

## Example

Here is an example `build.gradle`:

```gradle
apply plugin: 'java'
apply plugin: 'kotlin'
apply plugin: 'com.github.johnrengelman.shadow'

group 'YOUR_GROUP' // Replace with your package/group
version 'YOUR_VERSION' // Replace with your version

sourceCompatibility = 1.8
sourceSets.main.java.srcDirs = [ "src/kotlin/" ] // Sample source directory

buildscript {
    ext.kotlin_version = '1.1.2-4' // Version of kotlin that Kettle uses

    repositories {
        mavenCentral()
        jcenter()
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"

        // Required to shadow your Content Package
        classpath 'com.github.jengelman.gradle.plugins:shadow:2.0.0' 
        
    }
}

repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compile "org.jetbrains.kotlin:kotlin-stdlib-jre8:$kotlin_version"

    // SNAPSHOT builds latest commit; replace with a
    // release tag for stability
    compile 'com.github.restioson:kettle-engine:master-SNAPSHOT' 
}
```

Make sure that when running the jar, run the `xxxx-all.jar`, not just `xxxx.jar`.

## Using A Custom Launcher

If you need to use a custom launcher (the default is `DesktopLauncher`), you can include these dependencies (instead of `com.github.restioson:kettle-engine:master-SNAPSHOT`):

```gradle
com.github.restioson:kettle-engine:master-SNAPSHOT