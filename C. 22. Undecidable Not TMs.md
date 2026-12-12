> We want to show that some $CFL$'s aren't decidable via various methods. 

# Reduction via Computation History
---
- A **==🔴configuration**== of $M$ is a 4-tuple: (M's current state, the non-blank portion of the tape before+after the tapehead, the current character under the tapehead)
- A **==🔴computation history==** of $M$ is a string that encodes a *sequence of configurations*, and it **only exists if $M$ halts**. 

We can use computation history to assist reduction. Consider the following language that tries to decide if $CFG$'s can generate all strings:
$$ CFG_{ALL} = \{\langle G \rangle : G \text{ is CFG}, L(G) = \Sigma^*\} $$

First, define language $B_\#$ that accepts $\Sigma^*$ except the computation history of $M$ on $w$. 

Then we can construct a reduction algorithm:

1. Define PDA $P$ that accepts $\overline
2. From $P$, construct grammar $G$ that generates $B_\#$. 
3. Return $\langle G \rangle$. 

The reduction is correct because:

- $\langle M, w \rangle \in H \implies$ there exists a computation history of $M$ on $w$ $\implies G$ generates $B_\#$, but $B_\# \not= \Sigma^*$, so $G$ doesn't generate $\Sigma^*$ $\implies$ $G \notin CFG_{ALL}$. Oracle rejects. 

- $\langle M, w \rangle \notin H \implies$ there exists no computation history of $M$ on $w$ $\implies G$ generate $B_\#$ and $B_\# = \Sigma^*$, so $G$ generates $\Sigma^*$ $\implies$ $G \in CFG_{ALL}$. Oracle accepts. 


# Reduction from $CFG_{ALL}$ 
---

$$ CFG_= = \{\langle G_1, G_2 \rangle \mid G_1, G_2 = cfg, L(G_1) = L(G_2)\} $$
==🟢Synopsis==: if $CFG_{ALL} \in D$, then we can assume $G_1 \in  CFG_{ALL}$ and check for equivalence - obviously we can't because $CFG_{ALL} \notin D$. 

$Reduction:$ 
1. Construct $G_\#$ that generates $\Sigma^*$. 
2. Return $\langle G, G_\# \rangle$.

If $Oracle$ exists, then $C = Oracle(Reduction)$ decides $CFG_{ALL}$: 
- $\langle G \rangle \in CFG_{ALL} \implies L(G) = L(G_\#) = \Sigma^* \implies$ Oracle accept
- $\langle G \rangle \notin CFG_{ALL} \implies L(G) \not= L(G_\#) = \Sigma^* \implies$ Oracle reject 



$$ PDA_{min} = \{ \langle M_1, M_2 \rangle \mid M_2 \text{ is a minimalization of} M_1\} $$ ==🟢Synopsis==: Similar to the previous, we would assume one $M$ to accept everything and check for broken equivalence.

$Reduction$:
1. Construct $P_1$ from $M_1$ 
2. Construct $P_2$ with only one state so it accepts $\Sigma^*$
3. Return $\langle P_1, P_2 \rangle$ 

The reduction proof step is trivial and left as an exercise. 


# Reduction From $PCP$ 
---
