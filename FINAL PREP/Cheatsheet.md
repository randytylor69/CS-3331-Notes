- **==🔵Decidability Patterns==**: Memorize common languages:
	- $SD/D \supseteq \{H, H_{\epsilon}, H_{\text{any}}\}$ 
	- $\neg SD \supseteq \{\neg H, H_{\text{all}}, EQ_{\text{TM's}}, L_{\text{reg}}, L_{\text{cf}}\}$ 
	- Basically, $L \in SD/D \iff \text{every accepting instance can be confirmed in finite time}$

- **==🔵Reduction Patterns==**: 3 common reduction patterns:
	- *ignore-input*: $M_\#$ ignores $x$, runs $M$ on $w$, then accepts/rejects $\implies$ $L(M_\#) \in \{\Sigma^*, \emptyset\}$.

	- *accept-target-first/later*: try this if *ignore-input* doesn't work for the one of the mapping cases. Saves input $x$ and runs *ignores-input* either *before* or *after* checking if $x = L'$ in which $L'$ is a custom language we choose to make $M_\#$ pass one of the mapping cases. $\implies L(M_\#) \in \{\Sigma^* \text{ or } \emptyset, L'\}$

	- *run-|x|-steps*: $M_\#$ runs $M$ on $w$ for at most $|x|$ steps. If $M$ halts, loop; else accept $\implies$ $L(M_\#) \in \{\Sigma^*, \text{finite} \}$  

- **==🟢Pigeonhole Principle==**: Immediately validates $L \in D$. ==🔴*ONLY WORKS WHEN*== A TM has fixed number of $n$ tape cells, it will enter a loop after running more than $N$ steps where $N = |Q| \cdot n \cdot |\Gamma|^n$, or number of valid configurations.

- **==🟢Complement Theorem**==: 
![[Pasted image 20261205163700.png|320]]
- **==🟢Enumeration & Shortlex Enumeration==**: 
	- General `enum` prints every $w \in L$ in *any* order, repeats allowed. $L \in SD$ if there exists a TM that `enum` it. 
	- Shortlex `enum` prints every $w \in L$ in lexico + shortest-first order. $L \in D$ if there eixsts a TM that `shortlex-enum` it. 

- **==🟢Dovetailing**==: Run $M$ on every $w \in \Sigma^*$ without stuck on one single loop. 

- **==🟢Church-Turing Thesis==**: Finite algorithms are TMs; proposed "super-mechanisms" fail because they violate finite definitions (i.e. infinite-state FSMs, detecting non-acceptance).

- **==🟢Mapping vs. Turing Reductions==**: $R_{\text{turing}} \supseteq R_{\text{mapping}}$ 
	- $R_{\text{mapping}}$ requires $f$ where $w \in L_1 \iff w \in L_2$ and *immediately return* $Oracle$. 
	- $R_{\text{mapping}}$ between $L_1, L_2 \in D$ has edge cases $L_2 \in \{\emptyset, \Sigma^*\}$ 
	- $R_{\text{turing}}$ is above but we can flip $Oracle$ to accomodate $C(x)$ when proving $L \notin D$ but *forbidden* when provind $L \notin SD$

- **==🟢Rice's Theorem==**: $\{\langle M \rangle \mid P(L(M))\} \in \neg D$.
	1. Prove the property is **semantic**: it's about $L(M)$ and not the structure of $M$. 
	2. Prove the property is **non-trivial**: give one $M$ that's in $L$ and one that's not in $L$.  

# Problem Patterns
---

### 1. Classify $L \in D, SD-D$, or $\neg SD$ 

- $L \in D$ such as a regular string, tautology, or $M$ with limited tape. 
	- i.e. $\{M \mid L(M) \in SD \}$ %%tautology: every string accepted by M will also be accepted by a SD since M is a form of SD%%
		$\{M \mid L(M) \cap \{a,b\}\}$ %% tautology: intersection with a finite set will also be finite%% 
		$\{M \mid L(M),\neg L(M) \text{ are finite}\}$ %%always false%%
	
- $L \in SD-D$: has "*at least...*" and only check finite stirngs.

- $L \in \neg SD$: $M$ needs to check all $w \in \Sigma^*$: 
	- Requires proving $M$ does *not* accept other strings 
	  i.e. $\{M \mid M \text{ only accepts }w\}$ -> ==🟢*check-input-first*==
	- Global properties of $L$ (unless tautology)
	  i.e. $\{M \mid \neg L(M) \in SD\}$, $\{M \mid L(M) \text{ is regular}\}$

### 2.  Mapping Reduction

- Reduction from $H$ or $\neg H$ to $L \implies$ $L \notin D$ or $SD$ 
- Reduction from $L$ to $H$: if $L \in D, SD$ then:
	1. define $\langle M_\# \rangle$ and how it works
	2. output $\langle M_\#, \varepsilon \rangle$ that halts/doesn't halt accordingly. 
	- **cannot reduce from $L \in \neg SD$ to $H$**
### 3. Ambiguous + Context-Free Grammars

Test your understanding of grammars. A few things to memorize:

- How to reduce $CFG_{ALL}$ from $H$ and $\overline{H}$ 
- How to reduce $CFG_=, PDA_{MIN}$ from $H$ 
- How to reduce $\text{IntEmpty}, CFG_{unambig}$ from $H$ 
- Examples context-free grammar. (i.e. $L(G) \in \{\Sigma^*, a^nb^n, ...\}$)

### 4. PCP / Tiling

For $PCP$:
- $PCP \in SD$ with $S$ that checks all solutions of length 1 -> 2 -> 3 -> ... 
- $PCP \notin D$ because there are infinitely unique configurations. 
- $PCP$ has no solution if:
	- $|\text{top strings}| \geq or \leq |\text{bottom strings}|$ 
	- for the equal length (top + bottom) strings, they don't match

For $TILES$:
- $\neg TILES \in SD$ by lexicographically enumerating all the tile combinations of tile count 1 -> 2 -> 3 -> ... if, for any combination, we hit a dead end (no valid solution exists), then we halt and accept. 
- Unary Alphabet $TILES \in D$ 

### 5. REG / CF Languages
---
- To prove any operation $OP(L)$ closes regular / cf languages: 
	1. $L_{reg}$ closed under intersection so intersect $OP(L)$ with a $L_{reg}$ and see if result is regular. A common pattern is:
	    $OP(L): \#_{a}(w) = \#_b(w)$ 
	    $L_{reg}:a^*b^*$
	    Result: $a^nb^n \notin regular$ 

