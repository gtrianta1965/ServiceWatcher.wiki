# Command line options

_**`-conf `**_ 
-conf \<configuration path>


Loads the configuration file from the command line.

***
_**`-encrypt `**_ 

If a configuration file has been loaded with the -conf command , the -encrypt obfuscates the selected file.Otherwise the default file is selected, as a result the -ecrypt obfuscates this file.

***
_**`-nogui`**_

If `-nogui` exists then Service Watcher starts in command line mode. If there is no `-autorefresh <interval>` then it runs for one time and exits.

***
_**`-autorefresh <interval>`**_    (default = 1, in minutes)

If `-nogui` doesn't exist then it adds the interval to the drop down list of refresh rates and starts auto refresh with that specified custom interval. If it exists then the program starts with the auto refresh rate that it is specified if no interval specified then uses default.

***
