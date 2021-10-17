``## Red hat Fundamental Commands 

`usermod [options]`  // Takes argument and change the user account 

`usermod -L userName`  // This will lock the user userName 

Log in to a remote computer via Network 

`ssh remoteuser@remotehost` 	 // ssh is a remote log in program. remotehost means the machine that you will 					 
                                  access and remote user is the set of credential that you user to log in to 					 
                                  the remote machine 

`whoami`  // Returns the name of the current user 

`date`  // Display the current date 

`passwd`  // This will change the password for the current user 

`file /etc/passwd`  // This will check the content of the passwd file and return the file type 

`cat /etc/passwd`  // This will show the content of passwd in the  console screen 

`cat /etc/passwd | less`  // This will give the option to navigate the page 

`head /etc/passwd` // This will show the first 10 line of the /etc/passwd file 

`tail /etc/passwd`  //  This will show the last 10 line of the /etc/passwd file 

`head -n 3 /etc/passwd`  // This will print the first 3 line of the /etc/passwd file 

`tail -n 3 /etc/passwd`  // This will print the last 3 line of the /etc/passwd file 

`wc /etc/passwd` // This will print the new line , word , and byte counts for the file /etc/passd 

This shows how to run long commands in multiple lines in the Terminal 

`head -n 3 \`
`/etc/passwd \`
`/etc/group`

`history`  // This will  show the list of command that was run 

`pwd`  // prints the current working directory that you are in 


`ls -R`  // This will list all the directories , sub directories and files within this directors 

## Common File Management Commands 

`mkdir directory` // This will create a directory 

`cp file new-file`  // Copy a file 

`cp -r directory new-directory`  // Copy a directory and its contents 

`mv file new-file`  // Move or rename a file or directory 

`rm file`  // Remove a file 

`rm -r directory`  // Remove a directory containing files 

`rmdir directory`  // Remove an empty directory 


## Pattern Matching

`ls a*`  // List all the file starts with a in the current directory 

`ls a???`  // List all the files starts with a and 4 character long 

`ls [ac]*`  // This will list all the files start with a or c in the current directory 

``ls [ac]???`  // This will print the file starts with a or c and 5 character long file name 

`ls ?????`  // Only 5 character file should be listed 


`touch snap{1..3}.jpg`  // This will create 3 new file snap1.jpg, snap2.jpg, snap3.jpg 

`touch file{1..2}{a..b}.txt`  // This will create file1a.txt, file1b.txt, file2a.txt, file2b.txt

 
`touch tv_season{1..2}_episode{1..6}.ogg`  // This will create tv season_1_episode_1 to 6 


`mkdir -p Videos/season{1..2}`  // This will create a directory "Video" and 2 subdirectory season1 and season2

`ls Videos/season*`  // This will show all the files of season1 and season2 

`mkdir -p Documents/my_bestseller/chapters`  // creating nested directories 

`ls -R Documents/`  // Showing the subdirectories 


This  are the locations of the command that you run. When you type a command, if it doesn't exists 
in one of these locations for the actual files that provide the  instruction set of that command 
then the command wont be found or the command wont execute properly 
Altering  your path as you include more directories in a more advanced phase of your Linux 
career will allow you to run commands out of some custom directors. 

`echo $PATH `


The  difference between su and su - 
When you use su dash it will start the new user with a login shell. the log in shell declared in their 
entry of /etc/passwd . Including the minus sign will will setup the shell 
according to that users envornment. If  you omit the minus sign or dash 
su just starts this simple shell that user was already using, but with a new user account logged in. 

Members of the wheel group can use the sudo command to run commands that are allowed to run as root user 

cat /etc/group # Check who is the member of the wheel group in this file. a user can use sudo command successfully if he is a member of wheel group 


## CHANGING THE ROOT PASSWORD  

This will switch you to the root user if you are a member of wheel group in the /etc/group file, without # asking the root user password 

`sudo -i` 

`passwd`  // type the new password for the root twice and the root password will be changed 

`useradd juliet`  // add a new user juliet 

`tail /etc/passwd`  // check the last line to confirm if the user was created 


## File permission 

read = 4 , write = 2, execute = 1 

`chmod 644 testfile ` // -rw-r--r--

`chown student testfile ` // This will change the ownership of the file from   testfile to student 

`chgrp group_name testfile`  // This will change the group ownership of the file testfile to "group_name" 

`top`  // Display Linux processes 

`ps`  // report a snapshot of the current processes 


`ps aux`  // This provides a number of system processes running in the system 

`w`  // Show who is logged in and what they are doing 


`uptime`  // Tell how long the system has been running 


`lscpu`  // Display information about the CPU architecture 

`ps`  // Report a snapshot of the current process 

`top`  // display Linux processes 

`yum list`  // This will displays all the installed and available packages 

`yum search all 'web server'`  // Find any package  that has the term 'web server' in its name or description will be returned 

`yum info httpd`  // This will show the details of the package httpd. in this case the package name has to match with the exact name 


`sudo yum update` // This will update all the software installed in the system 

`yum list kernel`  // To list all installed and available kernels 

`uname -r`  // Print the kernel name 

`uname -a` // Print all information such as kernel name , kernel release 

`yum group list` // Collections of related software installed together for a particular purpose. 

`sudo yum history`  // This will print a list of yum command that was run before 

## summery of yum commands

Command 					         Task 

`yum list [NAME-PATTERN]`                               List installed and available package name 
`yum group list `					List installed and avilable groups 
`yum search KEYWORD`				        Search for a package by keyword 
`yum info PACKAGENAME`				        Show details of a package 
`yum install PACKAGENAME`			        install package 
`yum group install GROUPNAME`			        install package group 
`yum update `					        Update all packages 
`yum remove PACKAGENAME` 				Remove a package 
`yum history `					        Display transaction history 






<table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
  <tr>
    <td>Ernst Handel</td>
    <td>Roland Mendel</td>
    <td>Austria</td>
  </tr>
  <tr>
    <td>Island Trading</td>
    <td>Helen Bennett</td>
    <td>UK</td>
  </tr>
  <tr>
    <td>Laughing Bacchus Winecellars</td>
    <td>Yoshi Tannamuri</td>
    <td>Canada</td>
  </tr>
  <tr>
    <td>Magazzini Alimentari Riuniti</td>
    <td>Giovanni Rovelli</td>
    <td>Italy</td>
  </tr>
</table>



 












