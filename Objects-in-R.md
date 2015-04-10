All that we have to manipulate in R are called **objects**.

There are following classes of atomic(basic) objects:
- character
- numeric (real number)
- integer
- complex
- logical (true/false)

All that objects can be grouped in a **vector**. And if it is not a *list*, vector should contain objects just of the same class.

Objects in R can have a following attributes:
- names, dimnames
- dimensions(array, matrices)
- class
- length
- user-defined metadata

#### Vector

you can define a vector with a **c** function:

    v <- c("a", "b", "c")
    
    #in order to retrieve first element, we reference to it like that
    > v[1]
    [1] "a"
   
   

#### List

object class *list*, as already mentioned, is able to apply semistructured data

    s <- list(foo = list(1,2,"some text"), bar = c(1.2, 2.3), baz = "just text")
    
    # and we can get each of elements 
    > s[[c(1,3)]]
    [1] "some text"
    #or like
    > s[[1]][[3]]
    [1] "some text"
   

#### Matrix

to define matrix we you function **matrix**:

    m <- matrix(1:10, nrow=2, ncol=5)

and get a following output

         [,1] [,2] [,3] [,4] [,5]
    [1,]    1    3    5    7    9
    [2,]    2    4    6    8   10

we can also provide names for rows and columns of a given matrix:

    dimnames(m) <- list(c("a", "b"), c("c", "d", "e", "f", "g"))
    
    # will bring an output

      c d e f  g
    a 1 3 5 7  9
    b 2 4 6 8 10

we can also use quite intuitive subsetting here, in oder to retrieve a specific value

    # get first row as a vector
    > m[1,]
    [1] 1 3 5 7 9

    # get a second element of the first row
    > m[1,2]
    [1] 3 

    # to get it as a matrix back we set drop attribute to FALSE
    > m[,2, drop = FALSE]
         [,1]
    [1,]    3
    [2,]    4

#### Factor

Factor in R is an construct that helps to extract smth. equal to *enum* in other languages.
if we give it a vector as an argument:

    f <- factor(c("a", "a", "b", "a", "a"))

then we get it vectors arguments labeled as *Levels*:

    [1] a a b a a
    Levels: a b 

#### Frames

Unlike matrices, data frames can store different object classes in each column.
Primarily we use **data.frame** function to define a data frame object.

    f <- data.frame(foo = 1:3, bar = c(TRUE, FALSE, TRUE))

and an output:

      foo   bar
    1   1  TRUE
    2   2 FALSE
    3   3  TRUE 