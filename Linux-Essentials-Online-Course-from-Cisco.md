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



## Working with Text 

`cat fileName`  // This is display the content of the fileName

`less fileName`  // This can be user to view the content of the fileName is very big 

`head fileName`  // This will print the first 10 lines of of the fileName 

`tail fileName`  // This will print the last few lines of the fileName 

`head -n 5 fileName`  // This will print the first 5 lines of of the fileName 

`tail -n 5 fileName`  // This will print the last 5 lines of the fileName 


`nl /etc/passwd | tail -n +25`  // Displays the contents of the /etc/passwd from line 25 to the end of the file

`ls /etc/ | head`  // Displays the first 10 lines of the output of ls /etc 

`ls /etc/ssh | nl`  // This will display the output of te first command in numbered lines 

`echo "Another Line " >> test`  //This will add a line "Another Line " in the test file 

`ls /fake 2> error.txt`  // All the error message should be sent to the file error.txt

`ls /fake /etc/ppp /junk /etc/sound &>all.txt`  // The output including the error messages will be saved in all.txt file 

`ls /fake /etc/ppp > example.txt 2> error.txt`  // Error and Output will go to two different file 

`tr 'a-z' 'A-Z' < example.txt`  // This will covert all the content of example.txt to uppercase letter and show it in the bash screen 

`tr 'a-z' 'A-Z' < example.txt > newexample.txt`  // resulting output, redirect it into another file 

`head -5 /etc/passwd > mypasswd`  // grab the first 5 lines of the /etc/passwd file and send the output to a file called mypasswd.

`sort mypasswd`  // This will sort the passwd files in alphabetic order 

`wc mypasswd`  // This will print the total number of lines , words and file size of mypasswd file 

`grep bash /etc/passwd`  // Find all the users who can log in to the system with the BASH shell

`grep -n bash /etc/passwd`  // To display all lines and their line numbers in the /etc/passwd file which contain the pattern bash: 

`grep 'r..t' red.txt`  // This  would find any line that contained the letter r followed by exactly two characters and then the letter f in 
                         the red.txt file 

`grep '[0-9]' profile.txt`  // This will find all the lines which have a number in them in the profile.txt file 

`grep 're*d' red.txt`  // This will match zero or more occurrences of the letter e 

`grep 'r[oe]*d' red.txt`  // The pattern [oe]* used in this example to matches zero or more occurrences of the o character or the e 
                            character:

`grep 'ee*' red.txt`  // matching every line which contains at least one e.

`grep '^root' /etc/passwd`  // find all lines in /etc/passwd that start with root use the pattern ^root 

`grep 're*' newhome.txt`   // the search for re* matched every line which contained an r followed by zero or more of the letter e

`grep 're\*' newhome.txt`  // To look for an actual asterisk * character, place a backslash \ character before the asterisk * character 


`grep -E 'colou?r' spelling.txt`   // To match colou followed by zero or one u character followed by an r character:


`grep -E 'e+' red.txt`  // To match one or more e characters:

`grep -E 'gray|grey' spelling.txt`   // To match either gray or grey: clear

`find ~ -name "*bash*"`  // search for files beginning in your home directory containing the name bash

`cut -d: -f1 /etc/passwd`  // extract all of the usernames from a database called /etc/passwd (a file that contains user account 
                            information)

`cut -d: -f1 /etc/passwd | sort`  //  sort command to provide some order to the output 
























