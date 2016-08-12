# UNIX CONTROLS

## Where AM I?

    pwd

## Open a directory

    open <percorso>

### Open my dir

    open .

### Open my Desktop profile

    open ~/Desktop

## Directory contents

    ls -alGh

## Help

    <nome comando> --help

or

    <nome comando> -h

## How to open manuals

    man <nome comando>

### Searching in "man":

    /<start writing...>

Use `n` to scroll

## Files / directories permissions : 

| dir  | elsapassioni |   group   |  other   |
|------|--------------|-----------|----------|
|  d   |   rwx        |    r-x    |  - - -   |
|      |              |           |          |


## Change directory

    cd <nome directory> o <percorso directory>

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

### Create a bash profile
    touch .bash_profile

### Read a (bash) file 
    source <filename>
(Write all source if in another dir or `cd` to reach it!)
Also great to 'refresh' the shell

## A few *TIPS*
~ alt+5 (tilde)
` alt+9 (backticks)






