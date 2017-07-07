# GoLang pointers.

### What's a pointer? (in case you didn't know)

A pointer is a variable whose value is an *address to another value (in memory)*, e.g. `int`, `struct`, `string`, etc. In other words, it's value that stores the location of another value.

##### Aside: Go's pointers are similar to *references* in that one cannot do pointer arithmetic in Go. The inability to do address arithmetic is characteristic of *references*, not pointers.

### Go is a "call-by-value" language, like C

##### ... meaning what?

Most languages we've worked with (Ruby, Java, Javascript) are **"call-by-object/sharing"** languages (i.e. not truly call-by-reference, but kinda-sorta "feels" like it). This means that when passing declared values to functions as arguments, the function can **operate on the original value** because it is assigned (a copy of) a reference to the original.

In **"call-by-value"** languages like Go, passing arguments to functions are evaluated differently; functions are assigned and operate on **deep copies of passed-in values**, and therefore do not modify the originals. It's worth noting that this is potentially expensive, as deep-copies on large structures double the storage and take cycles to duplicate.

### Consider this consequence:

```golang
type Person struct {
  name string
}

func changeName(p Person, newName string) {
  p.name = newName
}
```

At first glance, one would think `changeName()` would update the `name` property of a given `Person`. But it won't, as the `Person` argument supplied to `changeName()` will **operate on a copy of the original `Person` instance.**

### What? Don't believe me?

Ok, you're a hard sell. Try it yourself at [https://play.golang.org](https://play.golang.org):

```golang
kyle := Person{name: "Kyle"}
fmt.Println("Boom, it's", kyle.name) // => "Boom, it's Kyle"

changeName(kyle, "Baron von Fancy Pants") // oh, I wish.

fmt.Println("Boom, it's", kyle.name) // doh, still "Kyle" -- you can't run away from who you are.
```

### Told you.

What if we use a pointer instead?

```golang
func changeNameForRealThisTime(p *Person, newName string) {
  p.name = newName // notice that I don't need to dereference!!
}
```

So now, `changeNameForRealThisTime` takes a pointer to `Person`, allowing us to modify the original value:

```golang
// note that we use an ampersand '&' to get a pointer from a value
changeNameForRealThisTime(&kyle, "Baron von Fancy Pants")

fmt.Println("Boom, it's", kyle.name) // Well, hellooo Baron von Fancy Pants!
```

### First conclusion: Assign pointers to functions and methods when we need to modify the passed-in values

You're welcome.

## Interesting pointer behavior in Go

This is what really makes pointers confusing in Go: convenience at the expense of unanticipated behavior.

#### Go auto-references/dereferences pointers and values for structs

That's right. For example, given the `Person` struct:

```golang
jcvd := Person{name: "Jean-Claude Van Damme"}
bestactor := &jcvd // also define a pointer
```

These two expressions yield the same result:

```golang
jcvd.name // => "Jean-Claude Van Damme
bestactor.name // => "Jean-Claude Van Damme
```

Yeah, my head just exploded too. Basically, `bestactor.name` does `(*bestactor).name` automagically behind the scenes. Nice, but just surprising.

#### This also means that one can access methods on value receivers and pointer receivers with the same syntax

Note that the same consequences of using values vs pointers **also apply to method receivers.**

```golang
type Hero struct {
  name string
  victims int
}

func (h Hero) doesTheSplits() { // receiver on value
  h.victims++
}

func (h *Hero) roundhouse() { // receiver on pointer
  h.victims++
}

func main() {
  jcvd = Hero{name: "Jean-Claude Van Damme", victims: 0}

  fmt.Println("total kills:", jcvd.victims) // 0 victims

  jcvd.doesTheSplits() // still 0; the only victim here was the crotch

  // doesTheSplits() didn't increment because value receivers operate
  // on deep-copies
  fmt.Println("total kills:", jcvd.victims)

  // Go automagically assigns &jcvd to roundhouse() because it
  // is a method for the pointer receivers. Equivalent to (&jcvd).roundhouse()
  jcvd.roundhouse() // increments victims!

  fmt.Println("total kills:", jcvd.victims) // 1 victim
}
```

And of course, the other way around works too:

```golang
  bloodsport := &jcvd // a pointer

  bloodsport.doesTheSplits() // auto-dereferences to (*actorOfTheYear).doesTheSplits()

  bloodsport.roundhouse() // yet another victim; eat it, chuck norris.
```

#### Ways to get a pointer

```golang
stevenSeagal := new(Hero) // new() returns pointer
aboveTheLaw := &Hero{name: "Steven Seagal"} // '&' + literal => pointer

chuckNorris := Hero{name: "Chuck Norris"} // a value
hairyGuy := &chuckNorris // '&' + value variable => pointer
```

### Hope that was helpful!

Here's a script that you can paste into [https://play.golang.org](https://play.golang.org) that demonstrates the concepts above:

```golang
package main

import "fmt"

type Vertex struct {
  X int
  Y int
}

func NewVertex(x, y int) *Vertex {
  v := new(Vertex)
  v.X = x
  v.Y = y

  return v
}

func (v Vertex) scale(scalar int) {
  v.X = scalar * v.X
  v.Y = scalar * v.Y
}

func (v *Vertex) double() {
  v.X = 2 * v.X
  v.Y = 2 * v.Y
}

func main() {
  v := Vertex{1, 2}
  p := &v

  fmt.Println("Note that Go automatically converts to the proper")
  fmt.Println("receiver type during method invocation:\n")
  fmt.Println("Calling p.scale(n) is equivalent to (*p).scale(n)\n")

  fmt.Println("scale(n) should not change the Vertex instance")
  v.scale(3)
  fmt.Println("v.scale(3) => v:", v, "*p:", *p)
  p.scale(3)
  fmt.Println("p.scale(3) => v:", v, "*p:", *p)

  fmt.Println("\nCalling v.double() is equivalent to (&v).double()\n")

  fmt.Println("double() changes the properties of the Vertex instance")
  v.double()
  fmt.Println("v.double() => v:", v, "*p:", *p)
  p.double()
  fmt.Println("p.double() => v:", v, "*p:", *p)

  fmt.Println("\nLike &Vertex{}, new(Vertex) also returns a pointer:", NewVertex(4, 5))
}
```