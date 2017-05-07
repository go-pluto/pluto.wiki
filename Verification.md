## Challenge
The main challenge of the verification is to show that the application state converges. By _converge_ we mean, that whenever  pluto workers are modifying their local state, the state of the workers will be identical after all messages are exchanged. 

We make several assumptions to the system model and the underlying network layer, which we discuss on this page.

## Unordered List of Resources

* [Automated Reasoning](https://en.wikipedia.org/wiki/Automated_reasoning)
* [Automated Theorem Proving (ATP)](https://en.wikipedia.org/wiki/Automated_theorem_proving)
* [Overview of ATP](http://www.cs.miami.edu/~tptp/OverviewOfATP.html)
* [Script for a course on ATP](https://www.cs.cmu.edu/~fp/courses/atp/handouts/atp.pdf)
* [Book "Concrete Semantics" (Isabelle intro)](http://www.concrete-semantics.org/)
* ["This is Boogie 2"](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml178.pdf)