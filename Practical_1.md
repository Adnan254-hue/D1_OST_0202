# Practical 1
## Linux Command Line File - Operations, Navigation, Permissions
### File Operations 
* ***NIMS***
    *  **CSE**
        *   *Data.sh*
       * **D1**
           *  *Data.txt*
 # OPERATIONS:            
````bash             
/~>cd Desktop
/Desktop> mkdir NIMS
/Deshtop> cd NIMS
/NIMS> mkdir CSE
/NIMS> cd CSE
/CSE> touch Data.sh
/CSE> mkdir.D1
/CSE> cd D1
/D1> touch Data.txt
/D1> echo hello world> Data.txt
/D1> cat Data.txt
     hello world (OUTPUT)
/D1> echo Hii>>Data.txt
/D1> cat Data.txt
     hello world
     Hii (OUTPUT)
````
# NAVIGATION:
~~~~ bash
/D1>cd ../../../..
/~> cd Desktop
/Desktop> cd NIMS/CSE/D1
/D1> cd ..
/CSE> cd D1
/D1> ls
    Data.sh Data.txt
~~~~
# PERMISSION:
~~~~ bash
/Desktop> touch script.sh
/Desktop> vim script.sh
## inside Vim
## Emter I to insert
## echo Hello world---To write inside the sh file
## click esc --- To exit Insert mode
## enter :wq --- To exit Vim
/Desktop> chmod +x script.sh
/Desktop> sh script.sh
## To see what the content was written in sh file
    Hello World (OUTPUT)
/Desktop> cat script.sh
## To see entire thing written inside sh file
    echo Hello World
~~~~
