## Overview

Send Mail is an automated configurable feature where if it is configured in the properties file, it sends e-mails to specified recipients based on a specific configuration. This feature uses Apache Velocity Engine an html templating framework where you can customize and make your own html template based on variables exposed to you from Service Watcher.

## Template
### The following are exposed to the template.
#### From the properties file
|          Property             |         Velocity Ref           |
| ----------------------------- | ------------------------------ |
| Configuration File Name       | $configFileName                |
| Production Boolean            | $isProduction                  |
| Log is enabled                | $isLogEnabled                  |
| Send Mail On Success          | $smtpSendEmailOnSuccess        |
| Send Mail Interval            | $smtpSendActivityEmailInterval |
| Service Watcher Threads       | $concurrentThreads             |
| HTTP Timeout                  | $httpResponseTimeout           |
| LDAP Timeout                  | $ldapResponseTimeout           |
| Socket Die Interval           | $socketDieInterval             |
| (*) Auto Refresh Intervals    | $autoRefreshIntervals          |

#### From CMD/TERMINAL Arguments
|          Property             |         Velocity Ref           |
| ----------------------------- | ------------------------------ |
| Configuration File Name       | $cmdConfigFileName             |
| Encryption Enabled            | $encrypt                       |
| Is GUI Enabled                | $isNoGUI                       |
| Auto Refresh Interval         | $cmdAutoRefreshTime            |

_**NOTE:(*)**_ Auto refresh intervals is a vector so it has to be dealt as a vector inside the template like so:

```
#foreach ($interval in $autoRefreshIntervals)
    <p>$interval</p>
#end
```