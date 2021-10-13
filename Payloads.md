# Included exampler payload
## **Payload #1:** [HelloWorldInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/HelloWorldInject.s)

`HelloWorldInject.s` is a simple payload that enables the program to display custom messages on the terminal. this payload prints the string "Hello World" in lazy mode on the terminal. 

This payload can be used to add custom messages that will be displayed to the user on the terminal. 


## **Payload #2**: [logTamperInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/logTamperInject.s)

`logTamperInject.s` is quite an extensive payload. The payload essentially creates a log file in `/var/log` and opens the file to store the value defined in the payload, in this case "Hello World" and closes the log file. If the log file already exists, it just appends the string to the existing file. 

This payload can be extended by adding a ascii string with multiple lines or define a new variable or erase the data on the log file. In any case the writing has to be done from `syscall 1` 

