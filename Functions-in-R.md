Function is also an object class. 

A simple R function, that executes to addition of 2 values can looks like this:

    add <- function(x,y){
        x+y
    }

    > class(add)
    [1] "function"

Functions in R don't have any **return** statement, it simply always returns what ever the last expression was. 

    > add(2,3)
    [1] 5


R function uses *lexical* scoping. It looks for a definition of each free variable in set of defined  environments, from parent to parent from parent environment until it reaches the empty environment, that doesn't have any parent.

you can take a look on existing environments with a *search()* function:
    
    > search()
    [1] ".GlobalEnv"        "package:stats"     "package:graphics"
    [4] "package:grDevices" "package:utils"     "package:datasets"
    [7] "package:methods"   "Autoloads"         "package:base"

 

