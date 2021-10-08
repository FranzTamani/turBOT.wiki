Add to this section as things pop up 



1. **How do I contribute to this project?**  
Submit a pull request!  
2. **How do I report a bug?**  
Submit an issue, and ensure that the following are included:  
> 1. Recreation steps are clearly identified
> 2. System details like OS (+version), cpu and system architecture (ARM or X86) and 64 or 32 bit
> 3. Screenshots (pastebin dumps preferred) of any relevant errors 
 
3. **How do I fix the "^M: bad interpreter: No such file or directory" error**  
This is an issue with Windows line endings. Set line endings to LF and run the following git command:  
`git config --global core.autocrlf false`