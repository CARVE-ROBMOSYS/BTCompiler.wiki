Welcome to the BTCompiler wiki!

This wiki contains the implementation notes for the BT compiler.

### Roadmap

The roadmap for the first phase of the project is roughly as follows:

- [ ] Write a Coq module defining the BT data type, some helper functions, and (perhaps) prove some useful lemmas about them.
- [ ] Write (or re-engineer starting from existing code) a Coq module defining a suitable kind of hierarchical finite state machine (e.g. the "program graphs" of the Baier-Katoen book)
- [ ] Define a translator from BTs to (h)FSM realizing the abstract operational semantics
- [ ] Prove some results about the generated hFSMs (e.g. ticks always terminate, etc.)
- [ ] (optionally) Optimize the above modules with an eye towards program extraction.

### Table of contents

[Design decisions for the formalization of BTs](https://github.com/CARVE-ROBMOSYS/BTCompiler/wiki/Design-decisions-for-the-formalization-of-BTs)

[Design decisions for the formalization of hFSMs](https://github.com/CARVE-ROBMOSYS/BTCompiler/wiki/Design-decisions-for-the-formalization-of-hFSMs)

Notes on the operational semantics


