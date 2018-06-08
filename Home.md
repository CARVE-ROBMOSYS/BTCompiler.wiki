This wiki contains the implementation notes for the BT compiler.

## Roadmap

The roadmap for the first phase of the project is roughly as follows:

- [ ] Write a Coq module defining the BT data type, some helper functions, and (perhaps) prove some useful lemmas about them.
- [ ] Write (or re-engineer starting from existing code) a Coq module defining a suitable kind of hierarchical finite state machine, with an eye towards mechanized extraction of a corresponding NuSmv specification.
- [ ] Define a map from BTs to (h)FSM realizing the abstract operational semantics
- [ ] Prove some results about the generated hFSMs (e.g. ticks always terminate, etc.)
- [ ] (optionally) Optimize the above modules to improve the efficiency of the extracted code.

## Table of contents

[Design decisions for the formalization of BTs](Design-decisions-for-the-formalization-of-BTs)

[Design decisions for the formalization of hFSMs](Design-decisions-for-the-formalization-of-hFSMs)

[Notes on the operational semantics](Notes-on-the-operational-semantics)


