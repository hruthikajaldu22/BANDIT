# level 0
```
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```
The `ssh` command is used to connect remote server
By entering that command i clicked yes to proceed with my password which was provided in level description so that i succsefully logged in
---
# level 0 --> level 1
By typing ls command in my home directory there is a readme file by using cat readme i can see the password to log in to the next file
The password you are looking for is: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
---
# level 1 --> level 2
By typing ls command in my home directory i found the desired file to enter into that file 
```
cat ./-
```
 by this i entered the file which stored my next level password
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
---
# level 2 --> level 3
In this file the password is stored in --spaces in this filename-- the problem here is linux treats every space also a directory that means here it is considering spaces in this filename as seperate directories to solve this problem i used the command
```
cat "./--spaces in this filename--" 
```
So now it treats it as one directory instead of seperate directories
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
---
# level 3 --> level 4
In this level i entered with the passwd which i found out from previous level then i found a file named inhere in that by using command 
```
ls -la
```
i got the hidden file then with that i entered my cat command 
```
cat ./...Hiding-From-You
```
so now i got my next level password 
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
---
# level 4 --> level 5
In this level i entered then i need to find a hidden file which is in a readable format so for that i used 
```
file ./*
```
so that it lists which are in readable format by that i used another command which showed my next level password
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
---
# level 5 --> level 6
In this level there are multiple files in which i need to find my desired file which satisfies some conditions so to type all the conditions at once i used a command 
```
find . -type f -size 1033c ! -executable
```
so then i got one file which satisfies all this conditions then i entered that file using cat command
```
cat ./inhere/maybehere07/.file2
```
so i got my next level password
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
---
# level 6 --> level 7
In this level there are some more conditions to satisfy to get my desired file so for that i again used my find command so that it will search from root directory to all it end points so my command for that is 
```
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
which gave us one file by removing all other different files and permission denied files
so then i used my cat command 
```
cat /var/lib/dpkg/info/bandit7.password
```
then i got password for my next level
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
---
# level 7 --> level 8
In this level i need to find password beside a particular word in a big file so for that i used grep command which is used to find a desired word
```
grep "millionth" data.txt
```
by that way i got the password as
VR1ljMayciFxbnUokuQmJFw6QC9VKtub
---
# level 8 --> level 9
In this level i need to find password which came only once in the entire big file so for that i need to sort this file then i need to find that unique file so i used one command which combines all this
```
sort data.txt | uniq -u
```
then it gave me the password for next level
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
---
# level 9 --> level 10
In this level there is a file which contains both readable and unreadable format so i need to seperate and only see readable format in that also it should satisfy the given condition so i used a command 
```
strings dat.txt | grep "==="
```
so that i directly got my password
B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
---
# level 10 --> level 11
In this level there is a file which is encoded so i need to decode it specifically by using base64 command 
```
base64 -d data.txt
```
by this i got the decoded text which contained my next level password
pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
---
# level 11 --> level 12
