Sal's client scripts are configured using macOS' standard preferences system under the `com.github.salopensource.sal` domain. This means that preferences can be set via:

* A profile
* MCX (not recommended for operating systems greater than 10.7)
* in `/Library/Preferences/com.github.salopensource.sal`
The following options are available to set for the client side scripts.

* `ServerURL`: The URL of your Sal server (required)
* `key`: The machine group's key (required if you wish to use basic authentication)
* `BasicAuth`: Whether to use basic authentication on your server. You should have a very good reason to disable this (Boolean, defaults to `true`)
* `SyncScripts`: By default the Sal client will download the scripts it needs to run for your plugins from the server. See [External Scripts](#external-scripts) for more information. (Boolean, defaults to `true`)
* `SkipFacts`: It is possible to not upload all the data produced by Facter. You may have facts that are duplicates of other information Sal collects, or you don't wish to upload them for security reasons. (Array)
* `GetGrains`: Collect Salt grains and upload them to Sal. (Boolean, defaults to `false`)
* `GetOhai`: Collect Ohai attributes and upload them to Sal. (Boolean, defaults to `false`)
* `CACert`: Path to sal self-signed certificate. Curl on 10.13 requires this. (String)
 

## External Scripts

If you have a large fleet, you may wish to distribute the Sal's external scripts (the ones downloaded from the server during the preflight phase) via another mechanism (Munki is a good option!). You can build a package containing these scripts using the [sal-pkg-generator script](https://github.com/salopensource/sal-pkg-generator). You should run this on a machine that is already configured as a Sal client, as the script will use that machine's preferences to communicate with the server.
