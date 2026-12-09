################
# MISSION 0x08 #
################

## EN ##
The user victoria has left her password in a file in which the owner is the user violin. 

## ES ##
La usuaria victoria ha dejado su password en un fichero en el cual el propietario es el usuario violin.

Respuesta
En este ejercicio usaremos el comando 
find / -type f -user violin 2>/dev/null
 
eleanor@venus:~$ find / -type f -user violin 2>/dev/null 
/usr/local/games/yo
eleanor@venus:~$ cat /usr/local/games/yo 
pz8OqvJBFxH0cSj

