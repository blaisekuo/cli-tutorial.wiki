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

### To gain CLI access, use a terminal program

* terminal
* term
* xterm
* secure shell (remote)

## Shell variants

The terminal program will run a scripting language such as **Bash** and provides the user a prompt, where commands can be typed in and executed. 

A scripting language is similar to other programming languages like C or Python, but oriented for operating system use.

Other variants: **sh**, **csh**, **tcsh**. Windows has **basic**, **visual basic**, and **powershell**.


## Some references

As MQ students we have access to Safari Online, which has the O'Reillly in a nutshell books, good references for the stuff we'll cover here.

https://learning.oreilly.com/accounts/login/

These books in particular:

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/unixnut.jpg width = 250>

https://learning.oreilly.com/library/view/unix-in-a/0596100299/

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/bash.jpg width = 250>

https://learning.oreilly.com/library/view/bash-cookbook/0596526784/

## Demo time

Start the terminal and/or a shell session on a remote machine.

My laptop has Windows 10, so to support some unix tools, I have Cygwin installed

It has bash shell and has ports of common unix/linux programs, like openssh.

Get it here:

https://www.cygwin.com/

You can also get an X windows environments from cygwin, i's like Xquartz on a Mac. But it's not my first preference if I need an X session.

We'll use my cygwin and ssh to login to another machine called astrolab to do the demo on a linux server.

`ssh blaise@astrolab`

we get:

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/firstlogin.png width = 600>

`blaise@astrolab:~$`

The line basically tells you:

who you are - **blaise**
what your computer you're on - **astrolab**
and what directory you're in - **~**

type in: ~

>`blaise@astrolab:~$ ~` \
`-bash: /home/blaise: Is a directory`

We see that ~ is /home/blaise

### your first command

>`ls` \
`ls ~` \
`ls /`


>`blaise@astrolab:~$ ls -1 /`

Thats a one (1), not the letter (L). The one (1) tells **ls** to list in one column.

A Unix file system is layed out starting from /, so the above command lists the files and directories at the top of the tree.

The Windows/DOS equivalent is

>`dir c:\`

Some clarification in Unix and Linux.

Unix is an operating system created by AT&T bell labs. Mac OS X is based in the Unix variant BSD, developed at UC Berkeley.

Originally, Unix ran on expensive or not easily obtainable computer architecture. So Linux came around as a port of Unix that ran on x86 based machines. Most personal computers are based on x86 architecture that are easily bought. Servers today that run the internet, databases, "the cloud" are based on clusters of x86 machines and almost all run Linux.

We get the following:

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/lsroot.png width = 600>

There are some important directories found at the top of tree. These come with your Unix or Linux installation.

>`/boot - modules needed to boot` \
`/bin - unix system commands - short for binaries, executable software` \
`/dev - addresses for your computer's hardware` \
`/etc - configuration files for the software on your system` \
`/home - home directories for users` \
`/lib - libraries for software` \
`/lib64 - 64 bit libraries` \
`/mnt - mount location - pluggin in a usb stick usually shows up here` \
`/opt - usual location for user installed software` \
`/proc - no need to look here` \
`/root - home directory for the superuser` \
`/sbin - system binaries - things that will royally break your computer if you're not careful` \
`/tmp - temporary directory, typically gets cleared on reboots` \
`/usr - another location for user installed software` \
`/var - log file subdirectory usually found here` \

## Let's look at bin and some special characters

>`cd /bin` 

We use **cd** here another command that stands for change directory.

`ls .` 

. refers to the current directory, this lists the contents of bin

`ls ..` 

.. refers to the parent directory, the parent of /bin is / and we get a listing of the top of the tree

`ls g*` 

`*` is the wildcard character. This lists all the files in the current directory that start with g

`ls g<tab> <tab> ` 

pressing the `<tab>` key once tries to complete the executable command you're trying to type. If there's more than one possibile command, pressing `<tab>` twice lists all the options.

## How do you know which files are executable, or writeable?

Check the permissions using the ls command:

>`ls -l grep`

This thime that is the letter (L), which is an option for long list format.

>`-rwxr-xr-x 1 root root 215360 Jan 24  2017 grep`

rwx r-x r-x lets you know the permission for 3 different sets of users. The leftmost is the file owner, the first "root" in the line. The middle is the file owner's group, in this line that's the second "root". The right most is everyone on the system.

r, w, x have numeric weights.

>`r - 4`\
`w - 2`\
`x - 1`

>`chmod 644 grep`

The above command will make the grep binary not executable, only giving read permissions and write to the file owner. However, as the user blaise, the system looks up whether I have writable permission on the file grep. In this case only the root user has that permission, so the command will fail.


## Lets use the grep command in another example

>`ls -lh | grep grep`

There's a new option we're using with **ls**.

### help

If you want to quickly see what options are available, many commands have a **--help** option that gives more information on the available options.

>`ls --help`

we see that **-h** is described as:

>`  -h, --human-readable       with -l and/or -s, print human readable sizes (e.g., 1K 234M 2G)`

Note the difference with one - versus two --. Two -- is always followed by a word instead of a letter. Switches and Options usually have a mapping for both.

### the pipe - |

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/lead-pipe.jpg width = 300>

When running a command such as **ls -lh** the output stream goes to the default output device, in this case the computer screen. But you can use the pipe character **|** to redirect the output elsewhere, such as another command. So:

>`ls -lh | grep grep`

redirects the file listing of ** /bin ** to the grep command. You can string together multiple pipes into multiple commands:

>`ls -lh | grep grep | mail -s "globally search a regular expression and print" blaise@mq.edu.au`

## man

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/man.jpg width = 300>

What does grep do? The **man** command can be used to find out.

>`man grep`

>       grep, egrep, fgrep, rgrep - print lines matching a pattern

So what we accomplished was listing all the files in **/bin**, redirecting the output to **grep** to only list lines where the "grep" pattern exists.

Another set of important character for redirecting input and output are < > and >> 

Example, we can output the command we ran earlier to a text file:

>`echo "These are grep commands" > /tmp/grepcommands.txt` \ 
`ls -lh | grep grep >> /tmp/grepcommands.txt`

The > symbol overwrites or starts a new file. The >> symbol appends to the end. 

## PATH, how does the system know where to looks for executable binaries?

use the **env** command to show your session's environment variables

>`env`

Let's clean up the output a little:

>`env | grep -v COLORS`

We are interested in the one for PATH=

This is a variable which you can reference by prefixing it with a **$** in this way:

>`echo $PATH`

Which outputs:

>`/home/blaise/gems/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games`

The system knows to run any commands in one of these directories without you having to type out the whole path.

## What if you want to add a new location to your path?

You can do it for your session, but the changes will get flushed once you close your session.

>`PATH=/tmp:$PATH`

If you want the change to be permanent, go to the home directory and edit one of the hidden files. Hidden files are prefixed by a period.

use your favorite editor to view the file .bashrc in your home directory:

>`vi ~/.bashrc`

and modify the line that starts with:

>`export PATH=`

## Other useful commands for status, system 

When you first log into a system, whether it's a computing cluster, observing workstation or a container, you'll want to know a few things.

>`hostname`

returns the name of your computer, sometimes it's not set up correctly.

> `uname -a`

Give your information on your operating system. 

>`pwd`

Tells you what directory you're in. In case it's not printed on the prompt.

>`whoami`

Tells you who you are

>`who`

Tells you who else is logged on the machine.

>`which who`

If you need to know where the command you're running from is located, use the which command.

>`ps -ef`

Now you may want to know what other programs are running on the computer. This command lists processes by user and job number.

or

>`top`

To see what processes are eating up cpu and memory in real time.

>`df -h`

To see how much storage for each mounts on your computer

## key combinations

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/konami.jpg width = 300>

Some shortcuts and tricks to make your life easier on the command line.

Bash keeps track of your previous commands. Use "up arrow" key to see previous commands. Keep pressing the key for older commands.

Type:

>`history`

To see a list of your previous commands type.

>`! #id_number`

To jump and run a certain command.

The interrupt signal:

>`<Ctrl>-C`

Has different behaviors. Usually you use it to stop a running program to get your terminal back. You can also use it to abandon a a long command you typed in.

End of transmission:

>`<Ctrl>-D`

Some commands like "at" or "cron", when executed are open for character input, but don't continue or terminate when you press "enter". use `<Ctrl>-D` instead.

>`&`

The ampersand **&** is particularly useful when you're launching a gui and you would like to get your terminal back.

### For linux machines, virtual consoles

There is another combo 

>`<Ctrl>+<Alt>+F number`

 that lets you access other consoles. 

## Useful commands for managing files on the filesystem or network

>`cp`

>`mv`

>`rsync`

These particular ones are about manipulating files from one location to another and thus take two arguments. First the source, then the destination.

For example:

Download this book:

>`wget https://raw.githubusercontent.com/blaisekuo/cli-tutorial/master/animalfarm.txt` \

>`cp /home/blaise/animalfarm.txt /tmp`

This copies the file animalfarm.txt to the /tmp directory.

If you leave out the source directory, the command tries to look for the file animalfarm.txt in the current directory.

## More advanced usage

Since bash is a programming language, you can incorporate things like loops and if else statements in the command line to accomplish tasks

Download an archive file of the sample directory:

>`wget -o grating_fits.tar.gz https://cloudstor.aarnet.edu.au/plus/s/PK5rzIEBe0cCRnz/download`

That's the letter O, not the number 0.

We extract the same directory using the tar command:

>tar xvfz grating_fits.tar.gz 

>`cd grating_fits` \
` for i in `ls`; do mv $i ${i%s}; done`

Note that there should be a character around the ls called a backtick `ls`.

This is a for loop that changes the fits files in a certain directory from *.fits to *.fit

## Looking at data, processing files for information: sed, awk

**sed** and **awk** are commands for parsing data and patterns

We can look at one of my fits files for a peek at the headers.

Most of the data in the fits file are byte values, but there's headers that are in there in ascii, so we can use the strings command to look for them. We pipe the output to sed to add a new line character so we can easily read the data.

>`strings grating1.fits | sed 's/\//\n/g' -`

The **strings** command looks for strings in the fits file and pipes the output to **sed**. The - at the end tells **sed** to do it's magic from the input stream. Instead of -, you can also provide a filename. **sed** applied the regular expression, or regex for short:

>`'s/\//\n/g'`

to the file stream. This says search (s) for `/` in the stream and replace it with `\n` and do it for all occurrences (g).

Lets do a simpler exampler. Now lets say, your supervisor banned the letter N. 

<img src=https://github.com/blaisekuo/cli-tutorial/blob/master/Nban.png width = 550>

To comply, we can use **sed** to remove lowercase and uppercase N from literature with sed

>`sed 's/[nN]//g' animalfarm.txt`

Save the censored file to another file.

>`sed 's/[nN]//g' animalfarm.txt > aimalfarm.txt`

View the file with the **head** or **tail** command:

>`tail aimalfarm.txt`

Check fidelity with various commands: **wc**, **diff**, **cmp**, **md5sum**

For data with patterns, awk can be used to parse through the data. We take a look at a csv file of TESS target of interests. Rather than typing out the whole filename, use tab completion to fill in the rest of the filename your downloaded:

>`mkdir TESS` \
>`cd TESS` \
>`wget https://archive.stsci.edu/hlsps/tess-data-alerts/hlsp_tess-data-alerts_tess_phot_alert-summary-s01+s02+s03+s04_tess_v9_spoc.csv` \
>`awk -F, '{print $2 "\t\t" $6}' hlsp_tess-data-alerts_tess_phot_alert-summary-s01+s02+s03+s04_tess_v9_spoc.csv | sort -k 2 | less`

## Automation at and cron

Sometime people like to do their target releases during the work day in the US, which is inconveniently in the middle of the night in Australia. So you may want to automate the download while you sleep.

You can use **at** to run a command or script at a later time.

For example:

>`at now + 5 hours`

Enter the command you want to run:

>`wget https://archive.stsci.edu/hlsps/tess-data-alerts/hlsp_tess-data-alerts_tess_phot_alert-summary-s01+s02+s03+s04_tess_v9_spoc.csv`

Then

>`<Ctrl-D>`

You can check your queued job that will run 5 hours from now:

>`atq`

If you would like to run the job on a schedule. Say at midnight every night, set up a cronjob.

To see your cron jobs:

>`crontab`

## Monitoring in real time

There's two things you can do, depending on whether you're watching a file or using a program.

For files, you can continuously watch the end of a something like a log file with the **tail** and -f option:

>`tail -f /var/log/auth.log`

To monitor with a command, use **watch**

>`watch -d "ls /tmp"

## Other useful shell tools

**screen** is particularly useful if you're on a command line system with limited sessions. You can use it to background and forground 

**cluster shell** for commanding nodes in a cluster in parallel.

## Learn to use a text editor

**vi**

**emacs**

**nano**

## Administration - modifying your system

Eventually you are going to want to install programs from packages on your system

You'll first need elevated privileges, either with sudo or or knowing the root password.

>`sudo apt-get install ssh` \

or

>`su -` \
>`apt-get install ssh`

For Debian based **apt-get** for Redhat based **yum**

If you mainly work with python, you can also use **pip** or **conda** in an Anaconda installation.