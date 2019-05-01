[<< Back](https://github.com/leandronsp/endinir/wiki)

# What's UNIX?
UNIX is a computer operating system based on a set of principles and specifications that allow to easily execute and compose computer programs.

A lot of modern operating systems were created based on UNIX principles, including Linux systems like Ubuntu, OSX systems, and so on.

[This tutorial](https://www.tutorialspoint.com/unix/index.htm) is a good start to understanding UNIX principles and practicing user commands on your Ubuntu operating system.

# UNIX Architecture

A UNIX architecture is a set of tools that allow users to interact with the underlying computer hardware.

- **Kernel**: the kernel is the core of the operating system. It interacts with the hardware and most of the tasks like memory management, task scheduling and file management.
- **Shell**: is a utility tool (program) that processes users requests. Shell interprets the command and calls the program that a user may want. _List of some available shells: Bourne Shell (Bash), z-Shell (zsh), C Shell, Korn Shell, among others._
- **Commands and utilities**: there are various commands which users can use for daily activities. Some examples: **cp, mv, cat, ls, time**, among around other 250 available commands plus numerous others provided by 3rd-party software, like **git, convert**, etc.
- **Files and directories**: all UNIX data is organised into files. All files are then organised into directories. These directories are further organized into a tree-like structure called the **filesystem**.

# Basic UNIX Commands

Printing "Hello World" in the console:
```
echo "Hello World"
```
Listing directories and files:
```
#### in the current directory
$ ls

#### of if you want to list dirs/files of a specific directory
$ ls /some/other/directory

#### getting more information about the files
$ ls -l

#### all files including hidden files (-a)
$ ls -a
$ ls -la
```
### UNIX file structure

Everything on your computer starts at `/`, the "root" partition. 
```
$ cd /
$ ls -l
```
All the directories and files are under the root `/`. 
```
/bin/
/etc/
/usr/
/lib/
/sys/
/home/
```
Users are located under `/home/`, so if your user is called "test" for instance, the path is:
```
/home/test
```
Some ways to go to your user directory:
```
$ cd /home/test

# the same as cd /home/test
$ cd ~

# the same as cd ~
$ cd
```
So keep in mind that almost everything you create will be placed under your user directory.

**_DO NOT PLACE FILES OR DIRECTORIES UNDER `/` UNLESS IT'S REQUIRED FOR SOME ROOT INSTALLATION_**

# More basic UNIX commands

Showing the absolute path to your current directory:
```
$ pwd
```

Checking the calendar:
```
$ cal

     April 2019       
Su Mo Tu We Th Fr Sa  
    1  2  3  4  5  6  
 7  8  9 10 11 12 13  
14 15 16 17 18 19 20  
21 22 23 24 25 26 27  
28 29 30  
```
Creating an empty file:
```
$ touch hello.txt
```
Displaying content of a file:
```
$ cat hello.txt
```
It is blank. Put some content inside it:
```
$ echo "Hello World" > hello.txt
```
Now try executing `cat` again.

Copying files:
```
$ cp hello.txt hello-copy.txt
$ cat hello-copy.txt
```
Renaming/Moving files:
```
$ mv hello-copy.txt hello-world.txt
$ cat hello-world.txt
```
Deleting files:
```
$ rm hello-world.txt
```
Creating directories:
```
$ mkdir code
```
Removing directories (make sure it's empty):
```
$ rmdir code
```
Changing directories:
```
$ cd code
$ pwd

#### go back to the previous place
$ cd ../
$ pwd
```
Renaming directories:
```
$ mv olddir newdir
```

### UNIX comes with a text editor (VI)
```
vi test.txt
```

[<< Back](https://github.com/leandronsp/endinir/wiki)