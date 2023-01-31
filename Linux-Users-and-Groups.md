1.  Standard input - stdin command
    $ cat 0<myfirstscript
2.  Standard output - stdout command
    $ ls -l l>folder.txt
3.  Standard error - stderr command
    $ find / -name "*" -print 2> / dev/null
4.  Tab key twice
5.  $ tail /etc/passwd
    show the content of passwd file
    $ tail -n 5 /etc/passwd
    show the last five lines
6.  $ head /etc/passwd
    complementary command of tail
7.  $ sudo useradd arosalez 
    This step creates the user arosalez.
    $ sudo passwd arosalez 
    create the password
    
    validate that users have been created
    $ sudo cat /etc/passwd | cut -d: -f1 
    to look at the contents of the /etc/passwd file.
8.  $ useradd mmajor
    $ id mmajor
    $ grep mmajor /etc/passwd
    a command that searches for a string in a file
    $ ls /etc/passwd | grep hello: ls /etc/passwd
    list all the files in the /etc/passwd folder

9.  $ userdel -r jdoe
    command to delete user aaccount
10. $ passwd major
    changing password for user major
11. To create the Sales group
    $ sudo groupadd Sales
    verify that the group was added
    $ cat /etc/group
    To add the user arosalez to the Sales group
    $ sudo usermod -a -G Sales arosalez 
    To verify that the user was added
    $ cat /etc/group

11. To add the user arosalez to the Sales group
    $ sudo usermod -a -G Sales arosalez 
    To verify that the user was added
    $ cat /etc/group




