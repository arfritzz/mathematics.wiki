### Definition

* A finite ordered list (sequence) of elements
* A way to store several values into a single value
* used when you know exactly how many values you want to combine and its type depends on how many components it has and the types of the components

### Types

* n-tuple 
    * sequence of n elements were n is a non-negative integers

### Properties
1. A tuple may contain multiple instance of the same element
2. Tuple elements are ordered
3. A tuple has a finite number of elements

## Tuples as functions
* If dealing with sets, an n-tuple can be regarded as a function, F, whose domain is the tuple's implicit set of element indicies, X, and whose codomain, Y, is the tuple's set of elements formally
    (a1, a2, ... an) = ( X, Y, F)

where 
* X = {1,2,...n} ={ i a natural | 1 <= i <= n}
* Y = {a1, a2, ... , an}
* F = {(1,a1), (2,a2), ... , (n,an)}

### Works cited
1. [pg. 21 learn you a haskell](http://learnyouahaskell.com/learnyouahaskell.pdf)