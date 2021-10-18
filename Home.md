Welcome to the turBOT wiki!

![TURBOT themself](https://i.imgur.com/hEcmL9U.png)

## Description  
Binary Obfuscation Tool or BOT is a CLI toolchain that allows users to add non-functional noise/payload to a Linux x86 ELF binary without breaking its functionality. The target audiences for this tool are cyber security researchers and developers.

## Functionality   
The primary goal of BOT is to add a payload to obfuscate a Linux x86 binary, thereby changing the signature of the file but ensuring the functionality of the application is intact. In order to achieve this BOT is broken down into 3 distinct modules. These modules are executed sequentially to achieve the desired result.    
1. The Disassembly module, uses DDisasm to disassemble the x86 EFL binary into assembly code that is translated into GAS syntax. The output is such that it can be easily relocatable, modifiable and reassemble. 
2. The Insertion/Obfuscation module begins by strips the resulting binary and removes the details that identify the binary as PIE or Non-PIE. Next, a PIC assembly is injected into the disassembled binary. 
3. The reassembly module, uses GNU assembler to reassemble the obfuscated disassembly. Once reassembly is completed, the signature of the ELF binary is changed and ensuring the functionality is unaltered.  


## Potential use cases
1. A researcher may want to study the behaviour of a rootkit, but is unable to monitor the behaviour of the application with as much detail as they would like. This toolchain would give the researcher the ability to disassemble the binary, add some custom logging based off the example file `logTamperInject.s` in `/payloads` and then reassemble. This could then be run on a sandboxed pc and the new logs may be analysed to provide additional insight into the behaviour of the malware sample.
2. A researcher may want a way to modify malware samples en masse with a variety of different payloads in order to create a set of example binaries with different characteristics that can be used as training data for a security AI. With some simple bash scripting and this solution, this would now be possible. For a writeup on more advanced interactions with the system, refer to the advanced obfuscation page [Here](https://github.com/FranzTamani/turBOT/wiki/Advanced-Obfuscation)


## Process flow diagram 

![image](https://user-images.githubusercontent.com/83341237/134801474-112989da-1328-4db8-96cf-ed7a4752a1f7.png)


