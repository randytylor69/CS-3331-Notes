### 2025 (4 questions)
---
$$ L = \{\langle M_1, M_2 \rangle \mid L(M_1) - L(M_2) \text{ is finite but not empty}\} $$

==Intuition==: $L \notin SD$ because even if we dovetail and magically know the placement of each string, there are infinite strings in $\Sigma^*$ and we can never test all of them to check for finiteness. 

==Reduction Intuition==: in the end when we reduce from $\overline{H}$:
- If $M$ doesn't halt on $w$ -> loops forever -> the difference is finite -> in $L$ 
- If $M$ halts on $w$ -> halts -> the difference is infinite or empty -> not in $L$ 

Since $R$ needs to return $\langle M_1, M_2 \rangle$, we should think how to build both with the above information in mind. Note that with the *erase-input* method we can manipulate a machine to always output $\Sigma^*$ or $\emptyset$, and that:
- $\emptyset - \{\varepsilon\} = \{\epsilon\}$ 
- $\Sigma^* - \{\varepsilon\} = \emptyset$ 

Observe how the 1st result is in $L$ and the 2nd result is not in $L$, so that's how we will build $M_1$ and $M_2$: $M_1$ will compute the *erase-input* method to become either $\emptyset$ or $\Sigma^*$, and $M_2$ will accept immediately if its input $x = \varepsilon$. 



$$ L = \{\langle M_1, M_2 \rangle \mid L(M_1) \cap L(M_2) \not= \emptyset\} $$==Intuition==: $L \in SD$ because we can build semidecider $S$ that dovetails $M_1$ and $M_2$ on every input $w \in \Sigma^*$. If both machines accept $w$ then $S$ accepts.

==Reduction Intuition==: Similar as previous one, since our result is to show the intersection includes something or nothing, we model our reduction after:
- $\emptyset - \{\varepsilon\} = \{\epsilon\}$ 
- $\Sigma^* - \{\varepsilon\} = \emptyset$ 

So we run $M_1$ with *erase-input* to make its result either $\Sigma^*$ or $\emptyset$, and model $M_2$ to be exactly $\varepsilon$. 


$$ L = \{\emptyset\} $$ 
==Intuition==: $L \in D$ because we can build a decider that reject every $w \in \Sigma^*$. Note that this is different from $L' = \{\langle M \rangle \mid L(M) = \emptyset\}$ because confirming $M$ accepts nothing requires it to go over every $w \in \Sigma^*$, which loops forever. 


$$ L = \{\langle M_1 \rangle \mid L(M) \subseteq ((L(M)\emptyset)^*-\{\epsilon\}\} $$

==Intuition==: $L \in D$ because the regex evaluates to $\Sigma^*$ so $L$ accepts everything. 

