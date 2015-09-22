# The SGFY Language

The language is designed to work similar to brainfuck in that you control a "cursor" and will edit values at the current position whenever performing any operations. Unlike brainfuck, SGFY uses a 2-dimensional array to store values meaning one can move both left and right but also up and down. The current size of the workspace is 128x128 with the each axis wrapping around itself. The language also has a few extra manipulation options and will likely get many more in the future.  

The following work just like brainfuck:
* + increments the current value
* - decrements the current value
* > moves the "cursor" to the right
* < moves the "cursor" to the left
* , reads user input from the terminal
* . prints the current value to the terminal
* [ is the start of a loop (skips if current value is !0)
* ] is the end of a loop (jumps back if current value is !0)


The following are SGFY constructs:
* ^ moves the "cursor" up
* \ moves the "cursor" down
* # moves the "cursor" to 0,0
* ? sets the current value to a random number (seeded by system time)
* = takes the derivative in respect to x (all values are set to 0 except for 'x' which is set to 1)
* @ changes what is output when using '.' (two modes exist: char mode and int mode)
* ~ is the exit character (this interpreter uses this to exit out of live mode)
* | copies the value directly above the cursor
* } copies the value directly left of the cursor
* & integrates the value (current value * 'x' + 'c' except if current value is x, in which case current value/2 * x^2 + c)


The following are ideas for SGFY constructs:
* If statements (like loops but the equivalent to ']' won't loop)
* Third dimension