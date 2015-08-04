# Profiles

A Profile is a device state which can be created, modified, or activated for a user based off of an environmental trigger. When you tell the system to create a profile, it will be populated within the system settings application's Profile viewer. This hub can both be controlled by the Settings application and by a 3rd party application.

## Creating a Profile

You must specify the UI information, actions, and optional environmental triggers for a Profile utilizing the methods available within the [Profile](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/Profile.html) object. To add your created Profile to the system, invoke a call to [ProfileManager.addProfile()](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/ProfileManager.html#addProfile(cyanogenmod.app.Profile))

## Required Profile contents

A Profile object must contain the following:
* An identifying name, set by [setName()](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/Profile.html#setName(java.lang.String))
* A [Profile.Type](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/Profile.Type.html), set by [setProfileType()](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/Profile.html#setProfileType(int))

## Creating and adding a simple Profile

The snippet below details how to create a [Profile](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/Profile.html) object that overrides the devices ring mode settings to be muted.

```java
// Create a new Profile object with a label
Profile profile = new Profile("My New Profile!");

// We're a toggle!
profile.setProfileType(Type.TOGGLE);

// Now create a RingModeSettings object and make set the mode to MUTE with an override of TRUE
RingModeSettings ringSettings = new RingModeSettings(RingModeSettings.RING_MODE_MUTE, true);
profile.setRingMode(ringSettings);

// Add the Profile to the internal service
ProfileManager.getInstance(this).addProfile(profile);
```

To set the profile to be the primary active profile, you can trigger this by calling [setActiveProfile()](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/ProfileManager.html#setActiveProfile(java.util.UUID)) by passing the UUID of the created Profile object.

```java
UUID profileUuid = profile.getUuid()
ProfileManager.getInstance(this).setActiveProfile(profileUuid);
```

For further details about the capabilities for the Profiles API, see the [javadoc](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/app/Profile.html) for it.