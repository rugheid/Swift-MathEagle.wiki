A matrix must be initialised with an element type. This type has to conform to the FullMathValue protocol. This means it must support all basic functions like +, -, /, ** (power operator), Equatable, Comparable. See the [[Math page|Math]] for more info on additional protocols.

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
let A = Matrix(filledWith: 3, dimensions: Dimensions(3, 2)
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