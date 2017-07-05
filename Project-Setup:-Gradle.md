To include this repository, you need use [jitpack](https://jitpack.io). 

## Example

Here is an example `build.gradle`:

```gradle
apply plugin: 'java'
apply plugin: 'kotlin'
apply plugin: 'idea'
apply plugin: 'com.github.johnrengelman.shadow'

group 'GROUP'
version 'VERSION'

sourceCompatibility = 1.8
sourceSets.main.java.srcDirs = [ 'src/kotlin/' ]

buildscript {
    ext.kotlin_version = '1.1.3-2'

    repositories {
        mavenCentral()
        jcenter()
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        classpath 'com.github.jengelman.gradle.plugins:shadow:2.0.0'
    }
}

repositories {
    mavenCentral()
    maven { url 'http://jitpack.io' }
}

dependencies {
    compile "org.jetbrains.kotlin:kotlin-stdlib-jre8:$kotlin_version"
    compile 'com.github.restioson:kettle-engine:development-SNAPSHOT'
}

```


## Building

To build, you can use the `build` Gradle command.
Make sure that when running the jar, run the `xxxx-all.jar`, not just `xxxx.jar`. This is the shadowed version.

## Using A Custom Launcher

If you need to use a custom launcher (the default is `DesktopLauncher`), you must apply the `application` plugin, and set `mainClassName` to your custom launcher.