We have added support for querying and manipulating alarms within the CyanogenMod DeskClock application from the CM Platform SDK.

See the [CyanogenModAlarmClock](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html) class for documentation about the alarm clock functionality.

## Creating a New Alarm

To create a new alarm, call [createIntent(context)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html#createAlarmIntent(android.content.Context)) to construct an Intent with the [set alarm action](http://developer.android.com/reference/android/provider/AlarmClock.html#ACTION_SET_ALARM). Then, specify the time and other options following the instructions for the extras referenced in the [set alarm action](http://developer.android.com/reference/android/provider/AlarmClock.html#ACTION_SET_ALARM).

```java
Intent intent = CyanogenModAlarmClock.createAlarmIntent(CMAlarmClockTest.this);
intent.putExtra(AlarmClock.EXTRA_HOUR, 13);
intent.putExtra(AlarmClock.EXTRA_MINUTES, 35);
intent.putExtra(AlarmClock.EXTRA_MESSAGE, "Test from third party!");
intent.putExtra(AlarmClock.EXTRA_SKIP_UI, true);
startActivityForResult(intent, 0);
```



