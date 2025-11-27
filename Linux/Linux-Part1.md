### Linux Distributions

Different types/flovours of operating systems in Linux are called as **Linux Distributions/Distro**

- Ubuntu
- Debian
- Red Hat
- Fedora
- Open SUSE
- Cent os

### mkdir

stands for make directory, used to create directories

Ex: mkdir country

`mkdir d1 d2 d3` - to create multiple directories

`mkdir country/states/districts` - gives an error saying No such file exists, cause linux will first create subdirectory districts and checks if its parent directory exists or not, so use **-p**.

`mkdir -p country/states/districts` - will create parent directory first

### rmdir

stands for remove directory

Ex: rmdir d1

`rmdir d1 d2 d3` - removes multiple directories if they are empty

`rmdir country` - if country directory is non empty, it gives error saying **Failed to remove country, directory is not empty**

`rm -rf country` - removes sub directories first, stands for forceful recursion

### pwd

stands for print working directory, displays the location where you currenty working on

Ex : pwd

`/home/ralishetty/Desktop`

### cd

stands for change directory, if you want to move from one directory to another

`cd ..` - goes to parent directory

`cd .` - current directory

`cd or cd -- or cd ~` - goes to home directory

`cd /` - goes to root directory

### man & help

man stands for manual which is a reference book for linux commands

Ex: man rm

help will give crisp and clear things about the cmd in the terminal itself

Ex: ls --help

### history

history cmd will list all the cmds that are executed by us and associated with ordered numbers

Ex: !15 - it will search from the bottom and execute the corresponding cmd

`history 10` - gives last 10 cmds

`history -c` - clear the history

`ctrl + l` - shortcut for clear screen
