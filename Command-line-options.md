<div align="center">

# Command line options

</div>

_**`-conf `**_ 
-conf:\<configuration path>


Loads the configuration file from the command line. If more than one file.properties needs to be loaded -conf command can be repeated. Every time -conf:file.properties is added the context of the file is merged with the others and loaded. In the above occasion the static parameters are determined by the first loaded property file.  

#### Example (Windows):
`sw -conf:c:\config\uat-config.properties`
#### Example (linux):
`./sw.sh -conf:/home/config/uat-config.properties`

***
_**`-encrypt `**_ 

If a configuration file has been loaded with the -conf command , the -encrypt obfuscates the selected file.Otherwise the default file is selected, as a result the -ecrypt obfuscates this file.

***
_**`-debug `**_ 

Presents the bug messages from the logger on the command line prompt.

***
_**`-help `**_

Presents all the available command line commands with a small description for each one of them.

***
_**`-nogui`**_

If `-nogui` exists then Service Watcher starts in command line mode. If there is no `-autorefresh <interval>` then it runs for one time and exits.

***
_**`-autorefresh:<interval>`**_    (default = 1, in minutes)

If `-nogui` doesn't exist then it adds the interval to the drop down list of refresh rates and starts auto refresh with that specified custom interval. If it exists then the program starts with the auto refresh rate that it is specified if no interval specified then uses default.

***
_**`-version `**_

Presents the current version of the Service Watcher.

***