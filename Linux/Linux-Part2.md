### Vi Editor

stands for visual editor that comes with the Unix operating system

Has 2 modes of operation:

- command mode
- insert mode

`vi sample.txt` - creates file sample and opens in vi editor

`vi -R sample.txt` - open file in read only mode

**Editing the file**:

`:q` - to quit from the file

`:wq` - write and quit

`:w` - write

`dd` - to remove a line

`yy` - to copy a file(meand yanking)

`p` - paste a line

`x` - to remove a character

### touch

Its a way to create empty files

touch t1.txt t2.txt

### cat

to create a display the file contents

```note
create: cat > f1.txt
add content
ctrl + d
```

```note
display: cat f1.txt
```

-n & -b are used to display line numbers along with file contents

### rm

stands for remove file, once file if removed it is permanently deleted

`rm t1.txt` - asks for confirmation, if n - no, y - yes

`rm -f t2.txt` - doesn't ask for confirmation and deletes the file forcefully.

`rm -r f1` - if f1 directory is non empty, instead of deleting the subdirectories manually, you can use recursive -r

### cp

copying a file or a directory

`cp f1.txt f1_bkp.txt`

`cp d1/* d1_bkp` - copies all contents of d1 directory to d1_bkp

### mv

moves the file and also for renaming the file

`mv t1.txt d1` - moves t1 file to d1 directory and the source file doesn't exist, that's the difference with cp

### ls

for listing files and directories in the current directory

`ls` - lists all the files and directories in alphabetical order

`ls -r` - lists in reverse alphabetical order

`ls -lr` - long listing

`ls -ltr` - lists in order of the time the files are created

`ls -lrth` - human readable in terms of MB,KB

`ls -la` - shows all files including hidden files

`ls -lrt | grep ^d` - list only the directories
