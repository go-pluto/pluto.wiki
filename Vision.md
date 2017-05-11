>__Disclamer:__ This page contains our thoughts about the vision of the pluto project. We are excited to discuss promising directions for pluto. Feel free to leave a comment or an issue to get in touch.

# Contributions

With pluto, we aim to contribute _novel_ approaches in the fields of Cloud Engineering, Fault Tolerance, Verification, and ultimately Distributed Systems research. The pluto project is a research project in the first place. However, instead of only developing a new concept, we are committed to bring our ideas to life by providing well-engineered software based on strong concepts and literally proven mechanisms.

Therefore, we plan to contribute the following:

> Verification

* **Propose an IMAP CRDT** - we model IMAP commands as operations on a CRDT. The proposed datatype enables a more flexible way to handle application state in an IMAP system.
  * **Verify its convergence** - we give certainty that the application state converges and that our promises hold. We provide an adequate system model and propose the necessary definitions and lemmas to express pluto's behavior. All propositions are formally verified and _maybe_ even machine-checked.
  * **Prove the OR-Set (op-based)** - since our IMAP CRDT is based on multiple OR-Set, we start by verifying the necessary properties of the op-based OR-Set, i.e. operations commute. We plan to implement the proof in Isabelle/HOL or another proof system.

> Engineering

* **Propose a novel solution for planet scale replication of an IMAP service** - our system design is resilient to high transmission delays between the application layer and the storage.
* **Introduce a novel approach for IMAP services to deal with partitions and failures** - This relates to the CAP-gap, which we plan to bridge with a new, CRDT-powered approach. We plan to discuss what other approaches feature application level fault tolerance and whether there already has been a solution that utilizes CRDTs.
* **Present a messaging middleware that fulfills the requirements for convergence** - since CmRDTs assume certain properties to the delivery of messages, we reason about how our implementations features these requirements.
* **Discuss how an IMAP service with a stateful application layer can elastically grow and shrink** - in other words, how can we scale our stateful applications at runtime. We plan to discuss the current state of the art and the most relevant solutions in the literature.

> Evaluation

* **Introduce a benchmark for IMAP services** - since there is no common IMAP benchmark or dataset that enables reasoning about the performance of __write__ requests and their impact to consistency from a users perspective, we propose our own.
* **Explore the reliability and performance of planet scale IMAP services on public clouds** - we evaluate pluto against common dovecot setups and show how all systems perform in planet scale.
* **Evaluate the boundaries of pluto's and dovecot's synchronization mechanisms** - e.g. what is the average time for an operation to become visible on all peers. Is there a thread to our system/queuing model?

> Deployment
* for the moment it is unclear if the kubernetes setup a contribution?

> Implementation

* **Propose an adoption of [Prometheus](https://prometheus.io/) to evaluate the behavior of IMAP systems** - For now, Prometheus is mainly used to monitor the health and the status of software services. We plan to use Prometheus not only to monitor, but also to evaluate our software. We demonstrate how the measured metrics can be extracted from Prometheus and processed with further tools.
 
## Things that are out of scope (for now)
* Propose a verification environment (in Isabelle?) for CmRDT's. This would include a complete formalization of the [CRDT paper](http://hal.upmc.fr/inria-00555588/document). However, we think this would be a valuable contribution.
