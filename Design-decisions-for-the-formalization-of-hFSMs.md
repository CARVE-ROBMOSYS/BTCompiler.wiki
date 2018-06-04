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

However, our best option is probably to start from scratch and develop a completely new implementation.

The main reason for this is that we need to keep an eye towards the extraction of a workable specification of the FSM to be feeded into the NuSmv model checker. The easiest way to do this seems to be the following:

- embed a (very) restricted subset of the SMV specification language into Coq;
- use the input BT to generate (not directly an abstract FSM but) a **specification** of a FSM, written in the above language;
- at this point it should be trivial to extract a real specification to be feeded into NuSmv: it is essentially a matter of translating a sequence of expressions of the embedded language into a text file.

In other words, we "reify" the FSM into a specification, skipping the abstract step altogether.

One problem with this approach could be: are we able to prove anything nontrivial at all? Why use Coq in the first place if we deal only with concrete stuff?

