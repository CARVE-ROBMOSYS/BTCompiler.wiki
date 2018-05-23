This page is concerned with the definition of the hFSM data type.

## Existing approaches

Many projects have already modelled various kinds of FSMs into Coq.

### coq-contribs

Here is a list of relevant-looking projects from [the directory of "user-contributed libraries" in Coq](https://github.com/coq-contribs/):

- [coq-automata](https://github.com/coq-contribs/automata) (written in 1993)

    Relevant files are: Reg.v (~1500 lines, defines FSM, eFSM). Imports:
    + Ensf.v (an implementation of finite sets as lists)
    + Max.v
    + Words.v (words and languages)
    + Dec.v (definition of subset by separation with a predicate)

- [p-automata](https://github.com/coq-contribs/pautomata) (written in 2001)

    Formalizes "parameterized automata". Relevant files are:
    + Transitions
    + Time, TimeSyntax, Timebase
    + PAutomata, PAuto

    (see also Paulin-Mohring in Kobayashi, Pierce (eds), p.309))

- [coq-fairisle](https://github.com/coq-contribs/fairisle) (written in 2005)

    "Moore and Mealy automata are co-inductively axiomatized and are used to uniformly represent both the structures and the behaviours of circuits."

### Formalization of UML Statecharts by Sheng, Dou, Yang

[This paper](https://link.springer.com/article/10.1631/FITEE.1601196) looks very relevant. They start from a small-step operational semantics given by von der Beeck in 2002. Code is available.


## Starting from scratch

Of course, another option is to roll out a completely new implementation.

