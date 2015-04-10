R make it possible to store your objects in a separate file and afterwords read out of them.

R provides following functions to introduce that behaviour:
- dput/dget
- ddump/source

They enable to store the R specific metadata along with a data itsef, what let us to be much more flexible to manipulate the data set.

#### dput'ed Data sets

    # we create a data object
    > x <- data.frame(a = 1, b="some text")

    # and store it in x.R file
    > dput(x, 'x.R')

    # afterwords we can access it's data
    > dget('x.R')
      a         b
      1 1 some text    


#### dump'ed Data sets
Unlike dput, with dump you can store multiple objects at once.

    # we create our data objects
    > m <- matrix(1:10, nrow=2, ncol=5)
    > y <- c(T, F, T, NA, F)
   
    # and run dump on them
    > dump(c("y", "m"), file="data.R")

    # for the sake of experiment, we remove our objects out of session 
    > rm(y, m)
   
    # and then load them out of our dump file
    > source("data.R")

    # now we have an access to each of dumped objects again
    > y
    [1]  TRUE FALSE  TRUE    NA FALSE
    > m
         [,1] [,2] [,3] [,4] [,5]
    [1,]    1    3    5    7    9
    [2,]    2    4    6    8   10 