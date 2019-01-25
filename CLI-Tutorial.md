## Terminology

CLI - command line interface, can also stand for command language interpreter

Referred to as shell, terminal, bash, prompt

## Computer basics:

### Kernels and Shells 

When you turn on a computer, one of the first thing it loads is the kernel. It is the core, that connects to the actual hardware.

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/kernel.jpg width=250>

Surrounding the kernel is the shell. The shell is the interface to the outside world and provides a layer of protection to the kernel.

## There are multiple types of shells.

### GUI or Graphical User Interface

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/macosx102.png width = 400>

### CLI or Command Line Interface

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/linux.png width = 500>

### VUI or Voice User Interface

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/voice.png width = 500>

## The command line interface

Why use the command line at all?

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/unleash.jpg width = 500>

* enables automation with scripts, called running a batch process
* facilitate remote access
* pipe data and commands between programs
* monitor process and progress
* dig into your computer's state and resources
* allows more dynamic use of your computing resources

### downsides:

* running multiple sessions is limited in a true CLI shell
* dependent on keyboard (not idea for tablet users)
* learning curve is higher

### on most computers, to gain CLI access, use a terminal program

* terminal
* term
* xterm
* secure shell (remote)

## CLI variants

The terminal program will run a scripting language such as **Bash **and provides the user a prompt, where commands can be typed in and executed. A scripting language is similar to something like C or Python, but oriented for operating system use.

Other variants: sh, csh, tcsh. Windows has basic, visual basic, and powershell.


## Some references

As MQ students we have access to Safari Online, which has the O'Reillly in a nutshell books, good references for the stuff we'll cover here.

https://learning.oreilly.com/accounts/login/

These books in particular:

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/unixnut.jpg width = 150>

https://learning.oreilly.com/library/view/unix-in-a/0596100299/

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/bash.jpg width = 150>

https://learning.oreilly.com/library/view/bash-cookbook/0596526784/

##Demo time

Start the terminal and/or a shell session on a remote machine.

My laptop has Windows 10, but to support some unix tools I like to use, I have Cygwin installed, which lets me use a bash shell and has ports of common unix/linux programs, like openssh.

Get it here:

https://www.cygwin.com/

You can also get an X windows environments from cygwin, i's like Xquartz on a Mac. But it's not my first preference if I need an X session.

We'll use my cygwin and ssh to loginto another machine called astrolab to do the demo on a linux server.

`ssh blaise@astrolab`

we get:

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/firstlogin.png width = 600>

`blaise@astrolab:~$`

~ is a special character for your home directory

The line basically tells you:
who you are - bliase
what your computer you're on - astrolab
and what directory you're in - ~

type in: ~

`blaise@astrolab:~$ ~` \
`-bash: /home/blaise: Is a directory`

We see that ~ is /home/blaise

### your first command

`ls` \
`ls ~` \
`ls /`

>
`blaise@astrolab:~$ ls /`\
`backup  etc             lib         mnt       root  sys  vmlinuz`\
`bin     home            lib64       opt       run   tmp  vmlinuz.old`\
`boot    initrd.img      lost+found  ownCloud  sbin  usr`\
`dev     initrd.img.old  media       proc      srv   var`

>
blaise@astrolab:~$ ls -1
Desktop
Documents
download
Downloads
gems
history.txt
koinani
mosquitto-repo.gpg.key
Music
ownCloud
Pictures
pisetup
pisetup.tar.gz
Public
raimeister.github.io
Release.key
Systemic.tar
Templates
Videos

