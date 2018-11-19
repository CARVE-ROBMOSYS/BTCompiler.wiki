This wiki contains the implementation notes for the BT translation tools.

## Roadmap

- [X] Write a Coq module defining the BT data type, some helper functions, and (perhaps) prove some useful lemmas about them.

    **STATUS: done**; two implementations available (binary branching/arbitrary branching), the second one is generally to be preferred.

- [X] (deliverable 4.1) Realize the abstract operational semantics of BTs in Coq.

    **STATUS: done** via a shallow embedding of the operational semantics as a Gallina program.

- [ ] (deliverable 5.1) Implement the semantics of NuSmv HFSM execution in Coq and prove the equivalence with the cerfified interpreter.

    **STATUS: almost done**: HFSM execution semantics has been implemented, an (informal) equivalence proof looks feasible.

- [X] (deliverable 5.2) Write a tool to extract from a BT + annotations a formal specification which can be feeded directly into the NuSMV and OCRA tools.

    **STATUS: done**; deep embedding of (micro-)SMV language into Coq completed, translation tool & automatic generation of OCRA input file working as sketched in the August, 1st meeting.

## Table of contents

[Design decisions for the formalization of BTs](Design-decisions-for-the-formalization-of-BTs)

[Design decisions for the formalization of hFSMs](Design-decisions-for-the-formalization-of-hFSMs)

[Structure of BT library](Structure-of-BT-library)
