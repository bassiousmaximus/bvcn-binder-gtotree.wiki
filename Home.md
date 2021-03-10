
Initially forked from [here](https://github.com/binder-examples/conda). Thank you to the awesome [binder](https://mybinder.org/) team!

[![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/bassiousmaximus/bvcn-binder-gtotree/master?urlpath=lab)

**Gustavo A. Ramírez**<br />
email: ramirezg@westernu.edu<br />
Twitter: @zombiephylotype<br />
https://orcid.org/0000-0001-8122-4898 <br />

## Using the command line
Here we will "demystify" the command line. Getting everyone on board with the proper software and data for a bioinformatics course is one of the most difficult part of teaching it. Fortunately for us, we will run our work using virtual "instances" access through binders. This will safe tons of time that is usually allocated to getting everyone's software (hardware dependent usually) to access and run commands from a terminal screen. The instance places us all individually on a small allocation of computer space/time that we access remotely use as our work space. 

# Binder
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bassiousmaximus/bvcn-binder-lesson1/HEAD?urlpath=lab)

Just click the launch/binder icon and enter a fully-functional UNIX working environment! -fyi: it may take a few mins to load... When it does, scroll to the bottom and click on the $_Terminal icon to start a terminal window. This is your work environment :)


## 1. Your first terminal command!


<details>
<summary> Listing files and directories </summary>
<br>
This command <strong>lists files and folders</strong> at the location where it is executed. 
<br><br>

copy and paste (or type) the command below into your terminal screen. press enter.
```{!, cache=TRUE}
ls
```

Unix core commands can do much more.  They can be ran with "arguments" in the following way: command argument.

Try this:

```{!}
ls -l
```
Your files are listed in alphabetical order...

Here: 
```{!}
ls -lS
```
your files are sorted by size!

for a full description of the possible arguments used with the core command "ls" try the following:
```{!}
ls --help
```
... Quite an extensive list!... scroll up and down... don't shy...


To clear your screen simply type: 

```{!}
clear
```

and, of course, just out of curiosity, try: 

```{!}
clear --help
```
...huh...

and clear again:

```{!}
clear
```


Take home here: <strong>Any command in a Unix system will work like this...</strong>. The more familiarized that you get with the "command argument" format, the easier time you'll have navigating through directories and executing Unix programs through the shell!


</pre>
</details>

