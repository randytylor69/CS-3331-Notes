> Reduction is **proof by contradiction**: to show $L_1$ is not decidable, we assume it's decidable. That means we can use its decider $B$ as a **subroutine** that allows us to build a decider $A$ that decides $\text{HALT}$. But we know $\text{HALT}$ is undecidable, so $A$ doesn't exist, therefore $B$ doesn't exist, therefore `problem_2` is not decidable. 
# The Strat: Prove $L \not \in D$
---
1. Assume TM $Oracle$ that decides $L$ exists, reduce $HALT \rightarrow L$. 
2. Writes the reduction function $R(\langle M, w \rangle)$ 
	1. Construct $\langle M_\# \rangle$, where $M_\# (x)$ works as follows
	2. ... (usually you will run $M$ on $w$ plus 2~4 extra steps)
	3. Return $\langle M_\# \rangle$ 
3. Consider $C(\langle M, w \rangle) = Oracle(R(\langle M, w \rangle))$ that decides $HALT$

$$ \cases{\langle M, w \rangle \in H \implies...\implies...\implies...\implies \text{Oracle accepts} \\ \langle M,w \rangle \not \in H \implies ... \implies...\implies...\implies \text{Oracle rejects}}$$ 

 4. But since $HALT \not \in D$, $C$ does not exist $\implies$ $Oracle$ does not exist $\implies$ $L \not \in D$ 


# Example
---
$$ L = \{\langle M \rangle \mid \text{$M$ halts on $\epsilon$}\} $$ 
Assume TM $Oracle$ that decides $L$ exists, define a reduction function that Turing-reduces $HALT$ to $L$:
```txt
R(<M, w>):
	Define M_# that takes input x:
		1. Cleans tape and writes w
		2. Runs M on w
	Return <M_#>
```
Consider TM $C = Oracle(R(\langle M, w \rangle))$ that decides $HALT$:
 $$ \begin{cases} \text{If $\langle M, w \rangle \in HALT$ $\implies$ $M_\#$ halts on everything (including $\epsilon$) $\implies$ $M_\# \in L \implies $ Oracle accepts $\implies$ C accepts } \\ \text{If $\langle M, w \rangle \not\in HALT$ $\implies$ $M_\#$ loops forever (doesn't halt on $\epsilon$)$\implies$ $M_\# \not\in L \implies $ Oracle rejects $\implies$ C rejects } \end{cases}$$ 
 But since $HALT \not \in D$, $C$ does not exist $\implies$ $Oracle$ does not exist $\implies$ $L \not \in D$ 


# CSUS
---


