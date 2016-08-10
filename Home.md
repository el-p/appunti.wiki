# COMANDI UNIX

## Directory in cui mi trovo

    pwd

## Aprire una directory

    open <percorso>

Ad esempio, per aprire la directory in cui mi trovo:

    open .

Per aprire il Desktop del mio profilo:

    open ~/Desktop

## Come vedere il contenuto di una cartella:

    ls -alGh

## Vedere l'help:

    <nome comando> --help

oppure:

    <nome comando> -h

## Come vedere il manuale di un comando

    man <nome comando>

## Ricerca di una parola nel "man":

    /<parola parziale>

Usare `n` per scorrere tra i risultati

## Permessi dei file / directory: 

| dir  | elsapassioni |   group   |  other   |
|------|--------------|-----------|----------|
|  d   |   rwx        |    r-x    |  - - -   |
|      |              |           |          |


## Cambiare directory:

    cd <nome directory> o <percorso directory>

## Creare una directory:

    mkdir <nome directory>

### Create una catena di directory

    mkdir -p <nome1>/<nome2>/<nome3>/...

### Creare una serie di directory nella stessa cartella

    mkdir -p <nome cartella>/{cartella1,cartella2,cartella3}

### Rimuovere una directory
    rm -rf <nome directory>
### Rimuovere un file
    rm <Percorso del file>



