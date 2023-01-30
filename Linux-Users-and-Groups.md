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


![linux01](https://user-images.githubusercontent.com/88489024/215440164-6de726a5-a63b-4167-bf6e-c6c3e343676e.png)

