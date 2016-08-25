The Sal server can embed a script in your plugin that gets sent to clients on checkin, and will be run during postflight (as of Sal 2.5.0). The information sent back to the server can either be refreshed every time the client checks in, or if can be stored up to the retention limit (``historical data``).

# Deploying the script

Simply create a directory called ``scripts`` inside your plugin and put files with a proper shebang in there. Anything in this directory will be sent to the client when the plugin is activated on next checkin.

# Saving your information

The script should write out your information locally to ``/usr/local/sal/plugin_results.plist``. The plist should look like the below - it is the plugin author's responsibility to ensure the correct format is preserved by their script, and appended to any other plugin's data. The plugin's name should be set by a string value associated with the ``plugin`` key, a ``historical`` boolean can be enabled (or leave it out for it to default to False) and data should be a dictionary containing keys and values to be stored - all of the values for which should be strings. Anything that is sent that is not a string will be attempted to be cast to a string, or it will be discarded/ignored by the server.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<array>
	<dict>
		<key>plugin</key>
		<string>MunkiInfo</string>
		<key>historical</key>
		<false/>
		<key>data</key>
		<dict>
			<key>SoftwareRepoURL</key>
			<string>http://munki</string>
			<key>ClientIdentifier</key>
			<string>some_identifier</string>
			...
		</dict>
	</dict>
</array>
</plist>
```

As previously mentioned, of the two types of data storage, the default is you want the most recent snapshot and discard anything older once safely updated. By marking your data as historical, it will be stored in the database until the retention limit configured in ``Settings`` is reached (by default 180 days).

# Accessing Plugin Script Information from a Plugin
Plugins are passed a queryset of `Machines` in the arguments to the `widget_content` method. The results of the plugin scripts are included in the report attribute of individual `Machines` as a plist string.

Within the `report`, a key for `Plugin_Results` should contain a list of plugin dicts, as per the above section. How these results should be counted or processed depends on the plugin.

For example, from a plugin reporting on whether a configuration profile is used to configure Munki:

```
# Only the process for getting the plugin results is shown...
import plistlib
from xml.parsers.expat import ExpatError
# other imports ...

class MunkiProfile(IPlugin):

    def widget_content(self, page, machines=None, theid=None):
        # ...
        results = get_plugin_results(machines)
        # Do something with the results...
        # In this example, the plugin data has a single key, "UsesProfile",
        # which is either True or False. Most plugins probably have more than
        # one data key.
        values = [result["UsesProfile"] for result in results]
        uses_profile = values.count(True)
        does_not_use_profile = values.count(False)
        unknown = machines.count() - (uses_profile + does_not_use_profile)
        # Etc

        # Get the template, build the context object, return a rendered template, etc...

    def get_plugin_results_unwrapped_demo_version(machines):
        """This is the unwrapped, easier to read version of the get_plugin_results method."""
        # Replace "MunkiProfile" in the dictionary access below to filter
        # for just the plugin in question.
        plugin_results = []
        for machine in machines:
            for result in get_report(machine).get("Plugin_Results", []):
                if result.get("plugin") == "MunkiProfile":
                    plugin_results.append(result["data"])

        return plugin_results


    def get_plugin_results(machines):
        # Replace "MunkiProfile" in the dictionary access below to filter
        # for just the plugin in question
        plugin_results = [result["data"] for machine in machines
                          for result in get_report(machine).get("Plugin_Results", [])
                          if result.get("plugin") == "MunkiProfile"]

        return plugin_results

    def get_report(machine):
        try:
            report = plistlib.readPlistFromString(return machine.report.encode("utf-8"))
        except ExpatError:
            report = {}

        return report

    # ... more class methods

```