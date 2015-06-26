**June 25 2015**
Please note the below instructions will change. The sdk jar file below targets specific API versions from the framework.

To retrieve the API level of the framework on your CM device, run

```adb shell getprop ro.cm.build.version.plat.sdk```

1. Download and install Android Studio
2. Download the Cyanogen Platform SDK jar here: 

https://github.com/CyanogenMod/android_prebuilts_cmsdk/tree/master/current

3. Include the jar as a library in your project

**Setting up a device**

1.  Locate your phone on and [download a nightly build from the CM download site.](http://download.cyanogenmod.org/?type=nightly). You'll want a CM12.1 nightly build from May 20th or later.

2. On your device's page, follow the installation instructions to flash the ROM downloaded in step 1 to your device ([example](http://wiki.cyanogenmod.org/w/Install_CM_for_bacon))

_Please note that not all devices currently support CM12.1_