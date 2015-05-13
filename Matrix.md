A matrix must be initialised with an element type. This type has to conform to the MatrixCompatible protocol. This means it must support all basic functions like +, -, /, ** (power operator), Equatable, Comparable. See the [[Math page|Math]] for more info on additional protocols.

# Init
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
You can construct an empty matrix of a certain type like this:
```swift
let A: Matrix<Double> = Matrix()
-- or --
let A = Matrix<Double>()
```

Note that **for high performance applications the initialisers using a flat elements list should be used**. Otherwise the given nested array must be flattened out for the matrix' inner structure. For small matrices however the nested array form is usually clearer.

### init(elementsList: [T], rows: Int)
Initialises the matrix with the given number of rows. The matrix is filled from left to right, top to bottom, using the elements in the given elements list. The number of elements in the list must be a multiple of rows, otherwise an exception will be raised.
```swift
// Inferred matrix type Int
let A = Matrix(elementsList: [1, 2, 3, 4, 5, 6], rows: 2)
// 1  2  3
// 4  5  6
```

### init(elementsList: [T], columns: Int)
Initialises the matrix with the given number of columns. The matrix is filled from left to right, top to bottom, using the elements in the given elements list. The number of elements in the list must be a multiple of columns, otherwise an exception will be raised.
```swift
// Inferred matrix type Int
let A = Matrix(elementsList: [1, 2, 3, 4, 5, 6], columns: 2)
// 1  2
// 3  4
// 5  6
```

### init(dimensions: Dimensions, generator: (Index) -> T)
Initialises the matrix with the given dimensions using a generator function. The generator function accepts an Index and returns an appropriate value. The index's rows and columns start with 0. The type can be explicitly set or can be inferred from the generator's return type. See the [[Dimensions|Dimensions]] page to learn more about how to initialise Dimensions.
```swift
// 2x3 matrix of inferred type Int, since the type of Index.row and Index.column are Int
let A = Matrix(dimensions: Dimensions(2, 3), generator: { $0.row * $0.column })
// 0  0  0
// 0  1  2
```
Note that the generator is the final parameter, so a trailing closure can be used as well.

### init(size: Int, generator: (Index) -> T)
Initialises a square matrix using a generator function. The generator function accepts an Index and returns an appropriate value. The index's rows and columns start with 0. The type can be explicitly set or can be inferred from the generator's  return type.
```swift
// 2x2 matrix of inferred type Int, since the type of Index.row and Index.column are Int
let A = Matrix(size: 2, generator: { $0.row * $0.column })
// 0  0
// 0  1
```
Note that the generator is the final parameter, so a trailing closure can be used as well.

### init(symmetrical elements: [T])
Initialises a symmetrical matrix with the given elements. The size of the matrix equals (elements.count + 1)/2, so the number of elements should be odd, otherwise the last element won't be used. The type can be explicitly set or can be inferred from the elements type.
```swift
let A = Matrix(symmetrical: [1, 2, 3])
// 1  2
// 2  3
```

### init(filledWith element: T, dimensions: Dimensions)
Initialises a matrix with the given dimensions filled with the given element. The type can be explicitly set or can be inferred from the element type. See the [[Dimensions|Dimensions]] page to learn more about how to initialise Dimensions.
```swift
let A = Matrix(filledWith: 3, dimensions: Dimensions(3, 2))
// 3  3
// 3  3
// 3  3
```

### init(filledWith element: T, size: Int)
Initialises a matrix with the given size filled with the given element. The type can be explicitly set or can be inferred from the element type.
```swift
let A = Matrix(filledWith: 3, size: 2)
// 3  3
// 3  3
```

### init(identityOfSize size: Int)
Initialises an identity matrix of the given size. This is a matrix filled with 0, but with 1 on the main diagonal. The type should be explicitly set.
```swift
let A = Matrix<Int>(identityOfSize: 3)
// 1  0  0
// 0  1  0
// 0  0  1
```

### init(diagonal: [T])
Initialises a square matrix with the given diagonal elements. The type can be explicitly set or can be inferred from the diagonal elements. The size of the matrix equals the length of the given diagonal Array.
```swift
let A = Matrix(diagonal: [1, 2, 3])
// 1  0  0
// 0  2  0
// 0  0  3
```

## Generating Random Matrices
There are multiple ways of generating random matrices. The shortest forms require an explicit specification of the type of the matrix.

### init(randomWithDimensions dimensions: Dimensions)
Creates a random matrix with the given dimensions. You need to specify the type of the matrix explicitly.
```swift
// A random 2x6 Float matrix
let A = Matrix<Float>(randomWithDimensions: Dimensions(2, 6))
-- or --
let A: Matrix<Float> = Matrix(randomWithDimensions: Dimensions(2, 6))
```

### init(randomWithSize size: Int)
Creates a random square matrix with the given size. You need to specify the type of the matrix explicitly.
```swift
// A random 5x5 Float matrix
let A = Matrix<Float>(randomWithSize: 5)
-- or --
let A: Matrix<Float> = Matrix(randomWithSize: 5)
```

### init(randomWithDimensions dimensions: Dimensions, intervals: ClosedInterval<T.RandomIntervalType>...)
Creates a random matrix with the given dimensions. The generated values will lie in the given interval. You should only use multiple intervals if you want to generate a random Complex matrix. The first interval then specifies the interval for the real part, the second specifies the interval for the complex part. The intervals should be of type Double. You need to specify the type of the matrix explicitly.
```swift
// A random 2x6 Float matrix whose values lie between -10 and 10 (both values included)
let A = Matrix<Float>(randomWithDimensions: Dimensions(2, 6), intervals: -10...10)
-- or --
let A: Matrix<Float> = Matrix(randomWithDimensions: Dimensions(2, 6), intervals: -10...10)

// A random 2x6 Complex matrix whose real parts lie between 0 and 5 and whose complex parts lie between -5 and 0.
let A = Matrix<Complex>(randomWithDimensions: Dimensions(2, 6), intervals: 0...5, -5...0)
-- or --
let A: Matrix<Complex> = Matrix(randomWithDimensions: Dimensions(2, 6), intervals: 0...5, -5...0)
```

### init(randomWithSize size: Int, intervals: ClosedInterval<T.RandomIntervalType>...)
Creates a random square matrix with the given size. The generated values will lie in the given interval. You should only use multiple intervals if you want to generate a random Complex matrix. The first interval then specifies the interval for the real part, the second specifies the interval for the complex part. The intervals should be of type Double. You need to specify the type of the matrix explicitly.
```swift
// A random 5x5 Float matrix whose values lie between -10 and 10 (both values included)
let A = Matrix<Float>(randomWithSize: 5, intervals: -10...10)
-- or --
let A: Matrix<Float> = Matrix(randomWithDimensions: Dimensions(2, 6), intervals: -10...10)

// A random 5x5 Complex matrix whose real parts lie between 0 and 5 and whose complex parts lie between -5 and 0.
let A = Matrix<Complex>(randomWithSize: 5, intervals: 0...5, -5...0)
-- or --
let A: Matrix<Complex> = Matrix(randomWithDimensions: Dimensions(2, 6), intervals: 0...5, -5...0)
```


# Element Manipulation
Element manipulation is possible through subscript syntax and through more specific functions.

## Subscript

### Get and set elements
```swift
var A = Matrix([[1, 2, 3], [4, 5, 6]])
let x = A[0, 2] // x = 3
A[0, 2] = 7
// Now A equals
// 1  2  7
// 4  5  6
```
Note that `A[0][2]` will also work, but this will first extract one of the rows as a Vector and then fetch the desired element from the returned Vector. This is much slower and should not be used.

### Get and set rows
To get and set rows you have to work with [[Vector|Vector]].
```swift
var A = Matrix([[1, 2, 3], [4, 5, 6]])
let x = A[1] // x = Vector([4, 5, 6])
A[1] = Vector([7, 8, 9])
// Now A equals
// 1  2  3
// 7  8  9
```
Note there is no subscript method for getting and setting columns, this will have to be done by using the explicit methods.

### Get and set subvectors
To get and set subvectors you have to work with [[Vector|Vector]]. You will have to use a combination of an Int and an Range<Int> to define the subvector. [Int, Range<Int>] defines a subvector where the Int represent the row and the Range<Int> the included columns.
```swift
var A = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
let x = A[1, 1...2] // x = Vector([5, 6])
let y = A[0...1, 2] // y = Vector([3, 6])
A[1, 1...2] = Vector([10, 11])
// Now A equals
// 1  2  3
// 4  10 11
// 7  8  9
A[0...1, 2] = Vector([12, 13])
// Now A equals
// 1  2  12
// 4  10 13
// 7  8  9
```

### Get and set submatrices
To get and set submatrices you have to use Matrix.
```swift
var A = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
let x = A[0...1, 1..2]
// x equals
// 2  3
// 5  6
A[0...1, 1...2] = Matrix([[10, 11], [12, 13]])
// Now A equals
// 1  10 11
// 4  12 13
// 7  8  9
```


## Explicit Methods

### element(row: Int, _ column: Int) -> T
Returns the element at the given row and column. This method will raise an exception if the row and/or column are out of bounds.

### setElement(atRow row: Int, atColumn: column Int, toElement element: T) {
Replaces the element at the given row and column with the given element. This method will raise an exception if the row and/or column are out of bounds.

### setElement(atIndex index: (Int, Int), toElement element: T)
Replaces the element at the given row and column with the given element. This method will raise an exception if the row and/or column are out of bounds.

### row(index: Int) -> Vector<T>
Returns the row at the given index as a [[Vector|Vector]].

### setRow(atIndex index: Int, toRow newRow: Vector<T>)
Replaces the row at the given index with the given row vector.


# Operators
All basic operators work for matrices as expected.
```swift
let A = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
let B = Matrix([[9, 8, 7], [6, 5, 4], [3, 2, 1]])

A + B
// 10 10 10
// 10 10 10
// 10 10 10

A - B
// -8 -6 -4
// -2  0  2
//  4  6  8

A * B
//  30  24  18
//  84  69  54
// 138 114  90

5 * A
-- or --
A * 5
//  5 10 15
// 20 25 30
// 35 40 45

-A
// -1 -2 -3
// -4 -5 -6
// -7 -8 -9

A == B
// false
```


# Basic Properties

### copy: Matrix<T>

Returns a copy of the matrix.

### description: String

Returns a textual representation of the matrix. This conforms to the array literal.
example: \[\[1, 2\], \[3, 4\], \[5, 6\]\]

### dimensions: Dimensions

Returns a Dimensions object representing the dimensions of the matrix.

### size: Int

Returns the size of the matrix if the matrix is square. If the matrix is not square, an exception will be raised.

### trace: T

Returns the trace of the matrix. This is the sum of the diagonal elements of the matrix. Exceptions will be raised if the matrix is empty or if the matrix is not square.

### determinant: T

Returns the determinant of the matrix. Note that the determinant is also returned in the full LU Decomposition, see [LUDecomposition(pivoting: Bool = true, optimalPivoting: Bool = true)]

### diagonalElements: [T]

Returns the diagonal elements of the matrix. This also supports setting to set the diagonal elements of the matrix:
```swift
let A = matrix([[1, 2, 3], [4, 5, 6]])
// 1  2  3
// 4  5  6

A.diagonalElements = [7, 8]
// A now equals:
// 7  2  3
// 4  8  6
```

### diagonalElements(_ n: Int = 0) -> [T]

Returns the elements on the nth diagonal. Positive n stand for superdiagonals, negative n stand for subdiagonals.
```swift
let A = Matrix([[1, 2, 3], [4, 5, 6]])
// 1  2  3
// 4  5  6
diagonalElements()   // [1, 5]
diagonalElements(1)  // [2, 6]
diagonalElements(-1) // [4]
```

### upperTriangle: Matrix<T>

Returns a new matrix with all elements under the main diagonal set to zero.
```swift
let A = Matrix([[1, 2, 3], [4, 5, 6]])
// 1  2  3
// 4  5  6
A.upperTriangle
// 1  2  3
// 0  5  6
```

### upperTriangle(_ n: Int = 0) -> Matrix<T>

Returns a new matrix with all elements under the diagonal at the given index set to zero.
An exception will be thrown if the diagonal at the given index does not exist. The number of superdiagonals is equal to the number of columns minus one, the number of subdiagonals is equal to the number of rows minus one. So the exception is called if -n > the number of rows or n > the number of columns.
```swift
let A = [[1, 2, 3], [4, 5, 6]]
// 1  2  3
// 4  5  6

A.upperTriangle()
// 1  2  3
// 0  5  6

A.upperTriangle(1)
// 0  2  3
// 0  0  6

A.upperTriangle(-1)
// 1  2  3
// 4  5  6
```

### lowerTriangle: Matrix<T>

Returns a new matrix with the elements above the main diagonal set to zero.
```swift
let A = [[1, 2, 3], [4, 5, 6]]
// 1  2  3
// 4  5  6

A.lowerTriangle
// 1  0  0
// 4  5  0
```

### lowerTriangle(_ n: Int = 0) -> Matrix<T>

Returns a new matrix with the elements above the diagonal at the given index set to zero.
An exception will be thrown if the diagonal at the given index does not exist. The number of superdiagonals is equal to the number of columns minus one, the number of subdiagonals is equal to the number of rows minus one. So the exception is called if -n > the number of rows or n > the number of columns.
```swift
let A = [[1, 2, 3], [4, 5, 6]]
// 1  2  3
// 4  5  6

A.lowerTriangle()
// 1  0  0
// 4  5  0

A.lowerTriangle(1)
// 1  2  0
// 4  5  6

A.lowerTriangle(-1)
// 0  0  0
// 4  0  0
```

### maxElement: T

Returns the maximal element of the matrix.

### minElement: T

Returns the minimal element of the matrix.

### transpose: Matrix<T>

Returns the transpose of the matrix.

### conjugate: Matrix<T>

Returns the conjugate of the matrix. This does nothing if T is not Complex. Otherwise it returns a new matrix where every element is replaced with it's complex conjugate. This means complex numbers of the form a + bi are replaced with a - bi.

### conjugateTranspose: Matrix<T>

Returns the conjugate transpose of the matrix. This is also called the hermitian transpose.

### isEmpty: Bool

Returns whether the matrix is empty. This means the dimensions of the matrix are equal to (0, 0).

### isZero: Bool

Returns whether the matrix is zero. This means all elements of the matrix are zero. Empty matrices are also zero.

### isSquare: Bool

Returns whether the matrix is square. Note that you could also use the isSquare property of Dimensions like matrix.dimensions.isSquare .

### isDiagonal: Bool

Returns whether the matrix is diagonal. This means all elements that are not on the main diagonal are zero. An empty matrix is also diagonal.

### isSymmetrical: Bool

Returns whether the matrix is symmetrical.

### isUpperTriangular: Bool

Returns whether the matrix is upper triangular. This means all elements below the main diagonal are zero and the matrix is square. If you would like to see whether all elements below the main diagonal are zero, see [isUpperTriangular(_ n: Int = 0, mustBeSquare: Bool = true) -> Bool] with mustBeSquare set to false.

### isUpperTriangular(_ n: Int = 0, mustBeSquare: Bool = true) -> Bool

Returns whether the matrix is upper triangular with respect to the diagonal at the given index. If mustBeSquare is true the matrix must be square to be upper triangular.

### isUpperHessenberg: Bool

Returns whether the matrix is upper Hessenberg. This means all elements below the first subdiagonal are zero.
```swift
let A = Matrix([[1, 2, 3], [4, 5, 6], [0, 7, 8]])
// 1  2  3
// 4  5  6
// 0  7  8

A.upperHessenberg // returns true
```

### isLowerTriangular: Bool

Returns whether the matrix is lower triangular. This means all elements above the main diagonal are zero and the matrix is square.

### isLowerTriangular(_ n: Int = 0, mustBeSquare: Bool = true) -> Bool

Returns whether the matrix is lower triangular with respect to the diagonal at the given index. This means all elements above that diagonal are zero. If mustBeSquare is true, the matrix must be square to be lower triangular.

### isLowerHessenberg: Bool

Returns whether the matrix is lower Hessenberg. This means all elements above the first superdiagonal are zero.
```swift
let A = Matrix([[1, 2, 0], [4, 5, 6], [7, 8, 9]])
// 1  2  0
// 4  5  6
// 7  8  9

A.isLowerHessenberg // returns true
```

### isHermitian: Bool

Returns whether the matrix is Hermitian. This means the matrix is equal to it's conjugate transpose, see [conjugateTranspose: Matrix<T>].

# Factorisations / Decompositions

## LU Decomposition

### LUDecomposition: (Matrix<T>, Matrix<T>, Matrix<T>)
Returns the LU Decomposition as (L, U, P) so that P\*self = L\*U where L is a lower triangular matrix with 1 on it's diagonal, U is an upper triangular matrix and P is a permutation matrix. The Decomposition uses optimal pivoting.

### LUDecomposition(pivoting: Bool = true, optimalPivoting: Bool = true)
Returns the LU Decomposition as (L, U, P) so that P\*self = L\*U where L is a lower triangular matrix with 1 on it's diagonal, U is an upper triangular matrix and P is a permutation matrix. If pivoting is true, the rows will be swapped if the pivot elements become 0. If optimalPivoting is true, the rows will be swapped so that the biggest element becomes the pivot element to increase stability.