This wiki contains the implementation notes for the BT compiler.

## Roadmap

A roadmap for the first phase of the project, with progress:

- [X] Write a Coq module defining the BT data type, some helper functions, and (perhaps) prove some useful lemmas about them.

    STATUS: essentially done; two different implementations available (binary branching/arbitrary branching), will decide about which one to use later; still unclear which lemmas (if any) are needed.

- [ ] Write (or re-engineer starting from existing code) a Coq module defining a suitable kind of hierarchical finite state machine, with an eye towards mechanized extraction of a corresponding NuSmv specification.

    STATUS: in progress; literature review ended, working out a formalization based on inductive definitions for both states AND transitions.

- [ ] Define a map from BTs to (h)FSM realizing the abstract operational semantics

    STATUS: not yet started; however, a shallow embedding of the operational semantics as Gallina program is available for experimentation.

- [ ] Prove some results about the generated hFSMs (e.g. ticks always terminate, execution is deterministic, etc.)

- [ ] (optionally) Optimize the above modules to improve the efficiency of the extracted code.

## Table of contents

[Design decisions for the formalization of BTs](Design-decisions-for-the-formalization-of-BTs)

[Design decisions for the formalization of hFSMs](Design-decisions-for-the-formalization-of-hFSMs)

[Notes on the operational semantics](Notes-on-the-operational-semantics)


