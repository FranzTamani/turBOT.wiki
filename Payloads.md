# Included exampler payload
## 1. [HelloWorldInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/HelloWorldInject.s)

`HelloWorldInject.s` is a simple payload that enables the program to display custom messages on the terminal. This payload prints the string "Hello World" in lazy mode on the terminal. 

This payload can be used to add any ascii values to be displayed on the user's terminal. 


## 2. [logTamperInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/logTamperInject.s)

`logTamperInject.s` is quite an extensive payload which facilitates custom logging functionality. The payload essentially creates a log file in `/var/log` and opens the file to store the value defined in the payload, in this case "Hello World" and closes the log file. If the log file already exists, it just appends the string to the existing file. Average users are unaware of the existence of this payload as they do not examine the log file as well as the functionality of the program being unchanged. 

This payload can be extended to add any type of custom logging such as a string with multiple lines or define a new variable or erase the data on the log file. In any case the writing has to be done from `syscall 1`. 

