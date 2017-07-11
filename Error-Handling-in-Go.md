### The Basics

Errors in Go are simply a value. 

Error values indicate an abnormal state. Functions that could result in an abnormal state should return an error. Go's multi-value returns makes it easy to do this (errors are generally the last return value in a multi-value return).

```golang
func ErrorReturningFunction()(happyReturn string, err error)
```

The calling code should "**handle**" errors by checking for an error return value (error return value is `nil` unless an error has occurred). 

```golang
happyReturn, err := ErrorReturningFunction()

if err != nil {
    //Do something about err
}
```

### The Intention

> "We believe that coupling exceptions to a control structure, as in the try-catch-finally idiom, results in convoluted code. It also tends to encourage programmers to label too many ordinary errors, such as failing to open a file, as exceptional. Go takes a different approach. 

> Go has a couple of built-in functions to signal and recover from truly exceptional conditions. The recovery mechanism is executed only as part of a function's state being torn down after an error, which is sufficient to handle catastrophe but requires no extra control structures and, when used well, can result in clean error-handling code."

### The error type

The `error` type is an interface. It has one method to implement `Error()`.

```golang
type error interface {
  Error() string
}
```

##### Note: Interfaces in Go are implemented implicitly, meaning all you need to do to implement an interface type is to implement its methods. There is no explicit "implements."

### Returning an error

Let's look at a very basic example... 

```golang
package main

import (
  "fmt"
)

type basicError struct { // creating a basic new error type 
  s string
}  

func (e *basicError) Error() string { // making it an error by implementing the Error() method of the interface
  return e.s
}

func ApproxSqrt(x float64) (float64, error) {
  if x < 0 {
    return 0, &basicError{s: "Cannot square root a negative number"} //returning error to indicate abnormal state
  }
  z := float64(1)
  for n := 0; n < 10; n++ {
    z -= (z*z - x) / (2*z)
  }
  return z, nil
}
```
In this example the ApproxSqrt will return an error for a negative argument. The calling code will need to "**handle**" this error. 
```golang
  x, err := ApproxSqrt(-9)
  if err != nil {
    fmt.Println(err) // => Cannot square root a negative number
  }
```
##### Note: `fmt` and other similar packages such as `log` will get the string value of `err` by calling `Error()` method. 

Now lets make the error more useful. It's the error implementation's responsibility to provide context. So let's make our `basicError` do that.

```golang
package main

import (
  "fmt"
)

type ErrNegativeSqrt float64 // creating a new error type ErrNegativeSqrt

func (e ErrNegativeSqrt) Error() string { // making it an error by implementing the Error() method of the interface
  return fmt.Sprintf("cannot Sqrt negative number: %g.", e) 
}

func ApproxSqrt(x float64) (float64, error) {
  if x < 0 {
    return 0, ErrNegativeSqrt(x)
  }
  z := float64(1)
  for n := 0; n < 10; n++ {
    z -= (z*z - x) / (2*z)
  }
  return z, nil
}

func main() {
  fmt.Println(Sqrt(9)) // => 3, nil 
  fmt.Println(Sqrt(-9)) // => 0, "cannot Sqrt negative number: -9"
}
```

