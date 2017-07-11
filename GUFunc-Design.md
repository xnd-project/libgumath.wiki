# Introduction

This document tries to capture the existing workflow involved in defining and executing (generalized) ufuncs, in an attempt to isolate the individual components, to allow for them to be implemented individually, and combined in a more modular way, compare to the existing NumPy API.

All of this is of an exploratory nature, and not meant to serve as a formal specification. Details, in particular those concerned about syntax, are merely for the sake of illustrating the data flow, not meant as a proposal per se.

# Dataflow

![classes](images/classes.png)

![data flow](images/flow.png)