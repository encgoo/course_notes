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
|De Morgan | $\overline{(A\cup B)} = \overline{A}\cap \overline{B}\\ \overline{(A\cap B)} = \overline{A}\cup\overline{B}$ | $\lnot (A\lor B) = \lnot A \land \lnot B \\ \lnot (A \land B) \equiv \lnot A \lor \lnot B$
|Absorption | $A\cap (A\cup B)=A \\ A\cup (A\cap B) = A$ | $A\land (A\lor B) \equiv A\\A\lor(A\land B)\equiv A$
| imply vs subset | $A \subseteq B$ | $ A \to B$|
| $\lnot$ vs complement| $\overline{A}$ | $\lnot A$
| $\land$ vs $\cap$ | $A\cap B$ | $A\land B$
| $\lor$ vs $\cup$ | $A\cup B$ | $A\lor B$

