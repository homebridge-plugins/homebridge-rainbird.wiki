⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "RainBird",
   "devices": [
      {
         "ipaddress": "192.168.1.100",
         "password": "your-controller-password"
      }
   ],
   "platform": "RainBird"
}
```

- ⚠️ The `"platform": "RainBird"` line **must not** be changed
- The plugin talks to your Rain Bird controller locally. The password is the one set during controller setup in the Rain Bird app (on newer firmware this is the PIN you were asked to create).

## Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `refreshRate` | `number` | - | Indicates the number of seconds between refreshes of the Rainbird Client. |
| `pushRate` | `number` | - | Indicates the number of seconds to wait for further changes before sending a command to the Rainbird Client. |
| `logging` | `string` | `default` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard, and also shows debug messages when Homebridge's own debug mode is on. |
| `allowInvalidCharacters` | `boolean` | - | If true, invalid characters will be allowed in the device name. |
| `enableMatter` | `boolean` | `true` | Enable Homebridge Matter support. When enabled and Matter is available on your Homebridge instance, RainBird devices will be registered as Matter accessories. |
| `preferMatter` | `boolean` | `true` | When Matter is available, prioritize Matter over HAP (HomeKit Accessory Protocol). Disable this to always use HAP regardless of Matter availability. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `configDeviceName` | `string` | - | Device Name |
| `ipaddress` | `string` | - | The device's Static IP address. Recommended to set this device's IP with a Static IP. |
| `password` | `string` | - | Password |
| `external` | `boolean` | - | This will make all device under this acessory be displayed as an external accesory and will not be added to cache or be added with child bridge of this plugin. Each device will have to be added seperately. |
| `showRainSensor` | `boolean` | - | Show Rain Sensor (as Leak Sensor) |
| `showValveSensor` | `boolean` | - | If enabled, whichever zone runs the contact sensors will go off as detected so you know that it is running. |
| `showProgramASwitch` | `boolean` | - | Show Program A Switch |
| `showProgramBSwitch` | `boolean` | - | Show Program B Switch |
| `showProgramCSwitch` | `boolean` | - | Show Program C Switch |
| `showProgramDSwitch` | `boolean` | - | Show Program D Switch (not supported by all models) |
| `showStopIrrigationSwitch` | `boolean` | - | Show Stop Irrigation Switch |
| `showZoneValve` | `boolean` | - | Show Zones as Valve Accessories |
| `includeZones` | `string` | - | comma seperated list of zone numbers to create valve accessories for (leave blank for all) |
| `showDelayIrrigationSwitch` | `boolean` | - | Show Delay Irrigation Switch |
| `showTestZoneSwitch` | `boolean` | - | Show a switch for each zone to trigger a brief zone test |
| `irrigationDelay` | `number` | - | Irrigation Delay (days) |
| `minValueRemainingDuration` | `number` | - | Min Value for Ramaining Duration |
| `maxValueRemainingDuration` | `number` | - | Max Value for Ramaining Duration |
| `syncTime` | `boolean` | `false` | Useful for automatically changing the controller's time when Daylight Savings starts/ends or fixing the time if the controller's internal clock runs fast or slow |
| `showRequestResponse` | `boolean` | - | Show RainBird requests and responses in the log |
| `firmware` | `string` | - | Firmware Override |
| `refreshRate` | `number` | - | Indicates the number of seconds between refreshes of the Rainbird Client. |
| `pushRate` | `number` | - | Indicates the number of seconds to wait for further changes before sending a command to the Rainbird Client. |
| `hide_device` | `boolean` | - | DO NOT USE, UNLESS YOU WANT TO DELETE THIS DEVICE FROM CACHE. |
| `logging` | `string` | `` | Overrides the plugin logging level for this device only. None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard. |
