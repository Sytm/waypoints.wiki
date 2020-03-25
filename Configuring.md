## After v2.7.0

**Never edit `config.base.yml` directly, as on every startup/reload it gets overridden by the plugin with the latest version**

If you have a fresh install it is as simple as editing the `config.yml` to your heart's content and when you are done just reload/restart (preferred) the server.


If you upgraded from an older version and want to configure a newer feature you just need to copy the new config section from the `config.base.yml` to the `config.yml` and edit it. Then just reload/restart (preferred) the server.

***

## Versions up to v2.6.2

Make a backup of your `config.yml` by naming it `config.old.yml` (just an example, just not `config.yml` or `config.base.yml`) then delete the original `config.yml`. Now reload/restart (preferred) the server. Now the plugin should have created a new `config.yml`. Now you have to manually copy over your modifications from your old backup file to the new config file