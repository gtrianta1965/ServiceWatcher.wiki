## Overview

Send Mail is an automated configurable feature where if it is configured in the properties file, it sends e-mails to specified recipients based on a specific configuration. This feature uses Apache Velocity Engine an html templating framework where you can customize and make your own html template based on variables exposed to you from Service Watcher.

## Template
### The following are exposed to the template.
#### From Each Service (exposed as $logs)
|          Property             |         String Value (n)                    |
| ----------------------------- | ------------------------------------------- |
| Service Description           | "description"                               |
| URL                           | "url"                                       |
| Type                          | "type"                                      |
| Group                         | "group"                                     |
| Username                      | "username"                                  |
| Retries                       | "retries"                                   |
| Actual Retries                | "actual_retries"                            |
| Error                         | "error"                                     |
| Status                        | "status"                                    |
| Search String                 | "search_string"                             |
| Context                       | "context"                                   |
| Query                         | "query"                                     |
| Command                       | "command"                                   |

**Example**: Print all services description and status.
```
#foreach ($log in $logs)
    <p>Desc: $log["description"] Status: $log["status"]</p>
#end
```
#### From the properties file
|          Property             |         Velocity Ref                        |
| ----------------------------- | ------------------------------------------- |
| Configuration File Name       | $configuration.getConfigFile()              |
| Production Boolean            | $configuration.isProduction()               |
| Log is enabled                | $configuration.isLogEnabled()               |
| Send Mail On Success          | $configuration.getSmtpSendEmailOnSuccess()  |
| SMTP Host                     | $configuration.getSmtpHost()                |
| SMTP Port                     | $configuration.getSmtpPort()                |
| SMTP Username                 | $configuration.getSmtpUsername()            |
| Service Watcher Threads       | $configuration.getConcurrentThreads()       |
| HTTP Timeout                  | $configuration.getHttpResponseTimeout()     |
| LDAP Timeout                  | $configuration.getLdapResponseTimeout()     |
| Socket Die Interval           | $configuration.getSocketDieInterval()       |
| (*) Auto Refresh Intervals    | $configuration.getAutoRefreshIntervals()    |

#### From CMD/TERMINAL Arguments
|          Property             |         Velocity Ref                                  |
| ----------------------------- | ----------------------------------------------------- |
| Configuration File Name       | $configuration.getCmdArguments().getConfigFile()      |
| Encryption Enabled            | $configuration.getCmdArguments().getEncrypt()         |
| Is GUI Enabled                | $configuration.getCmdArguments().isNoGUI()            |
| Auto Refresh Interval         | $configuration.getCmdArguments().getAutoRefreshTime() |

_**NOTE:(*)**_ Auto refresh intervals is an array so it has to be dealt as an array inside the template like so:

```
#foreach ($interval in $autoRefreshIntervals)
    <p>$interval</p>
#end
```