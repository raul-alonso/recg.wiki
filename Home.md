Welcome to the recg wiki!

The package currently doesn't install with the instructions from the readme. To have it work on RStudio (Version 0.99.486), I did the following (the variable $GITCLONE represents the path where you cloned the repository):

1. install the `devtools` library
1. load it: `library(devtools)`
1. clone the github repository
1. move to it on your local machine: `cd /recg/RECG/src`
1. remove the binary code `rm *.o *.so`
1. from R, execute:
     - `setwd($GITCLONE/recg/RECG)`
     - `devtools::install(local = FALSE)`
     - `library(RECG)`