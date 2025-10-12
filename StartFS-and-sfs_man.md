## Overview :

- StartOS has its own custom filesystem called StartFS (SFS in short)
- It is a simple, very lightweight filesystem capable of storing upto 64 files.

### Important Notes : 

1) If you created a new virtual hard disk, or the one coming with the source code doesn't get mounted, run `sfs_format(0)` before `sfs_init(0)` in `_start()`.
2) The filesystem is not great or advanced. It is basic, sturdy, and stable. Supports files and directories.
3) I am not responsible for losing data from the virtual hard disk.

## sfs_man : 

- In order to make the filesystem more usable, and achieve transferring files, I have created a program called `sfs_man.c` in the root directory of the project. It allows you to get info about the filesystem, transfer files to and from the disk, format the disk, list all files and delete a file (To create a file, just create it on your system, and import it to the disk.)

### Compilation : 

- [ ] `gcc -o sfs_man sfs_man.c`
> **Note :** You can also use clang. Add this to your shell's _PATH_ to access it easily.

### Commands :

- `format` : Format the VHD with StartFS
- `info` : Show filesystem statistics
- `list` : List all files
- `mkdir <path>` : Make a directory
- `import <src> <dst>` : Import file from host to StartFS
- `export <src> <dst>` : Export file from StartFS to host
- `delete <file>` : Delete file from StartFS
- `help` : Show this exact same help menu.