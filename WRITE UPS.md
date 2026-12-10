# level 0
'''bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
'''
The `ssh` command is used to connect remote server
By entering that command i clicked yes to proceed with my password which was provided in level description so that i succsefully logged in
---
# level 0 --> level 1
By typing ls command in my home directory there is a readme file by using cat readme i can see the password to log in to the next file
The password you are looking for is: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
---
# level 1 --> level 2
By typing ls command in my home directory i found the desired file to enter into that file ``` cat ./-``` by this i entered the file which stored my next level password
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
---
# level 2 --> level 3
In this file the password is stored in --spaces in this filename-- the problem here is linux treats every space also a directory that means here it is considering spaces in this filename as seperate directories to solve this problem i used the command ```cat "./--spaces in this filename--" ```.So now it treats it as one directory instead of seperate directories
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
---
# level 2 --> level 3
