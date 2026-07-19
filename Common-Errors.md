Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the controller IP address, and that the password matches the one set in the Rain Bird app (on newer firmware this is the PIN created during setup)
- The log usually contains the exact reason - enable debug mode (Homebridge UI → Settings → Log Settings → debug level) and restart for more detail

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the device works in its own manufacturer app first - the plugin can only see what the account sees

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-rainbird/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-rainbird/issues/new/choose) and include your Homebridge log
