This page records the rationale for the design decisions we took during the definition of the BT data type.

## Nodes formalization

### Basic nodes (constructors)

It makes sense, at least as a first step, to limit ourselves to the "core nodes" in the BT specification: the Sequence, Fallback and Parallel composition nodes. The remaining constructors may be lumped together in a further "Decorator" constructor (as in [the book](https://arxiv.org/abs/1709.00084) by Colledanchise-Ogren) taking as a parameter the particular operation to be performed on the child tree.

### The troublesome `parallel` node

(TBW)

## Mutual induction vs. nested induction

A priori, there are two ways to implement trees with arbitrary branching in Coq:

- As a mutual inductive type: this is the classic definition in terms of trees and forests:
  ```
     Inductive tree: Set :=
     | node: Symbol -> forest -> tree
     with forest: Set :=
     | fnil: forest
     | fcons: tree -> forest -> forest.
  ```
- As a nested inductive type: if we want to use the List type from the Coq standard library, the definition would          be instead
  ```
     Inductive ntree: Set :=
     | leaf: Symbol -> ntree
     | node: Symbol -> list ntree -> ntree.
  ```
In the second case, we could use functions and theorems of the standard library. Unfortunately, working with nested inductive types is also more involved (e.g. one needs to specify induction and recursion principles by hand...)
  


