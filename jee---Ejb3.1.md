This ejb project is directed using the event manager application.
It has Rest and soap webservices using ejb3.1 on glassfish server

Start the glassfish server

`asadmin start-domain`

It starts the default domain, If you wish to create own domain , below command would helps,

`asadmin create-domain domain2`

`asadmin start-domain domain2`

Access the server using 

`[http://localhost:4848](http://localhost:4848)`

Server console credential 

username : admin

password : <empty>

Start the default derby db using

`asadmin start-database`