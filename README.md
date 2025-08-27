# BBI - Bf Bash Interpreter

BBI is a simple bf interpreter created in Bash as a way to learn some of the basics of Bash scripting, as this is a really simple project to create in any language. It has been been really fun to create it, and it has taken a shorten amount of time as I would have thought (Only one afternoon!).

The interpreter has an array called `stack` and a pointer to the index `stackPointer`. Another array has been created to handle loops, called `loopStack` with a `loopPointer` associated. `loopStack` stores the place where the loop starts. The interpreter executes instructions in a while loop with a instruction counter called `pc`.

One of the most efficient optimizations applied is removing all the unnecessary characters using the `tr` command.

To use the script, type `./bbi [FILENAME]` where `[FILENAME]` is the name of the bf file to be interpreted. There is a debugging mode available with the option `-d` or `--debug`. To see the help, type `-h` or `--help`
