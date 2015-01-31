Welcome to the jcunit wiki!
JCUnit is a testing framework to perform combinatorial testings in Java.

# [Background](wiki/Background)
* Combinariatorial testings
  * Pairwise testings
  * Orthogonai array testings
* Constraint handling
* JCUnit
  * Write spec and let the computers do the rest

# Design policy of JCUnit
* Based on JUnit4 annotation mechanism
* Using external libraries as less as possible

# Software design of JCUnit
* Interaction with JUnit framework
  * JCUnit
  * JCUnitRunner
* Structure
  * TupleGenerator
    * Pairwise (t-wise) support
    * Cartesian support
    * Simple test support
    * FSM support
  * ConstraintHandler

# Examples
* Testing a quadratic equation resolver
* Testing a finite state machine
  * First FSM example
  * StringBuilder
* JCUnit as a test generator
  * Generating test cases
  * Generating BDD scenarios

# Limitations
* Constraint handlings
* FSM support and negative tests
* Working with IntelliJ
* Multiple FSM support
* (t.b.d.)

# FAQ
* Why is JCUnit building a JSON-like string by itself?
* Why isn't JCUnit using 'Preconditions' of Guava?
