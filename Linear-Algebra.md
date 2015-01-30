Linear Algebra currently supports two basic classes: Matrix and Vector.
These classes are used to perform all matrix and vector math.

#Matrix
A matrix must be initialised with an element type. This type has to conform to the FullMathValue protocol. This means it must support all basic functions like +, -, /, ** (power operator), Equatable, Comparable. See the Math page for more info on additional protocols.

##Init
There are several ways to initialise a Matrix. The most common way is to initialise from an Array.
```swift
// 2x3 matrix of inferred type Int
let A = Matrix([[1, 2, 3], [4, 5, 6]])

// 2x3 matrix of type Double, both ways give the same result
let B = Matrix([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
-- or --
let B = Matrix<Double>([[1, 2, 3], [4, 5, 6]])
```
Matrices can also be initialised by using an array literal, but the type of the variable must be known to be Matrix.
```swift
var A: Matrix<Int> = [[1, 2, 3], [4, 5, 6]]
// A is now known to be of type Matrix<Int>
A = [[7, 8], [9, 10]]
```