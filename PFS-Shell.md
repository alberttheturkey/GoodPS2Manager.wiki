PFS Shell is a CLI application that's used for building and maintaining PFS hard drives

It can be found here https://github.com/ps2homebrew/pfsshell

The code for PFS Shell mainly consists of 4 files

Shell.c
This file contains the functions called for the shell itself, it has a bunch of command functions, and some functions to run the shell loop
All the commands available can be found in here and exact code for what is done on each command is stored here

Hl.c
This file is a lower level logic file, it contains all the methods that Shell.c runs in order to perform each operation. Functions such as mkpfs, copyto, copyfrom, and ls are all stored here

ioman_adapter.c
This file is the adapter for IOManX
