

**/etc/passwd**: Contrary to what the name implies, this file (if well configured) does not contain the passwords of the users of the linux system. It actually contains the usernames, along with User/Group ids, home directories, the default shells for these accounts and more. In rare occasions (less rare in CTFs but rare indeed), the password for a user (if any) might be contained in plaintext, but that is a severe security issue, as this file is readable by all users of the system. A well configured passwd file should have an x in place of the user's password. The actual hash of the password is stored in the /etc/shadow file. Note that a normal user is only [permitted](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Concepts#permissions) to read the file.  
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

**/etc/shadow**: It is a text file that stores the hashed password for every user, as well as some additional info such as when the password was last changed, when it expires and some other password-aging related info. It is normally accessible only to the root user.  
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

**/etc/sudoers**: As you already know, to run a command as super user you normally have to use the command sudo first. What then happens is that linux checks a special file,  namely the sudoers file. This file is responsible of telling the system if a user can be granted sudo rights, on what host and commands and if a password is required. A typical sudoers file is the following:  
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
Here, you should note the line ```root    ALL=(ALL) ALL```. The first "ALL" denotes the host on which a sudo command can be run. For example, if the terminal prompts you with ```kali@myhost``` the hostname is myhost. The "(ALL)" part (alternatively ALL:ALL) means that the command can be run with sudo as any user and group. Lastly, the third "ALL" refers to the command in question. Here all means that all commands can be run by using sudo. So the full meaning of this sentence is that **the user root can run any command at any host as any user/group**.

Where things can become interesting is the mode NOPASSWD. For example the line ```john    ALL=(root) NOPASSWD: ALL``` means that **user john may run all commands as root (on every host)**. Now, if john is not a system admin, this line removes every restriction from john and grants him root privileges, which is gravely dangerous. That is why sudoers file can not be edited by a normal user.

**/etc/hosts**: It is a text file that maps hostnames to IP addresses. It contains three columns, 1st is the the IPs, 2nd the hostnames and 3rd has alternative aliases for the hostnames(optional).  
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

**/etc/crontab**: A cron job is a command that the cron daemon runs at regularly scheduled intervals. It is also known as a cron schedule since it includes specific instructions about the commands that should be executed and when. This file contains all the cron jobs that should be executed in specified intervals. An example of a crontab file is the following

```
# /etc/crontab: system-wide crontab
# Unlike any other crontab you don't have to run the `crontab'
# command to install the new version when you edit this file
# and files in /etc/cron.d. These files also have username fields,
# that none of the other crontabs do.

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name command to be executed
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }
47 6    * * 7   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.weekly; }
52 6    1 * *   root    test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.monthly; }
```
So if, for example the file contained a line like the following:
```15 * * * * root /var/scheduled_script.sh```

The script "scheduled_script.sh" would be executed by the root user every 15 minutes of an hour. Now, the sensitivity here lies on the privileges a custom script is run with as well as the permissions of the script.

For example, if a normal user was able to edit the script "scheduled_script".sh, they could have been able to add malicious content, e.g. "[chmod](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Commands#chmod) 777 [/etc/passwd](https://github.com/CS-IEEE-SB-NTUA/Ethical-Hacking/wiki/Sensitive-Files#/etc/passwd)". Then, that script would be executed as root every 15 minitues, which could allow for example the malicious user to change permissions of passwd file and be able to create a privilleged account. 
 