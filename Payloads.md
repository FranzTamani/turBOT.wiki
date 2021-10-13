# Included exampler payload
## 1.  Payload #1 [HelloWorldInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/HelloWorldInject.s)

`HelloWorldInject.s` is a simple payload that enables the program to display custom messages on the terminal. The program prints the string "Hello World" in lazy mode on the terminal. 
Any ascii string can be This payload can be used to add custom messages which will be displayed to the user on the terminal. 


## 2.  Payload #2: [logTamperInject.s](https://github.com/FranzTamani/turBOT/blob/main/CLI/payloads/logTamperInject.s)

`logTamperInject.s` is quite an extensive payload. The payload essentially creates a log file in `/var/log` and stores the string entered in the payload on to the log file, in this case "Hello World". If the log file already exists, it just appends the string to the existing file. 

This can be extended by adding a ascii string with multiple lines, define a new string or erase the data on the log file. 

# How you could write your own payload

