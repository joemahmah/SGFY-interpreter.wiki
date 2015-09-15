# The SGFY Language

The following work just like brainfuck:
* + increments the current value
* - decrements the current value
* > moves the "cursor" to the right
* < moves the "cursor" to the left
* , reads user input from the terminal
* . prints the current value to the terminal
* [ is the start of a loop (skips if current value is !0)
* ] is the end of a loop (jumps back if current value is 0)

The following are SGFY constructs:
* ^ moves the "cursor" up
* \ moves the "cursor" down
* # moves the "cursor" to 0,0
* ? sets the current value to a random number (seeded by system time)
* = takes the derivative in respect to x (all values are set to 0 except for 'x' which is set to 1)
* @ changes what is output when using '.' (two modes exist: char mode and int mode)
* ~ is the exit character (this interpreter uses this to exit out of live mode)