>__Disclamer:__ This page contains our thoughts about the verification of the pluto-concept. We are excited to discuss promising approaches. Feel free to leave a comment or an issue to get in touch. Keep in mind that the following text is not intended to be full of details. 

## Challenge
The main challenge of the verification is to show that the application state converges. By _converge_ we mean, that whenever pluto workers are modifying their local state, the state of the workers will be identical after all messages are exchanged. 

We make several assumptions to the system model and the underlying network layer, which we discuss on this page.

## System Model
Modeling a system is tough. In general, a [model](https://en.wikipedia.org/wiki/Conceptual_model_(computer_science)) provides a certain abstraction from real-world details and implementations. In the same time, we do not want to loose the connection to the working system by _over-abstracting_ all interesting features. On the other hand, we need to be able to express our implementation and the environment precisely, but without rewriting the source code. The major challenge is to find the right level of abstraction for this purpose.

For pluto, we identified the implemented __CRDT layer__ as most interesting to reason about. A suitable system model therefore should cover how the IMAP state is stored, and how all IMAP commands are processed. Because pluto promises convergence of diverged replica, the surrounding components and the network architecture must be modeled as well. This leads to a _classical_ model of a distributed system. Luckily, we are able to build on top of decades of distributed systems research.

For now, we build our model with the essentials provided by [Nancy Lynch](https://people.csail.mit.edu/lynch/). __Hint:__ her book [Distributed Algorithms](https://dl.acm.org/citation.cfm?id=525656) is one of the most fundamental books for distributed systems. We begin by defining plutos environment before we discuss the implementation of the IMAP state.

Our system consists of:
* A set of processes _P_, which can be seen as multiple instances of pluto.
* A network of communication channels between all processes.
* One process can send and receive messages, we distinguish between the following types of messages:
  * __IMAP messages__, such as `CREATE`, `DELETE`, `APPEND`, `STORE`, etc. with their parameters.
  * __Internal messages__, such as downstream operations from the CRDT layer.
* We have an _asynchronous_ system, i.e. there is no relative speed between the processes.
* For now, we assume _causal delivery_ of the messages.
* Processes can crash, links can break. However, we assume that the state of a crashed process can be recovered and that unsuccessful transmissions are noticed.

Having this relatively _traditional_ model of a distributed system, we can start to implement the processes. For now, we do not want to go into details. The basic intuition of the implementations is, that a process stores the application state in a CRDT. All incoming IMAP messages are translated to an operation on the CRDT. According to the specification of the CRDT, downstream operations are sent to all replica in order to achieve convergence.

## Convergence
In order to actually verify something, we need to express which properties are desirable for our system. In our case, the leading property is __convergence__. Now, what do we mean by that?

[Eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency) essentially contains the notion of convergence. In the simplest definition, a system provides eventual consistency when an identical state of all replica is reached when all messages are exchanged. We note that there are several definitions and multiple levels of granularity.

In our system, we need to express this property and prove that this property holds as long as the assumptions are fulfilled. A description of this property could look like this:

> __Convergence Theorem:__ in every finite and _complete_ trace of our system, we see that the application state of all processes is identical in the first and in the last configuration.

Now, this definition is relatively in concrete for the moment. We note that several things are not well defined (complete trace, configuration, etc.). However, we plan to make things more concrete over the following weeks. The current state can be followed in the [verification repository](https://github.com/numbleroot/pluto-verification).

## How to prove?
Well, there are many options to verify that the convergence property holds in our system. Again, we can be lucky that we can build on top of existing definitions and do not need to start from scratch. Especially reasoning about eventual consistency has been _a thing_ in the past years (e.g. [Buajjani et al](https://dl.acm.org/citation.cfm?id=2535877)). Moreover we have seen work from [Peter Zeller](https://github.com/peterzeller) on [verifying CRDTs](https://link.springer.com/chapter/10.1007%2F978-3-662-43613-4_3). Thankfully Peter has provided us with some interesting starting points to explore the world of (semi) automatic proofs: 
* [Automated Reasoning](https://en.wikipedia.org/wiki/Automated_reasoning)
* [Automated Theorem Proving (ATP)](https://en.wikipedia.org/wiki/Automated_theorem_proving)
* [Overview of ATP](http://www.cs.miami.edu/~tptp/OverviewOfATP.html)
* [Script for a course on ATP](https://www.cs.cmu.edu/~fp/courses/atp/handouts/atp.pdf)
* [Book "Concrete Semantics" (Isabelle intro)](http://www.concrete-semantics.org/)
* ["This is Boogie 2"](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml178.pdf)

We are happy to announce that we already achieved the first milestone by verifying the commutativity of pluto's underlying *IMAP CmRDT*. The proof is fully implemented in Isabelle/HOL and the code can be found in our [verification repository](https://github.com/numbleroot/pluto-verification). Moreover, we base the IMAP CmRDT on the *classical* op-based OR-Set, which we also implemented in Isabelle proved to be commutative.