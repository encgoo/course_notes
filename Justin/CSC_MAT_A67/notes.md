# Useful summary

## Logical equivalence and Set laws

### logical equivalence
![logical](./imgs/logical.png)
### set laws
![setlaws](./imgs/setlaws.png)
We can see those two are closed related. They can be summarized into a table.

|Name| set laws | logical equivalence|
| :---: | :---:| :---:|
|Identity | $A \cap U = A, A \cup \emptyset = A$ | N/A|
|Domination | $A \cup  U = U, A \cap \emptyset = \emptyset$ | N/A |
|Idempotent | $A \cap A = A, \\ A \cup A = A$ | $A \land A \equiv A, \\ A \lor A \equiv A$|
| Complementation <br> double negative | $\overline{\overline {A}} = A$ | $\lnot\lnot A \equiv A$|
|Associative | $ A \cap (B \cap C) = (A \cap B)\cap C \\ A \cup (B \cup C) = (A\cup B)\cup C$ | $ A \lor (B\lor C) \equiv (A\lor B) \lor C \\ A \land (B \land C) \equiv (A \land B) \land C$ |
|Distributive | $A \cap (B\cup C)= (A\cap B)\cup (A\cap C) \\ A \cup (B\cap C) = (A\cup B)\cap (A\cup C)$ | $ A\land(B\lor C) \equiv (A\lor B)\land(A\lor C)\\A\lor (B\land C) \equiv (A\lor B)\land (A\lor C)$ |
|De Morgan | $\overline{(A\cup B)} = \overline{A}\cap \overline{B}\\ \overline{(A\cap B)} = \overline{A}\cup\overline{B}$ | $\lnot (A\lor B) \equiv \lnot A \land \lnot B \\ \lnot (A \land B) \equiv \lnot A \lor \lnot B$
|Absorption | $A\cap (A\cup B)=A \\ A\cup (A\cap B) = A$ | $A\land (A\lor B) \equiv A\\A\lor(A\land B)\equiv A$
| imply vs subset | $A \subseteq B$ | $ A \to B$|
| $\lnot$ vs complement| $\overline{A}$ | $\lnot A$
| $\land$ vs $\cap$ | $A\cap B$ | $A\land B$
| $\lor$ vs $\cup$ | $A\cup B$ | $A\lor B$

## Exercises of Tutorial 5
* Don't worry about whether the premises are true of not. You are going to _assume_ that all the premises are true. You need to figure out whether the _conclusion_ is valid or not assuming that all the premises are true.
* If the conclusion is valid, you need to use the definitions of $\forall$ and $\exists$, and logical laws to prove it
* If the conclusion is invalid, then the idea is to find a counterexample.
* A counterexample is a simple (minimum) world, with minimized elements. For this world, you need to show that both premises are true and the conclusion is not true.

## Exercises of Turorial 7
Problem 1. A tricky point here. In the above, we conclude 
* $ (\forall x \in A) \lor (\forall x \in B)$ is the same as $ (\forall x \in A\cup B)$. But 
* $ (\forall x \in A, P(x)) \lor (\forall x \in B, P(x))$ is not $ (\forall x \in A\cup B, P(x))$.

The reason behind it is the following. 
* $ (\forall x \in A, P(x)) $ means $ (\forall x \in A \land  P(x))$
* So $ (\forall x \in A, P(x)) \lor (\forall x \in B, P(x))$ means $ (\forall x \in A \land P(x)) \lor (\forall x \in B \land P(x))$
* _tricky_ point. Here x in $(∀x∈A∧P(x))$ is _not_ the same x in $(\forall x \in B \land P(x))$. So distributive law doesn't apply here. It is better to write it as $ (\forall x \in A \land P(x)) \lor (\forall y \in B \land P(y))$.
* The counter example here, $y \in B$ is true, but $P(y)$ is false, this expression is still true.
* Then the right handside $ (\forall x \in A\cup B, P(x))$, we have $y\in A\cup B$ as true, but $P9y)$ is false.
* _Conclusion_: $x\in A\lor x \in B$ is the same as $x\in A\cup B$ is true _only_ by themselves. If additional conditions added, like $(x\in A \land Condition) \lor (x \in B \land Condition)$, then not true any more.
