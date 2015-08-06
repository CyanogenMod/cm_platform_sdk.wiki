Using the CM Platform SDK [SettingsManager](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html) class, you can change a subset of system settings, as well as perform system actions.

## Network Settings

To use the APIs from SettingsManager, your application must first declare the [modify network settings permission](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#MODIFY_NETWORK_SETTINGS_PERMISSION) in AndroidManifest.xml:

```xml
<uses-permission android:name="cyanogenmod.permission.MODIFY_NETWORK_SETTINGS" />
```

In your application, retrieve an instance of [SettingsManager](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html) as shown below:

```java
settingsManager = SettingsManager.getInstance(this);
```

Using this SettingsManager instance, you can call the supported network methods like so:

```java
settingsManager.setAirplaneModeEnabled(true);
```

The supported methods currently are:

* [setAirplaneModeEnabled(boolean enabled)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html#setAirplaneModeEnabled(boolean))
* [setMobileDataEnabled(boolean enabled)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/SettingsManager.html##setAirplaneModeEnabled(boolean))