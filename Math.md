The Math file defines general math protocols for the different numeric types.

## Addable

```swift
func + (left: Self, right: Self) -> Self
```

## Negatable

```swift
prefix func - (instance: Self) -> Self
```

## Substractable

```swift
func - (left: Self, right: Self) -> Self
```

## Multiplicable

```swift
func * (left: Self, right: Self) -> Self
```

## Dividable

```swift
func / (left: Self, right: Self) -> Self
```

## Modulable

```swift
func % (left: Self, right: Self) -> Self
```

## Powerable

Math Eagle defines a power operator: **

```swift
typealias PowerType
func ** (left: Self, right: Double) -> PowerType
init(PowerType)
```

## SetCompliant

```swift
var isNatural: Bool { get }
var isInteger: Bool { get }
```

## BasicMathValue

This means it adopts the following protocols:
* Equatable
* Comparable
* Addable
* Substractable
* Multiplicable
* Dividable
* SetCompliant
* IntegerLiteralConvertible

## FullMathValue

This means it adopts the following protocols:
* Equatable
* Comparable
* Addable
* Negatable
* Substractable
* Multiplicable
* Dividable
* Powerable
* SetCompliant
* IntegerLiteralConvertible