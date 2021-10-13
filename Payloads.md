# Included Examplar Payloads
And how you could write your own

Payload #1: [HelloWorldInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/HelloWorldInject.s)

`HelloWorldInject.s` is a simple payload that makes the program print "Hello World" in lazy mode on the terminal. This payload can be used to add custom messages which will be displayed to the user on the terminal. 


Payload #2: [logTamperInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/logTamperInject.s)

`logTamperInject.s` is quite an extensive payload. The payload essentially creates a log file in `/var/log` and stores the string entered in the log file, in this case "Hello World". 