\#maximum capability of system

user@ubuntu:~$ cat /proc/sys/fs/file-max
708444

\#available limit

user@ubuntu:~$ ulimit -n
1024

\#To increase the available limit to say 200000

user@ubuntu:~$ sudo vim /etc/sysctl.conf

\#add the following line to it

fs.file-max = 200000

\#run this to refresh with new config

user@ubuntu:~$ sudo sysctl -p

\#edit the following file

user@ubuntu:~$ sudo vim /etc/security/limits.conf

\#add following lines to it

\* soft     nproc          200000    
\* hard     nproc          200000   
\* soft     nofile         200000   
\* hard     nofile         200000
root soft     nproc          200000    
root hard     nproc          200000   
root soft     nofile         200000   
root hard     nofile         200000

\#edit the following file

user@ubuntu:~$ sudo vim /etc/pam.d/common-session

\#add this line to it

session required pam_limits.so

\#logout and login and try the following command

user@ubuntu:~$ ulimit -n
200000

\#ulimit -n 10000000

-bash: ulimit: open files: cannot modify limit: Operation not permitted

设置 fs.nr_open，进程级别与fs.file-max，系统级别

\# echo "fs.nr_open = 10000000" >> /etc/sysctl.conf

\# echo "fs.file-max = 11000000" >> /etc/sysctl.conf

如果要查看当前打开的文件数，使用下面的命令：

\# sysctl fs.file-nr

fs.file-nr = 1760       0       11000000

参考网页：

https://gist.github.com/luckydev/b2a6ebe793aeacf50ff15331fb3b519d#file-gistfile1-txt

http://www.chengweiyang.cn/2015/11/14/how-to-enlarge-linux-open-files-upper-cell/
