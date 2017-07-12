# Introduction

This document tries to capture the existing workflow involved in defining and executing (generalized) ufuncs, in an attempt to isolate the individual components, to allow for them to be implemented individually, and combined in a more modular way, compare to the existing NumPy API.

All of this is of an exploratory nature, and not meant to serve as a formal specification. Details, in particular those concerned about syntax, are merely for the sake of illustrating the data flow, not meant as a proposal per se.

# Dataflow

Let's consider the following example of a stencil operation:

```python
@stencil
def diff(a:float*2) -> float:
    """Perform a simple difference operation using a point and its neighbour."""
    return a[1]-a[0]
```

This does the following:
* registers a "diff" stencil function, together with a specific signature:
   * an array of two floats as input
   * a float as output
* provides an implementation simply computing the difference of the two elements

Running this as
```python
a = [float(x) for x in range(16)]
d = diff(a)
```
should produce an array of size=15 (one less than the input), containing `1`.

The function call needs to do the following:
* match the input value-type with a registered kernel type (`float`)
* compute the output shape from the input shape and the shape of the stencil
* create an iterator able to loop over all elements and call the kernel for each.

These are the involved types:

![classes](images/classes.png)

And here is the associated workflow:

![data flow](images/flow.png)

## Steps
* the function (name) and data (type, shape, data) are discovered from the call
* the kernel is located based on the input's type
* the iterator is constructed using the outer and inner shapes (the `stencil` decorator produces a different iterator than the `gufunc` decorator, everything else remaining the same.

## Notes

* The above actually uses Python 3 type annotation to add the signature to the stencil definition. This could be done using strings only, or - as in the above case - Python expressions.
* While the above case defines a stencil, the workflow for a gufunc would actually be the same. The only difference is in the shape matching / generation, as well as in the type of iterator that is being generated.
* All the individual objects including the iterator and the kernel, need to be accessible with a C API, so they can be shared across language boundaries (e.g. Numba).