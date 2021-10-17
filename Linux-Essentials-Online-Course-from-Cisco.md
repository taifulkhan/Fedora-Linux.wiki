## Linux Essential Commands 

This file contains important Linux commands learned from the NDG Linux Essentials English 0921 cga course from Cisco Networking Academy 

`man command` // this will view the man page of a command 

`man ls`   //this will view the manual page of the command ls 

There are 9 Types of Linux Commands : 
 
1. General Commands
1. System Calls
1. Library Calls
1. Special Files
1. File Formats and Conventions
1. Games
1. Miscellaneous
1. System Administration Commands
1. Kernel Routines

`man -f passwd` //  it displays man pages that match, or partially match, a specific name and provide the section number and a brief 
                     description of each man page

`whatis passwd`  // this will do the same job as `man -f passwd`

`whereis ls`   // this will search for the location of the command ls or the man pages for ls

`locate passwd`  // the locate command produces every file that contains the string `passwd`, not just files named `passwd` 

`locate - c passwd` // finding out how many files match. 

`info ls`  // provides documentation on the command ls and explain the features. use info command when you wish to learn about a command 

`man -k password`  //In some cases you may not remember the exact name of the command. In these cases you can use the -k option to the man command and provide a keyword argument.


`apropos password` //another way of viewing man page summaries with a keyword.

`whatis passwd`  //an alternate of apropos password command 

`locate crontab` // find a file name crontab
























