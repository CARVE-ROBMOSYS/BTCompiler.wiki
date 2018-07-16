This wiki contains the implementation notes for the BT compiler.

## Roadmap

- [X] Write a Coq module defining the BT data type, some helper functions, and (perhaps) prove some useful lemmas about them.

    **STATUS: done**; two implementations available (binary branching/arbitrary branching), will decide about which one to use later; still unclear which lemmas (if any) are needed.

- [ ] Write (or re-engineer starting from existing code) a Coq module defining a suitable kind of hierarchical finite state machine, with an eye towards compilation into Smartsoft.

    **STATUS: in progress**; literature review ended, working out a formalization based on inductive definitions for both states & transitions.

- [ ] (deliverable 4.1) Define a map from BTs to (h)FSM realizing the abstract operational semantics

    **STATUS: not yet started**; however, a shallow embedding of the operational semantics of BTs as a Gallina program is available and can be leveraged to build an *interpreter* (not a compiler) for BTs.

- [ ] (deliverable 5.1) Prove some results about the generated hFSMs (e.g. ticks always terminate, execution is deterministic, etc.)

    **STATUS: trivial** for the interpreter obtained by code extraction, **to do** for the equivalent state machine.

- [ ] (deliverable 5.2) Write a tool to extract from a BT + annotations a formal specification which can be directly feeded into the NuSMV model checker.

    **STATUS: in progress**; deep embedding of (micro-)SMV language into Coq completed, translation tool in development (for the moment using binary nodes only).

## Table of contents

[Design decisions for the formalization of BTs](Design-decisions-for-the-formalization-of-BTs)

[Design decisions for the formalization of hFSMs](Design-decisions-for-the-formalization-of-hFSMs)

[Notes on the operational semantics](Notes-on-the-operational-semantics)
