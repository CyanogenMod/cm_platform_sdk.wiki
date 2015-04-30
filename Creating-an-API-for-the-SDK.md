# **Contributing**

## **Setting up to Contribute**

Once you've completed a full build for your device, start a branch under `vendor/cmsdk/` via
  
   `repo start local-dev-branch vendor/cmsdk`

This `local-dev-branch` will be your source control via git, you can stash, add, commit, rebase locally prior to uploading your changes.

Reference [the CyanogenMod wiki's build guides](http://wiki.cyanogenmod.org/w/Build_Guides?setlang=en) for your device for a brief introduction to how to set up your build environment.

Reference [the CyanogenMod gerrit guide](http://wiki.cyanogenmod.org/w/Doc:_using_gerrit) for a brief introduction on setting up your gerrit account, and an overview of retrieving or submitting changes up for review.

## **Contribution Guidelines**

Prior to contributing, reference the links below for an introduction on best practices.

* [Code Style](https://source.android.com/source/code-style.html)
* [Life of a Patch] (https://source.android.com/source/life-of-a-patch.html)
* [Viewing Changes](http://review.cyanogenmod.org/#/dashboard/self)
* [[Integration Testing]]

## **Understanding the structure**

The CMSDK is built from the core binder service and manager relationship within Android.

Android's [ServiceManager](https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/os/ServiceManager.java) acts as a informational director and index of every core binder service within the OS. The internal map of services can be used to retrieve IBinder reference of a system service which was kicked off during the init of [SystemServer](https://android.googlesource.com/platform/frameworks/base/+/d3ce6f50c114f58a3f50e44764e9b315ac41f637/services/java/com/android/server/SystemServer.java).

What's beneficial of Android's ServiceManager implementation, which itself was a consequence of avoiding the [64k dex limit](https://github.com/android/platform_frameworks_base/blob/master/Android.mk#L30), is that you have the ability to start services external to the core framework jar. This is accomplished via reflection in the [SystemServiceManager#startService](https://github.com/android/platform_frameworks_base/blob/master/services/core/java/com/android/server/SystemServiceManager.java#L53).

![Overview](http://android.tgbus.com/Android/UploadFiles_4504/200901/20090107090608821.jpg)

Implementation like the WIFI_SERVICE which extends the base class [SystemService](https://github.com/android/platform_frameworks_base/blob/master/services/core/java/com/android/server/SystemService.java), utilize this service start to publish an internal service back to ServiceManager as Binder Services via [SystemService#publishBinderService](https://github.com/android/platform_frameworks_base/blob/master/services/core/java/com/android/server/SystemService.java#L163).

This allows any 3rd party to retrieve the binder service via [ServiceManager#getService](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/os/ServiceManager.java#L49), and interact with it as they please while the OS handles the system services lifecycle.

The CMSDK follows a similar model to the WIFI_SERVICE, where the external service specific to the org.cyanogenmod.platform jar are started by the system server. These services are overlaid during compile time as a [string-array resource](http://review.cyanogenmod.org/#/c/96271/).

For further details on Android's IPC framework, see [this wonderful presentation by Jim Huang](http://www.slideshare.net/jserv/android-ipc-mechanism)