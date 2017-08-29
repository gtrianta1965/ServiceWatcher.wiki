<div align="center">

# Configuration Intro

</div>

Service Watcher reads all the configuration from a property file. The property file contains all the services that Service Watcher will monitor as well as other parameters that are essential for the overall functionality of the program. In the following table you can find all the supported parameters that can be set in the property file.

***
## Static Properties
_**`concurrentThreads`**_    (default = 5)

  Is the number of concurrent service checks that can run at the same time while Service Watcher is running.

***
**`smtpSendMailOnSuccess`**_ (default = false)
  If it is true sends mail for every refresh.If it is false sends mail if at least one test failed. 
***
**`smtpSendActivityEmailInterval`**(default = 200ms)
This checks every 200ms if a mail could be send.
***

_**`httpResponseTimeout`**_    (default = 5000 milliseconds)

  Is the timeout interval for all HTTP requests (in milliseconds), if this interval has passed since the HTTP request has been send the service is marked as failed.

***

_**`ldapResponseTimeout`**_    (default = 5000 milliseconds)

  Is the timeout interval for all LDAP requests (in milliseconds), if this interval has passed since the LDAP request has been send the service is marked as failed.

***

_**`socketDieInterval`**_    (default = 5000 milliseconds)

  Is the timeout interval for all socket binds (in milliseconds), if this interval has passed since the socket bind request has been send the service is marked as failed.

***

_**`sendMailUpdates`**_    (default = false, valid values true/false)

  If this property is `true`, it enables the send e-mail updates feature where Service Watcher sends an e-mail based on an HTML template named `report_template.html` witch includes a log of the results.

_**NOTE:**_ in order for this feature to work these static properties must be set: `smtpHost`, `smtpPort`, `smtpUsername`, `smtpPassword`.

***

_**`smtpHost`**_    (default = smtp.gmail.com)

  Is the SMTP server where the mail is going to be send through using Java Mail 1.4.7.

***

_**`smtpPort`**_    (default = 465)

  Is the port where the SMTP protocol is going to connect to the SMTP server.

***

_**`smtpUsername`**_    (default = "")

  Is the username for the SMTP authentication (your email).

***

_**`smtpPassword`**_    (default = "")

  Is the password for the SMTP authentication.

***
_**`autoRefreshIntervals`**_    (default = "1,2,3" which means every 1, 2 or 3 minutes)
 
 Set the interval for the auto-refresh button.

***

_**`to`**_

  In this property we set the recipients of the e-mail updates (comma separated).

_**NOTE:**_ If it is empty, invalid or null `sendMailUpdates` is considered false.

##### Example
`to=mymail@gmail.com,john@yahoo.com,foo@hotmail.com`

***
## Example configuration file for static variables.
With these static properties Service Watcher is going to have at maximum 4 concurrent checks in parallel, max HTTP request timeout 1 second, max socket timeout interval 3 seconds and it will send e-mails to cool@gmail.com and anotherman@yahoo.com after every refresh containing a log of the results encrypted with TLS/SSL using googles SMTP server at smtp.gmail.com at port 465 using this account joghdoe@gmail.com with password ******.

```
#Static Parameters
concurrentThreads=4
httpResponseTimeout=1000
socketDieInterval=3000

#SMTP Parameters
sendMailUpdates=true
smtpHost=smtp.gmail.com
smtpPort=465
smtpUsername=joghdoe@gmail.com
smtpPassword=******
to=cool@gmail.com,anotherman@yahoo.com
```
***
## Service Parameters
_**`url.X`**_ (e.g. url.1=http://...)  
Is the url of the service, (.X) is the service number, in the properties file the services should be numbered.This (.X) follows all the Service Parameters.
***
_**`description.X`**_ (e.g. description.1=Server XXX.XXX.XX.XX)
It is an extra field which describes the service.
***
_**`type.X`**_ (e.g. type.1=HTTP)
Describes the type of the service . If it is an HTTP service , a DB service etc.
***
_**`group.X`**_ (e.g. group.3=XXXX)
Groups the services in order to present them together at an alphabetical order.
***
_**`searchString.X`**_ (e.g. searchString.1=a)
Searches the above string in the Http page and returns true if it is found so the test is successful or fail if it is not found.
***
Some services needs the fallowing fields in order to connect (e.g. DB services, LDAP services):

 _**`username.X`**_ (e.g. username.1=admin)
Is the username that is needed to connect.
_**`password.X`**_ (e.g. password.1=0000a!)
Is the password that is needed to connect.
***
_**`retries.X = retries_number `**_ (e.g. retries.1=3)
Sets a number of an instant auto-refresh series in order to determine that the service is down. 
***
_**`query.X = query `**_ (e.g. ```query.31=select count(*) from APPLICATION_PARAMETERS```)
This parameter could be established only in DB connections extending the capability to execute a query and decide it's success or failure according to the results of the query.   
***


 