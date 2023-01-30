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

![linux02](https://user-images.githubusercontent.com/88489024/215440485-3087b93a-2c9e-4f6b-965b-7043e4038809.png)


![linux03](https://user-images.githubusercontent.com/88489024/215440906-32b1a431-0d81-4891-9a4d-eae220a20c83.png)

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

![linux05](https://user-images.githubusercontent.com/88489024/215445764-eb8c2d3e-3e1c-43b3-b8d3-e17612cc0603.png)

11. To add the user arosalez to the Sales group
    $ sudo usermod -a -G Sales arosalez 
    To verify that the user was added
    $ cat /etc/group

![linux04](https://user-images.githubusercontent.com/88489024/215445347-68f5723f-edda-49c8-878e-2ecf2ada49af.png)
******
![linux06](https://user-images.githubusercontent.com/88489024/215446245-e4216a70-2fd1-4dc6-85a2-bf9140a9f620.png)


