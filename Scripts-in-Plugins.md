Sal can send a script that will be run during postflight to the client (as of Sal 2.5.0). The information sent back to the server can either be removed and updated everytime the client checks in, or if can be kept up to the retention limit (``historical data``).

# Deploying the script

Simply create a directory called ``scripts`` in the same directory and create your scripts in there. Anything in this directory will be sent to the client when the plugin is activated.

# Saving your information

You should save your information to ``/usr/local/sal/plugin_results.plist``. The plist should look like the below - it is the plugin author's responsibility to ensure the correct format is preserved by their script. The plugin's name should be stored in the ``plugin`` string, ``historical`` should be a boolean (or missing to default to False) and data should be a dictionary containing keys and values to be stored - all of them should be a string. Anything that is sent that is not a string will be attempted to cast to a string or it will be discarded by the server.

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

As previously mentioned, there are two types of data - that which is temporary - a snapshot. This is the default if you do not specify. The second is by marking your data as historical. This will mean that it will be stored in the database until the user's retention limit is reached (by default 180 days).