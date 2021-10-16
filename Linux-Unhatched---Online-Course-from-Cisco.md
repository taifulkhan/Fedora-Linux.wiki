## Basic Command Line Skills 

`whoami` // will show the name of the current user 


`uname` // see the name of the kernel 

`uname -n` // his will display the network node hostname, also found in the prompt. 


`pwd` // display the current directory 

`history` // show the previous commands 

`history 5` // to view the last 5 command 

`echo $PATH` // This command will display the location of the commands 


`which date` // This is show the path of the location of the date command 

`type cd` // This will show what type of command cd is 


## Important  Linux Command Useful for system administrators 


`chmod [<SET><ACTION><PERMISSIONS>]... FILE` //Changing the file permission:


`chmod u+x hello.sh`  // this will allow the user to run script hello.sh 

**Please note below : 

Set : u = User: The user who owns the file, g = Group: The group who owns the file, o = Others: Anyone other than the user owner or member of the group owner, a = All: Refers to the user, group and others

ACTION : 

+ means  Add the permission if necessary, = means Specify the exact permission , - means Remove the permission, if necessary 
PERMISSIONS : 

r = read, w = write, x = execute 

Changing File Ownership

chown [OPTIONS] [OWNER] FILE
example : 
`sudo chown root hello.sh` 
`-rwxr--r-- 1 root sysadmin 647 Dec 20  2017 hello.sh`	 //means that the owner of the file hello.sh has been changed to root 

View the content of a file

`cat [OPTIONS] [FILE]`

Example:

`cat animals.txt` //will show the content of the file animals.txt
 	
`head alpha.txt`   //will show a few lines of the file alpha.txt 

`tail alpha.txt`  //will show a few lines of the file alpha.txt


Copying a file
`cp /etc/passwd .`  //will copy the file passwd to the current directory 

Move file from one location to another

Example : 

mv people.csv Work # this will move the people.csv file to Work directory  

Deleting a file

Example : 

`rm linux.txt`  will delete the file linux.txt 
`rm –r Work`    will delete the directory Work 

Filtering input

`grep sysadmin passwd`        //return information about a specific user sysadmin from the passwd file 

`grep ‘root’ passwd`          //return the lines where it finds the word ‘root’ in passwd file 

`grep ‘^root’  /etc/passwd`   //return the lines which starts with root in the /etc/passwd file 

`grep 'r$' alpha-first.txt`   // find the lines that end with an r in the alpha-first.txt file, use the pattern r$

`grep 'r..f' red.txt`         // find any line that contained the letter r followed by exactly two characters (which can be any character 
                               except a newline) and then the letter f:

`grep ‘....’ Red.txt`         // return words which has 4 character from the file red.txt

`grep ‘r..t’ /etc/passwd`     //return the lines which has words stating with r and ending with t grep ‘[0-9]’ To find all the lines in the 
                               profile.txt which have a number in them, use the pattern [0123456789] or [0-9]:

`grep '[0-9]' profile.txt`    //return  lines  in the profile.txt file which has number in it 

`grep '^[0-9]' profile.txt`   //return lines which contain non-numbers

`grep '[.]' profile.txt`      //return  only lines which contain the . character are matched 

'grep 're*d' red.txt'        //return zero or more occurrences of the letter e in the file red.txt 

'grep 'r[oe]*d' red.txt'      //return zero or more occurrences of the letter o or e in the file red.txt 




`ps` //List the process running in the current terminal  

`ps -e` //List the every process running in the system  

`passwd` //Change the password for a user  

The root user can change the password of any user. If the root user wants to change the password for sysadmin, they would execute the following command: 

`passwd sysadmin` //sysadmin is the  user , you have to be logged in as a root user 

the > character is used to redirect the STDOUT of the cat food.txt command  to a new file called newfile1.txt 
cat food.txt > newfile1.txt


`echo "I like food." > newfile1.txt` // this will overwrite the newfile1.txt with I like food. 



`echo "This food is good." >> newfile1.txt`  //this will add a new line "This food is good." in the file newfile1.txt



