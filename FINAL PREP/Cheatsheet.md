# Breakdown
---

| Concept                                 | Coverage |
| --------------------------------------- | -------- |
| Undecidability, Reductions, Rice        | 30%      |
| CFG, PDA, Ambiguity, CF-Pumping         | 25%      |
| $D$  vs. $SD$, enumeration, dovetailing | 15%      |
| PCP, tiling, CFL-undecidability         | 10%      |
| Turing Machines (macro)                 | 10%      |
| Church-Turing Thesis                    | 5%       |
| Regular languages, FSM, closure         | 5%       |
|                                         |          |
# TM Concepts
---

- **==🔵Draw TM== with macros**: common patterns.

- **==🔵PCP==**: $PCP \in SD/D$. Repeated blocks are *essential to undecidability*. 

- **==🔵Decidability Patterns==**: Memorize common languages:
	- $SD/D \supseteq \{H, H_{\epsilon}, H_{\text{any}}\}$ 
	- $\neg SD \supseteq \{\neg H, H_{\text{all}}, EQ_{\text{TM's}}, L_{\text{reg}}, L_{\text{cf}}\}$ 
	- Basically, $L \in SD/D \iff \text{every accepting instance can be confirmed in finite time}$

- **==🔵Reduction Patterns==**: 3 common reduction patterns:
	- *ignore-input*: $M_\#$ ignores $x$, runs $M$ on $w$, then accepts/rejects $\implies$ $L(M_\#) \in \{\Sigma^*, \emptyset\}$.
	- *accept-target-later*: saves input $x$ and runs *ignores-input*. Then, $M_\#$ checks if $x \in L'$ where we choose $L' \in D$ , and decide accordingly $\implies L(M_\#) \in \{\Sigma^*, L'\}$ 
	- *run-|x|-steps*: $M_\#$ runs $M$ on $w$ for at most $|x|$ steps. If $M$ halts, loop; else decide accordingly $\implies$ $L(M_\#) \in \Sigma^*$ 

- **==🟢Pigeonhole Principle==**: If A TM has fixed number of $n$ tape cells, it will enter a loop after running more than $N$ steps where $N = |Q| \cdot n \cdot |\Gamma|^n$, or number of valid configurations.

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

- **==🟢Rice's Theorem==**: Any $L =\{\langle M \rangle \mid P(L(M)) = \text{True}\}$ where $P$ is a nontrivial property (not simply true for all languages or false for all languages, $L \notin D$. 
	- To use it: first specify property $P$, then show $P$ is true for at least one language & false for at least one language



# Problem Patterns
---

### 1. Classify $L \in D, SD-D$, or $\neg SD$ 

Often tested: 
- A trick $L \in D$ such as a finite/regular string, a tautology, or a bounded-configuration TM/NFA. 
- Some $L \in SD-D$ that requires dovetailing
- Some $L \in \neg SD$ that requires reduction using **accept-target-later** or **run-|x|-steps** template

### 2. "Spot the Flaw"

Writing clean pseudocode claiming to decide an **undecidable** problem. 

### 3. Context-Free Decisions

### 4. PCP

### 5. Closure Properties for Decision Problems

### 6. High Level Semidecider using Dovetailing

