Using the CM Platform SDK [SettingsManager](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html) class, you can change a subset of system settings, as well as perform system actions.

## Using SettingsManager


In your application, retrieve an instance of [SettingsManager](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html) as shown below:

```java
SettingsManager settingsManager = SettingsManager.getInstance(this);
```

Using this SettingsManager instance, you can call the supported methods like so:

```java
settingsManager.setAirplaneModeEnabled(true);
```

## Network Settings

To use these network APIs from `SettingsManager`, your application must first declare the [modify network settings permission](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#MODIFY_NETWORK_SETTINGS_PERMISSION) in AndroidManifest.xml:

```xml
<uses-permission android:name="cyanogenmod.permission.MODIFY_NETWORK_SETTINGS" />
```

The supported methods currently are:

* [setAirplaneModeEnabled(boolean enabled)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#setAirplaneModeEnabled(boolean))
* [setMobileDataEnabled(boolean enabled)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#setAirplaneModeEnabled(boolean))

## Sound Settings

To use these sound APIs from `SettingsManager`, your application must first declare the [modify sound settings permission](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#MODIFY_SOUND_SETTINGS_PERMISSION) in AndroidManifest.xml:

```xml
<uses-permission android:name="cyanogenmod.permission.MODIFY_SOUND_SETTINGS" />
```

The supported methods currently are:

* [setZenMode(boolean enabled)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#setZenMode(int))

Settings the zen mode controls whether users would like to be interrupted by vibrations or sounds by messages, applications that publish notifications, or calls. Currently, whatever setting is selected will apply indefinitely, until the user or an application changes the setting.

This is essentially the same as selecting one of the three buttons in the system volume dialog. The valid values are:

* [ZEN_MODE_IMPORTANT_INTERRUPTIONS](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#ZEN_MODE_IMPORTANT_INTERRUPTIONS) - The user will only be interrupted by notifications they have designated as important.
* [ZEN_MODE_NO_INTERRUPTIONS](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#ZEN_MODE_NO_INTERRUPTIONS) - The user will only not be interrupted by any notifications or calls.
* [ZEN_MODE_OFF](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#ZEN_MODE_OFF) - The user will be interrupted according to their normal settings. This is the normal operation of the device.

## Device Shutdown Actions

Note: This is a system or signature only permission and cannot be used by third party applications.

To use these actions from `SettingsManager`, your application must first declare the [reboot permission](http://developer.android.com/reference/android/Manifest.permission.html#REBOOT) in AndroidManifest.xml:

```xml
<uses-permission android:name="android.permission.REBOOT" />
```

The supported methods currently are:

* [rebootDevice()](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#rebootDevice())
* [shutdownDevice()](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#shutdownDevice())