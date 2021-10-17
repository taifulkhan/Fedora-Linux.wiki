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


## Creating Users And Group 

`groupadd -g 1005 research`  // Create a new group with a group id. you have to be a root user to create a group 

`groupmod -n new_Name old_Name`  // This will change the group name 

This will change the  GID of the group group_Name. if you change the GID for a group, then all files that were associated with that group will no longer be associated with that group

`groupmod -g 10003 group_Name` 

`cat /etc/passwd`  // This will show the user authentication information  data

`cat /etc/shadow`  // This will show the password information of the users , you have to be a root user to see the password information of the user 


The /etc/login.defs file also contains values that are applied by default to new users you create with the useradd command. 
This file is usually edited directly by the administrator to alter its values.
This file contains many comments and blank lines, so to only view lines that are not comments or blank lines (the real configuration settings), then you can use the following grep command:

`grep -Ev '^#|^$' /etc/login.defs`


`useradd leon`  // Add a new user. You have to be a root user to create a new user 

`passwd`  // Change the  password of a user 

`useradd -mb /test jane` // This will allow you create a different home directory location for the user 

`useradd -mk /home/leon mitu`  // This will create a new user mitu and the home directory will be copied from the the user leon 


This example of the useradd command creates a user with a UID of 1009, a primary group of users, supplementary memberships in the sales and research groups, 

a comment of "Taiful Khan", and an account name of taiful

`useradd -u 1009 -g users -G sales,research -m -c 'Taiful Khan' taiful` 

`chage -M 60 jane`  // the maximum number of days that an individual's password is valid to be 60 days:

`w `  // check who is logged in the current system 

`who`  // check who is logged in the current system 

`usermod`  // modify the user 

`userdel`  // delete a user 

`useradd -D`  // this file defines what the useadd command will do , it can be modified from the location /etc/default/useradd


## Navigate Files and Directories 


`pwd`  // print the current working directory 

`echo $HOME`  // view the location of the home directory 

`cd / ` // this will change the current directory to root 

`cd`   // this will change the current directory to the home directory 

`ls -l /etc/hosts` // this gives more information about the file hosts 

`ls -R /etc/udev`  // see the contents of the directories and sub-directories 

`ls -d /etc/[abcd]*`  // display all of the files in the /etc directory that begin with the letters a, b, c or d:


`echo /etc/t*`  // display all of the files in the /etc directory that begin with the letter t:


`echo /etc/* .d`  // matches any filename in the /etc directory that ends with .d:

`echo /etc/r* .conf`  // all of the files in the /etc directory that begin with the letter r and end with .conf are displayed: 

`echo /etc/t???????`  // display all of the files in the /etc directory that begin with the letter t and have exactly 7 characters after the 
                        t character: 

`echo /etc/*.???`  // look for files with three-letter extensions by using the /etc/*.??? pattern: 

`echo /etc/[gu]*`  // matches any file that begins with either a g or u character and contains zero or more additional characters:

`echo /etc/[a-d]*`   // matches all files that begin with any letter between and including a and d:

`echo /etc/*[0-9]*`  // displays any file that contains at least one number

`echo /etc/[!a-t]*`  // matches any file that does not begin with a or t 

`cp [cource] [destination]`  // copy a file 

`mv [source] [destination]`  // move a file 

`rm [file name]`  // This will remove the file or directory 

`rmdir [directory name]`  // This will remove the directory 

`rmdir -r [directory name]`  // This will remove the directory recursively meaning all the sub folders 

`gzip longfile.txt` // This will compress the longfile.txt file to longfile.txt.gz

`gunzip longfile.txt.gz`  // This will decompress the file to longfile.txt again 

`tar -c [-f ARCHIVE] [OPTIONS] [FILE...]`  // Creating an archive with the tar command  


The first argument creates an archive called alpha_files.tar. The wildcard option * is used to include all files that begin with test in the archive

`tar -cf alpha_files.tar test* `


`tar -czf alpha_files.tar.gz test*`  // This will create a compressed tar file with all the files that begin with test in the archive 

`tar -tf alpha_files.tar`  // This will show whats inside the alpha_files.tar 

`tar -xf alpha_files.tar`   // This will extract the files from alpha_files.tar  

`zip zip omega_files.zip omega*` // This will create a zip file omega_files.zip which will contain any file name starting with omega

`zip -r School.zip School`  // This will create a zip folder for School  

`unzip School.zip`  // This will extract the file from the School folder 



## Ownership and permission

`id`  // By viewing the output of this command, you can see the user's identity information expressed both as a number and as a name.

`ls -la`  // The ownership of all files and sub directories within the current directory can be listed using the ls -la command.

`newgrp` opens a new shell

`newgrp research`  // if the user was planning on having a file owned by the group research, but that wasn't the user's primary group, then 
                    the user could use the newgrp command

`chgrp research sample`  // This will change the group of the file "sample" to research 

`chgrp -R developement tes_dir`  // change the group of a folder 

`chown user /path/to/file` // Change the ownership of a file. you have to a root user to do this 

`chown mitu:research testfile ` // This will change the test file ownership to user "mitu" and group "research". you have to be a root user 
                                  to do this 

Special Directories and Permissions 
Every file on a partition has a unique identification number called an inode number. The ls -i command displays the inode number of a file.

`ls -i /etc/passwd`  // This will show the inode number of the file passwd 

For each file, there is also an entry that is stored in a directory's data area (data block) that includes an association between an inode number and a file name 

When you attempt to access the /etc/passwd file, the system uses this table to translate the file name into an inode number. It then retrieves the file data by looking at the information in the inode table for the file. 

Hard links are two file names that point to the same inode. For example, consider the following directory entries: 

To create hard links, the ln command is used with two arguments. The first argument is an existing file name to link to, 
called a target, and the second argument is the new file name to link to the target. 


`ln target link_name`  Here target is a file that was already created and link_name will be created during the execution of this command 


A symbolic link, also called a soft link, is simply a file that points to another file. There are several symbolic links already on the system,including several in the /etc directory:

`ln -s target link_name`  // To create a symbolic link, use the -s option with the ln command: 


## System and User Security

You can switch to a different user in below ways 

`su ` 

`su -` 

`su -l`

`su --login `

`su - root`

`su - username `

`id`  // This will show user details 

`exit`  // This will logout from the current user 

`sudo command`  // This allows a user to run a command as another user 

`sudo head etc/shadow` //  This will run the head command as root user. the /etc/shadow files contains the passwords 

`grep leon /etc/passwd`  // This is a way to check if a user "leon" exists in the system 

`getent passwd leon`  // This will retrieve account information that is defined locally, in files such as /etc/passwd and /etc/shadow, or on 
                         a network directory server.

`who`  // displays a list of users who are currently logged into the system

`who -b -r`  // the -b option shows the last time the system started (booted), and the -r option shows the time the system reached the 
                current run level

`w`  // provides a more detailed list about the users currently on the system

`last`  // reads the entire login history from the /var/log/wtmp file and displays all logins and reboot records by default


## Basic Scripting 

Save the file as .sh 
Some of the shell scripting editors are vi, nano, gedit 


`sh test.sh`  // This will run the script test .sh 

`bash test.sh`  // This will also run the script test.sh 

`chmod a+x test.sh`  // This will make the file executable for all users and you dont have to use the bash or sh command to run the script 

`./test.sh`  Run the script without using the sh or bash 


nano is a simple easy to use text edit to write scripts 

`nano test.sh`  // This will open the test .sh file in nano text edit 

Vi is another text editor used to write shell scripts 

`vi test.sh`  // This will open the file test.sh in the vi text editor 

Some of the useful shortcuts for vi text editor 


:x	Will save and close the file.
:wq	Will write to file and quit.
:wq!	Will write to a read-only file, if possible, and quit.
ZZ	Will save and close. Notice that no colon : is used in this case.
:q!	Exit without saving changes
:e!	Discard changes and reload file
:w!	Write to read-only, if possible.



## Understanding The Hardware 

`arch`  which family the CPU of the current system belongs to

`lscpu`  // For more information concerning the CPU, 

`free -m`  // To view the amount of RAM in your system, including the swap space

`free -g`  // This will show the total RAM in GB 

`lspci`  // To view all of the devices connected by the PCI bus 

`lsusb` // To display the devices connected to the system via USB, 

`ls /dev/sd*`  // This shows how many IDE hard drive this PC has and the number of partition they have 

`fdisk -l /dev/sda`   // This will show the details of the hard drive sda

`head -n 20 /proc/cpuinfo `  // Use the head command with the -n option to list the first 20 lines of the cpuinfo file:

`lsmod`   // For hardware to function, the Linux kernel usually loads a driver or module. Use the lsmod command to view the currently loaded 
           modules:

`cpuinfo`  // This will show the cpuinfo 

`cfdisk`  // This will check the hard disk MBR partition 


`ps -u leon` // This will check the processes of user leon 

`ps -u root`  // This will view the processes of the user root 

`top`  // This will show the processes in real time 

`uptime`  // How busy the system is 

`free`  // Shows how the memory is used 

`file fileName`  // By using the file command, users can check the file content type before they view it to make sure that it is safe to 
                   view. 

`rpm -ql packagename`  // This will list the locations of the files that belong to the application package name 

`jobs`  // To see which commands are running in the current terminal



`ifconfig`  // Display network configuration information 

`ip addr show`  // Display network configuration information  

`route`  // view a table that describes where network packages are sent


`ping -c 4 google.com`  // used to determine if another machine is reachable

`netstat -i`  // display statistics regarding network traffic 

`netstat -r`  // Display routing information, use the -r option: 

`netstat -tln`  // List of all currently open ports 








 























