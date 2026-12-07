
$F$ is finite language, $R$ is regular language.

$$ \langle M \rangle \mid L(M) \subseteq F $$ $L \in \neg SD$. Impossible to loop over all $w \in \Sigma^*$ to check the entirety of $L(M)$.
$$ \langle M \rangle \mid L(M) \supseteq F $$ $L \in SD - D$. It's in $SD$ because can run $M$ on dovetailing mode to check if $w \in F$ belongs to $L(M)$, accept if all $w$ are accepted, but it may loop forever, so it's not in $D$. 


$$ \langle M \rangle \mid L(M) \subseteq R $$

It depends on $R$. If $R = \Sigma^*$, then $L \in D$ because all $M$ are valid for this condition. Else, it's the same case as question 1 where $L \in \neg SD$ 

$$ \langle M \rangle \mid L(M) \supseteq R $$

It depends on $R$. If $R = \emptyset$ then $L \in D$ because all $M$ works. If $R$ is finite, then it's the same as question 2. If $R$ is infinite, then $L \in \neg SD$ because we have to prove $L(M)$ is infinite (no can't do) and we reduce from $\neg H$. 

The reduction function is a bit more complicated:

```markdown
- save input x
- run M for |x| steps.
	- 
	- 
```


# Does Rice apply to above?
---
1. It works before we can prove the non-trivial property to *all* $F$ 
2. It doesn't work because the non-trivial properties only apply when $F \not= \emptyset$
3. It doesn't work because the non-trivial properties only apply when $R \not=  \Sigma^*$ 
4. It doesn't work because the non-trivial properties only apply when $R \not= \emptyset$ 

# Set 2
---

$$ \langle M \rangle \mid L(M) \in D $$
