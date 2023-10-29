## Terminal
In Linux systems, the terminal (used as a placeholder for the terms "terminal" "console" and "shell". For the difference and proper use click [here](https://www.linuxbabe.com/command-line/linux-terminal)) is a way to communicate with your computer using commands. It has some build in commands and also packages bundled in your os for many uses. you can also install new packages or write your own programms.
To run a command you type the name of the command and hit enter. then you see the result on the terminal. To run a command not installed in your system [PATH](http://www.linfo.org/path_env_var.html)  you have to run it using the full path of the app (see [directories](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Concepts#directories) below).
	
## Directories
Directories = Folders.
there are also basic directories
. -> the current directory
.. -> the directory above
~-> the home directory
/ -> the root directory
	this is the start (root) of the filesystem. Everything else is a directory inside this directory. 
	This means deleting this or overwriting its content deletes EVERYTHING! (known meme is to make someone run `sudo rm -rf /`. We hope in the end you can figure out what this does ([dont try this !!)](https://youtu.be/D4fzInlyYQo))(more : [rm](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Commands#rm) [switches](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Concepts#switches) [sudo](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Concepts#sudo) [man](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Commands#man))

	

for example
let's say we are in a directory "folder2" inside a directory "folder1" inside  our home directory. lets say we are also the user kali, the default user of kali linux.
Then :
~ -> /home/kali 
.. -> ~/folder1 -> /home/kali/folder1
. -> ../folder2 -> /home/kali/folder1/folder2

So when we run something using ./command what we actually do is type the path of the file, and if it can be executed as a program it will run. See more about it in [permissions](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Concepts#permissions) below. To run commands from every directory we have to add them in our[ PATH](http://www.linfo.org/path_env_var.html)

## Permissions
there are 3 permissions:
r -> read (allows you to read the content of a file)
w -> write (allows you to change content of a file)
x -> execute (allows you to run the file as a program)
we can change permissions of a file using chmods

## Terminal operators
Operators are used to redirect text (outputs from one command to another)
``|`` -> use output as input for another command 
``>>`` -> append output to file
``>`` -> send output to file 
`<` -> get input from file to file
```
> command1
out1

> command2 
: out1
out2

> command1 | command 2
out2

> command1
out1

> command1 >> file
> cat file
out1

> command2 < file
out2

```
 (more : [cat](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Commands#cat))
Operators are also used to run many commands in one line
`&` -> run commands in parallel
`;` -> run commands sequentially
`&&` -> run second if first succeeds
`||` -> run second if first fails

## Hidden files
All files that start with . are hidden files


## Switches
Are used as options for commands.
**Usually** start with a - if they are one letter and -- if they are words
For example
`ls` -> shows content of file
`ls -a` -> shows content of file including hidden files
	same as `ls --all`
`ls -l` -> shows content of file in a list
`ls -la` -> shows content of file in a list including hidden files
You can find the options of a command using [man](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Commands#man)
 (more : [ls](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Commands#ls))
## sudo 
Used to run commands as root (same as Administrator on windows).
for example 
```mkdir /new_dir``` (creates a new directory inside `/` (aka root) directory) fails. 
but 
```sudo mkdir /new_dir``` succeeds

## Sensitive Files

* **/etc/passwd**: Contrary to what the name implies, this file (if well configured) does not contain the passwords of the users of the linux system. It actually contains the usernames, along with User/Group ids, home directories, the default shells for these accounts and more. In rare occasions (less rare in CTFs but rare indeed), the password for a user (if any) might be contained in plaintext, but that is a severe security issue, as this file is readable by all users of the system. A well configured passwd file should have an x in place of the user's password. The actual hash of the password is stored in the /etc/shadow file. Note that a normal user is only [permitted](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Concepts#permissions) to read the file.  
Example passwd file:
```
root:x:0:0:root:/root:/usr/bin/zsh
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
kali:x:1000:1000:,,,:/home/kali:/usr/bin/zsh
```

* **/etc/shadow**: It is a text file that stores the hashed password for every user, as well as some additional info such as when the password was last changed, when it expires and some other password-aging related info. It is normally accessible only to the root user.  
Every entry starts with the username, then the hashed password in the form `$id$salt$hashed` where `$id` denotes the type of hash function used and finally the additional info, all separated with `:`.  
Example shadow file:
```
root:*:19590:0:99999:7:::
daemon:*:19590:0:99999:7:::
bin:*:19590:0:99999:7:::
sys:*:19590:0:99999:7:::
sync:*:19590:0:99999:7:::
games:*:19590:0:99999:7:::
man:*:19590:0:99999:7:::
lp:*:19590:0:99999:7:::
mail:*:19590:0:99999:7:::
kali:$y$j9T$thVUCcCzQozwQh.2JyVRs.$T0FS1BRAcGSTCGldig/Ji2CbWc3bLVV8Ym1wEPDcIw1:19590:0:99999:7:::
```

* **/etc/sudoers**: As you already know, to run a command as super user you normally have to use the command sudo first. What then happens is that linux checks a special file,  namely the sudoers file. This file is responsible of telling the system if a user can be granted sudo rights, on what host and commands and if a password is required. A typical sudoers file is the following:  
```
# /etc/sudoers
#
# This file MUST be edited with the ‘visudo’ command as root.
#
# See the man page for details on how to write a sudoers file.
#

Defaults    env_reset

# Host alias specification

# User alias specification

# Cmnd alias specification

# User privilege specification
root    ALL=(ALL) ALL

# Allow members of group sudo to execute any command after they have
# provided their password
# (Note that later entries override this, so you might need to move
# it further down)
%sudo ALL=(ALL) ALL
#
#includedir /etc/sudoers.d

# Members of the admin group may gain root privileges
```
&emsp;Here, you should note the line ```root    ALL=(ALL) ALL```. The first "ALL" denotes the host on which a sudo command can be run. For example, if the terminal prompts you with ```kali@myhost``` the hostname is myhost. The "(ALL)" part (alternatively ALL:ALL) means that the command can be run with sudo as any user and group. Lastly, the third "ALL" refers to the command in question. Here all means that all commands can be run by using sudo. So the full meaning of this sentence is that **the user root can run any command at any host as any user/group**.

&emsp;Where things can become interesting is the mode NOPASSWD. For example the line ```john    ALL=(root) NOPASSWD: ALL``` means that ***user john may run all commands as root (on every host)```. Now, if john is not a system admin, this line removes every restriction from john and grants him root privileges, which is gravely dangerous. That is why sudoers file can not be edited by a normal user.

* **/etc/hosts**: It is a text file that maps hostnames to IP addresses. It contains three columns, 1st is the the IPs, 2nd the hostnames and 3rd has alternative aliases for the hostnames(optional).  
These addresses can override DNS ip-hostname mappings and can also be used when a DNS can't be reached or doesn't respond for particular queries, allowing you to reach previously unreachable domains.  
A hacker can also manipulate your /etc/hosts file to redirect you to malicious systems.  
Example hosts file:
```
127.0.0.1       localhost
127.0.0.1       kali
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
```