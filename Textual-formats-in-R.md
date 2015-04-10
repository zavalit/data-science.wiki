Besides of standard text formats as csv and txt, R provides it's own text formats that are introduced by following functions:
- dput/dget
- ddump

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


