@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    SOME VERY USEFUL LINUX COMMANDS WITH EXAMPLE !       @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@   PRACTICE THIS COMMANDS IN FEDORA TO GET COMFORTABLE WITH 
@         LINUX TERMINAL !                                @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@



!540  # run the command number 540 from the history 
aide -C # run the aide command  
aide -i # initialize the databas 
alias upgrade='sudo yum upgrade --refresh' #add this line at the end of the file /home/mitu/bashrc , save and then exit   
alias upgrade ='sudo yum upgrade --refresh' # combines long commands into a single command. This is useful when using the same command frequently
auditctl -w /etc/shadow -p w # start the auditing writes to the /etc/shadow file with the auditd deemon  
auditctl -W /etc/shadow -p w #  turn off  the auditing in /etc/shadow file 
ausearch -f /etc/shadow # create a report from the auditd deamon on the /etc/shadow file  
cat animals.txt # will show the content of the file animals.txt  	
cat /etc/fstab # prints each partition device name in terminal 
cat /etc/group # Check who is the member of the wheel group in this file. a user can use sudo command successfully if he is a member of wheel group
cat /etc/passwd | less # This will give the option to navigate the page 
cat /etc/passwd # This will show the content of passwd in the  console screen 
cat example1.txt example2.txt > example.txt # joins the content of example1 and example2 and store it in example.txt 
cat example.txt # prints the contents of the example.txt in terminal 
cat /proc/filesystems # print the filesystem type that are loaded in Linux system 
cd .. # back to home directory 
cd  # Changes to another directory
chage -l john # check your users password aging and if it will expire in a single command [ here john is the user]
chage -l john | grep Account # check if the expiration date was set properly   
chgrp group_name testfile #  This will change the group ownership of the file testfile to "group_name" 
chkrootkit | grep INFECTED # check infected bash shell command files 
chmod 000 change # the persmission of file1 :--------- 
chmod 644 change # the permission of file1 : rw-r--r--
chmod 644 testfile # -rw-r--r--
chmod 755 change # the permission of file1 : rwxr-xr-x
chmod 777 file1 # change the permission of file1 : rwxrwxrwx
chmod # Changes the permission on a file or directory 
chmod -R 755 $HOME/mydirectory  # change the permission of an entire directory 
chmod u+x hello.sh # will allow the user to run script hello.sh
chown student testfile # This will change the ownership of the file from   testfile to student 
clamscan  # scan the computer with the ani-virus software clamav 
clear # clears the terminal window 
command >> file.txt # excute the command and append the output in file.txt 
command > file.txt # execute the command and store the output in file.txt 
cp abc def # abc file content will be copied in def 
cp /etc/passwd . # will copy the file passwd to the current directory 
cp file new-file # Copy a file 
cp -r directory new-directory # Copy a directory and its contents 
cp /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz # copy the database to the correct location 
date # Display the current date and time 
df -h # check the space availabe on the hard disk partition mountedon the / ( root ) directory. reports file system space usage in human readable form  
diff # compare files line by line
du  # estimate file splace usage . summarize device usage of the set of FILES, recursively for directories
echo $PATH # This  are the locations of the command that you run. When you type a command, if it doesnt exists in one of these locations for the actual files that provide the  instruction set of that command then the command wont be found or the command wont execute properly
fdisk -l /dev/sda # view disk partitions 
file /etc/passwd # This will check the content of the passwd file and return the file type 
find /etc -iname '*passwd*'  #  file which has passswd in it 
find /etc -name passwd # find file names  only not the directory 
find /etc # searches files in the etc folder 
find /home -ls	# list all the files inside /home directory 
find / -nouser -ls  # find all the filesystem that are not used by any user  
find / -perm /6000 # find the files anywhere in the system with the setUID or setGID permission set  
find # search for files in a directory hierarchy
firewall-config & # manage firewalldservice 
getenforce # check the SeLinux current mode 
gnome-disks  # Manage disk partitions
grep ‘[0-9]’ profile.txt # To find all the lines in the profile.txt which have a number in them, use the pattern [0123456789] or [0-9]:
grep # print lines that matches patterns 
grep 'r$' alpha-first.txt # will find the lines that end with an r in the alpha-first.txt file, use the pattern r$
grep ‘….’ Red.txt # will return words which has 4 character from the file red.txt
grep 'r..f' red.txt # will find any line that contained the letter r followed by exactly two characters (which can be any character except a newline) and then the letter f:
grep ‘^root’  /etc/passwd # will return the lines which starts with root in the /etc/passwd file 
grep ‘root’ passwd # will return the lines where it finds the word ‘root’ in passwd file 
grep ‘r..t’ /etc/passwd # will return the lines which has words stating with r and ending with t 
grep sysadmin passwd # will return information about a specific user sysadmin from the passwd file 
groupadd kings # create a new group name kings  
head /etc/passwd # This will show the first 10 line of the /etc/passwd file 
head filename # prints the first 10 lines of a file 
head -n 3 /etc/passwd # This will print the first 3 line of the /etc/passwd file 
head -n 3 \    # This shows how to run long commands in multiple lines in the Terminal
history | grep 'sort' # find all the commands which has sort from history and show it in terminal 
history # prints the recently run commands in terminal window 
hostname # Check the host name 
id  # check your SELinux user context
ip addr show # information about each network on your local linux system 
journalctl -k  # page through karnel messages 
journalctl --list-boots # display boot id 
journalctl -u auditd.service # To check the log messages from systemd journal for auditd.service 
journalctl -u NetworkManager.service # To check the log messages from systemd journal for NetworkManager.service
journalctl -u sshd.service # To check the log messages from systemd journal for  sshd.service
kill  # kill a process 
less filename # prints the contents of a long file in terminal with the ability to scroll with space
locate filename  # searches files in a database where all the Linux file locations are stored 
ls [ac]* # This will list all the files start with a or c in the current directory 
ls [ac]??? # This will print the file starts with a or c and 5 character long file name 
ls [agw]*[ne] # returns all the files which starts with a, g or w and ends with n or e 
ls a??? # List all the files starts with a and 4 character long 
ls a* # List all the file starts with a in the current directory 
ls a* # returns all the file starts with a 
lscpu # display information about the CPU architecture 
ls ????e # returns all the files which have e at last and 4 other character 
ls *e* # returns all the files which have e in the name 
ls g*t # returns all the files starts with g and ends with t 
ls -la /etc # all the admin configuration files can be found in this location 
ls -la # long list of files including . 
ls -la /usr/sbin # all the administrative command is located here 
ls -l /etc/shadow # check the permissions of the file containing your systems user passwrod 
ls # List all the files and folders 
ls # list the contents of a folder 
ls ????? # Only 5 character file schould be listed 
ls -R Documents/ # Showing the subdirectories
ls -R # This will lsit all the directories , subdirectories and files within this directores
ls [sbw]* # returns all the files which stars s , b or w 
ls Videos/season* # This will show all the files of season1 and season2 
ls -Z /etc/passwd # check a files current label e.g: for the file 'passwd'
ls -Z my_file # check an individual files context  
man fs  # detail description of Linux file system
man hier # Detail description of all the linux files and what they do
man httpd #  manual of httpd  
man -k crypt # a full list of installed cryptology tools on your current Linux distribution 
man -k selinux  # all the various man pages you can review for the selinux utilities currently installed 
man -k systemd # To learn more about systemd services  
man whoami # prints the details information about whoami
mkdir directory # This will create a directory 
mkdir -p Documents/my_bestseller/chapters # creating nested direrctories 
mkdir -p Videos/season{1..2} # This will create a directory "Video" and 2 subdirectory season1 and season2
mv abc def #  the content of abc file will be written in def file 
mv [ current file name ] [ new file name ] # rename a file 
mv file new-file # Move or rename a file or directory 
mv people.csv Work #this will move the people.csv file to Work directory 
netstat -tupln | grep httpd # verify which ports are are being used by httpd server
nmap -A -T4 10.0.0.211 # The only Nmap arguments used in this example are -A, to enable OS and version detection, script scanning, and traceroute; -T4 for faster execution; and then the hostname. 
nmtui # configure network from command line
passwd john # add password  
passwd # This will change the password for the current user 
passwd username  # change the passord for a user  
ps aux | less # to page thorough all the process run by all user 
ps  # display infomration about currently running process 
ps -e | head # show which init system your Linux is running 
ps -el | grep bash # check the information context of process
ps -eZ | grep bash # check the security context of process 
ps  # lists the processes currently runing your systeps
ps u  # lists the process with username and other information 
ps ux | less # to page through all the running system for current user 
pwd # prints the current working directory that you are in 
rm abc # will remove the file abc 
rmdir directory # Remove an empty directory
rmdirectory /root/test # will remove the test directory of /root folder 
rm file # Remove a file 
rm linux.txt #will delete the file linux.txt 
rm -r directory # Remove a directory containing files and child directory 
rm -rf /root/test # will remove the test directory and will not ask anything before deleting 
rm -r [parent directory ] [child directory] # remove parent and all the child directory 
rm -r /root/test # will remove the test directory and all its content and will ask you before delete 
rm –r Work # will delete the directory Work 
rm * # will remove all the files in current directory 
route # Kernel IP routing table
rpm -q firefox # shows the rpm package (i.e : current version ) of a software
rpm -qi firefox # show detail information such as when it was built , when installed , size , licencing type and more 
runlevel  # To see Linux servers current run level  
seahorse # Seahorse is a graphical user interface (GUI) tool for managing encryption keys and passwords in Linux. It is also known as "Passwords and Keys" in some Linux distributions. 
secon -urt -f /etc/passwd # view a files security context in this case the file 'passwd' 
semanage user -l # check mapping list of your system
semodule -l # list all the policy module in the system   
sestatus # check the current mode and the mode set in the configuration file
sort example | uniq # sorts the example file and then remove the duplicate and then prints it 
ssh remoteuser@remotehost # Log in to a remote computer via Network  
sudo chown root hello.sh  # means that the owner of the file hello.sh has been changed to root 
sudo -i ## CHANGING THE ROOT PASSWORD
sudo passwd -S root # check if the root password is locked or not 
sudo yum history # This will print a list of yum command that was run before 
sudo yum update #3 This will update all the software installed in the system
systemctl disable NetworkManager.service # disable network services 
systemctl enable network.service # enable network services 
systemctl list-unit-files --type=service | grep -v disabled # all the services that are being offered by a Linux server using systemd 
systemctl restart network.service # restart network services 
systemctl status cups.service  # check if a service (e.g: cups.service  )
systemctl status firewalld.service # check if iptables service is running in your fedora system
systemctl stop NetworkManager.service # stop network services 
tail alpha.txt # will show a few lines of the file alpha.txt
tail /etc/passwd # This will show the last 10 line of the /etc/passwd file 
tail -n 3 /etc/passwd # This will print the last 3 line of the /etc/passwd file s 
top # display Linux processes . provides a screen oriented means of displaying process running in the system 
touch  # create a new file 
touch file{1..2}{a..b}.txt # This will create file1a.txt, file1b.txt, file2a.txt, file2b.txt
touch tv_season{1..2}_episode{1..6}.ogg # This will create tv season_1_episode_1 to 6 
traceroute google.com # follow the entire route from a host to a destination 
uname -a # Print all information such as kernel name , kernel release 
uname -r # Print the kernel name 
uptime # Tell how long the system has been running 
useradd -c "John De Costa" john # add a new user from terminal  
useradd juliet # add a new user juliet 
userdel  # delete a user account and related files 
usermod -e 2018-05-27 john # Set expiration date on a account 
usermod -L userName # This will lock the user userName
usermod #  modify a user account 
vim .bashrc # use the alias parmanently add your alias name in the ~/.bashrc file. navigate to your users home directory and run below commands:  
vim /etc/selinux/config # primary configuration file 
vim /etc/services # all the services provided by your linux distribution 
vim /etc/sysconfig/iptables-config # this is the file where Linux servers congiguration policies and rules should be saved 
wc /etc/passwd # This will print the new line , word , and byte counts for the file /etc/passd 
whoami # prints the current user name 
who # show who is logged on the system
w # Show who is logged in and what they are doing 
yum erase emacs # erase the emacs package 
yum group install GROUPNAME		 # install package group 
yum group list # # Collections of related software installed togather for a particular purpose. 
yum group list 					# List installed and avilable groups 
yum history 					# Display transaction history 
yum history # show te all the availabe packages 
yum info eclips # list all the availabe information about eclips 
yum info httpd # This will show the details of the package httpd. in this case the package name has to match with the exact name 
yum info PACKAGENAME			 # Show details of a package 
yum install aide # The "aide" package in Linux stands for "Advanced Intrusion Detection Environment". It is an open-source software designed to monitor file changes on a Linux system and report any unauthorized modifications, such as changes to system configuration files, binaries, or libraries.
yum install chkrootkit.x86_64 #  install rootkit detector
yum install clamav # Install antivirus software for Linux system is which is clamav
yum install firefox  # install firefox 
yum install nmap # review your network services from a network standpoint is nmap
yum install PACKAGENAME 		# install package 
yum list installed | grep ssh # show the installed secure shell clients in the system 
yum list installed # list all the installed package in the system 
yum list kernel # To list all installed and available kernels 
yum list # This will displays all the installed and available packages 
yum remove emacs-common #  remove the entire package 
yum remove PACKAGENAME 			# Remove a package 
yum search all 'web server' # Find any package  that has the term 'web server' in its name or description will be returned 
yum search editor #  list all the availabe editors 
yum search KEYWORD 				# Search for a package by keyword 
yum update 					    # Update all packages 