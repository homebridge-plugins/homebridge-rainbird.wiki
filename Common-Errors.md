Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the controller IP address, and that the password matches the one set in the Rain Bird app (on newer firmware this is the PIN created during setup)
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the controller works in the Rain Bird app, then close the app - it can block the plugin from connecting

## Cannot Connect to the Controller

If the log shows **"Failed to connect to RainBird controller at ..."**, the plugin may log some troubleshooting steps after it. In short:

- Give the controller a fixed (reserved) IP address in your router, and check it matches the one in the settings
- Check the LNK WiFi module is working
- Turn off "Band Steering" on your router, and make sure your WiFi is not on channel 13
- Close the Rain Bird app while the plugin is running

See also the **Known Limitations** on the [Home](https://github.com/homebridge-plugins/homebridge-rainbird/wiki) page.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-rainbird/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-rainbird/issues/new/choose) and include your Homebridge log
