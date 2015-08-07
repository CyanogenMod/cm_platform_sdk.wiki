## Setting up for development

### 1. Download and install Android Studio

Find the Android Studio download for your OS [here](http://developer.android.com/tools/studio/index.html)

### 2. Figure out what API level your device supports

To retrieve the API level of the framework on your CM device, run

```adb shell getprop ro.cm.build.version.plat.sdk```

### 3. Set up the Android studio project to pull in the sdk jar

Within `build.gradle` make sure your `repositories` list sonatype OSS repos

```
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/snapshots/"
    }
}
```

To target the current release (for retail devices), set your `dependency` for `1.0-SNAPSHOT`

```
dependencies {
    compile 'org.cyanogenmod:platform.sdk:1.0-SNAPSHOT'
}
```

Likewise, you can target the `future` or `development` branch by setting your `dependencies` for `2.0-SNAPSHOT`

```
dependencies {
    compile 'org.cyanogenmod:platform.sdk:2.0-SNAPSHOT'
}
```

## Setting up a device

1.  Locate your phone on and [download a nightly build from the CM download site.](http://download.cyanogenmod.org/?type=nightly). You'll want a CM12.1 nightly build from May 20th or later.

2. On your device's page, follow the installation instructions to flash the ROM downloaded in step 1 to your device ([example](http://wiki.cyanogenmod.org/w/Install_CM_for_bacon))

_Please note that not all devices currently support CM12.1_