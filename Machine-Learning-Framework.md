# Machine Learning Framework

spaGO has its own lightweight internal Machine Learning framework written in pure Go (with some assembly) capable of optimizing mathematical expressions by back-propagating gradients through a dynamically created expression graph.

At a high level, it comprises five main modules:
1. Matrix
2. Graph
3. Model
4. Processor
5. Optimizer

Below is a quick introduction to these modules.

## Matrix

In spaGo, all the mathematical operations are performed on 2D matrices (vectors and scalars as a subset of).
The [Matrix](https://github.com/nlpodyssey/spago/blob/master/pkg/mat/matrix.go) interface defines _set_ and _get_ methods to access its elements plus a few variants to perform linear algebra operations with other matrices, such as element-wise addition, subtraction, product, and matrix-matrix multiplication. By variants, I mean whether the operation should be done _in place_ or not, for example. 
Other convenient methods are the usual _max()_, _min()_, _abs()_, and not much else. 
[Dense](https://github.com/nlpodyssey/spago/blob/master/pkg/mat/dense.go) and [Sparse](https://github.com/nlpodyssey/spago/blob/master/pkg/mat/sparse.go) are the two Matrix implementations values that work with dense and sparse values, respectively.

### Note
The performance of linear algebra operations is a major bottleneck in a machine learning library. The higher the speed on this basic module, the higher the throughput of high-level tasks. This is why after several attempts to write efficient code in Go, I decided to rely on Gonum [assembly code](https://github.com/nlpodyssey/spago/tree/master/pkg/mat/internal/asm/f64), importing their _internal_ package directly into spaGO.

By the way, some colleagues asked me why I didn't use [Gonum](https://github.com/gonum/gonum) library as a whole instead of reimplementing all from scratch. First of all, I wanted to get my hands dirty and understand what structures and math operations are needed to build deep learning models from the ground up: that's what spaGO is all about! Second, Gonum uses distinct types for matrices, vectors, symmetric and triangular matrices, transposed, and so on, often forcing you to manage numerous "switch" in your code. It is just too sophisticated for what I think I need at the moment. Giving power to the Matrix by adding many functions is a common approach. Nevertheless, in spaGO, I wanted to reduce the responsibility of this part, keeping the implementation really to a minimum.

## Graph

The [ag package](https://github.com/nlpodyssey/spago/tree/main/pkg/ml/ag) (a.k.a. auto-grad) is the centerpiece of the spaGO machine learning framework.

Neural models optimized by back-propagation require gradients to be available during training.
The set of expressions characterizing the forward-step of such models must be defined within the [ag.Graph](https://github.com/nlpodyssey/spago/blob/main/pkg/ml/ag/graph.go) to take advantage of automatic differentiation.

Let's see if spaGO can tell us what two plus five is.
Then, let's go one step further now and ask spaGO to give us the gradients on `a` and `b`, starting with arbitrary output gradients.

Write some code:

```go
package main

import (
	"fmt"

	"github.com/nlpodyssey/spago/pkg/mat"
	"github.com/nlpodyssey/spago/pkg/ml/ag"
)

func main() {
	// create a new node of type variable with a scalar
	a := ag.NewVariable(mat.NewScalar(2.0), true)
	// create another node of type variable with a scalar
	b := ag.NewVariable(mat.NewScalar(5.0), true)
	// create an addition operator (the calculation is actually performed here)
	c := ag.Add(a, b)
	// print the result
	fmt.Printf("c = %v\n", c.Value())

	ag.Backward(c, ag.OutputGrad(mat.NewScalar(0.5)))
	fmt.Printf("ga = %v\n", a.Grad())
	fmt.Printf("gb = %v\n", b.Grad())
}
```

It should print:

```console
c = [7]
ga = [0.5]
gb = [0.5]
```

