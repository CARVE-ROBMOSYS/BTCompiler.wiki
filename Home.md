This wiki contains the implementation notes for the BT translation tools.

## Roadmap

- [X] Write a Coq module defining the BT data type, some helper functions, and (perhaps) prove some useful lemmas about them.

    **STATUS: done**; two implementations available (binary branching/arbitrary branching), the second one is generally to be preferred.

- [ ] Write (or re-engineer starting from existing code) a Coq module implementing the semantics of NuSmv HFSM execution.

    **STATUS: in progress**.

- [X] (deliverable 4.1) Realize the abstract operational semantics of BTs in Coq.

    **STATUS: done** via a shallow embedding of the operational semantics as a Gallina program.

- [ ] (deliverable 5.1) Prove some results about the generated HFSMs (e.g. ticks always terminate, execution is deterministic, etc.)

    **STATUS: to do**.

- [X] (deliverable 5.2) Write a tool to extract from a BT + annotations a formal specification which can be directly feeded into the NuSMV model checker.

    **STATUS: almost done**; deep embedding of (micro-)SMV language into Coq completed, translation tool working, only missing part is automatic generation of OCRA input file.

## Table of contents

[Design decisions for the formalization of BTs](Design-decisions-for-the-formalization-of-BTs)

[Design decisions for the formalization of hFSMs](Design-decisions-for-the-formalization-of-hFSMs)

[Structure of BT library](Structure-of-BT-library)
