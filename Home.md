# UNIX CONTROLS

## Where AM I?

    pwd

## Open a directory

    open <directoryPath>

### Open my dir

    open .

### Open my Desktop profile

    open ~/Desktop

## Directory contents

    ls -alGh

## Help

    <commandname> --help
    <commandname> -h

## How to open manuals

    man <commandname>

### Searching in "man":

    /<start writing...>

Use `n` to scroll

## Files / directories permissions : 

| dir  | elsapassioni |   group   |  other   |
|------|--------------|-----------|----------|
|  d   |   rwx        |    r-x    |  - - -   |
|      |              |           |          |


## Change directory

    cd <directoryname> o <directorypath>

## Create a directory

    mkdir <nome directory>

### Create a series of directories
    mkdir -p <nome1>/<nome2>/<nome3>/...
### Create a series of directories in the same one
    mkdir -p <directoryname>/{dir1,dir2,dir3}
### Delete a directory
    rm -rf <directoryname>
### Delete a single file
    rm <filesource>

## Create a shortcut

    alias <myshortcut>="command [OPTIONS]"

Es.
    alias ll="ls -alGH" 

## Save shortcuts (bash)
    open .bash_profile
Write
    alias <myshortcut>="command [OPTIONS]"
Save (TextEdit)

### Create a bash profile (create a file *.*)
    touch .bash_profile <fileName>

### Read a (bash) file 
    source <filename>
(Write /path when you're not in the same file dir or `cd` to move in it)
Also great to 'refresh' the shell quickly ;)

## A few *TIPS*
~ alt+5 (tilde)
` alt+9 (backticks)






