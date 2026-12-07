
# But first, some definitions
---
$L \in D$
- The outer machine $S$ halt on every input $\langle M \rangle$ (If $M$ accepts -> $S$ accepts. If $M$ rejects -> $S$ rejects)

$L \in SD-D$ 
- The outer machine $S$ only halt on $\langle M \rangle$ if $M$ accepts. If $M$ rejects -> $S$ loops forever
- You can catch $M$ in finite time doing one specific thing

$L \in \neg SD$ 
- The outer machine $S$ cannot halt even if $M$ accepts. 
- The outer machine $S$ cannot halt because $M$ will never halt. 

$L(M)$
- The language accepted by $M$
- Every string $w \in L$ is accepted by $M$ ($w$ fits the given condition)

Semidecider $R$ steps:
	- If $M$ accepts infinitely many languages, $M_\#$ would run $M$ on $w$ for $|x|$ steps. If $M$ halts then reject; else accept. 
	- If $M$ never accepts anything, $M_\#$ would run $M$ on $w$. If $M$ halts then accept $x$. 

# Set 1
---
1. $L \not \in SD$ because we cannot construct a semidecider $S$ for $L$: When running one $M$ on every $w \in \Sigma^*$ to see if $L(M)$ only contains $a$ or $\emptyset$, it might take forever to find $a$ -> that one $M$ loops forever (cannot halt because no $a$ has been found) -> $S$ never accepts and loops forever, waiting for that one $M$ to finish. 

2. $L \in SD - D$ because we can build a semidecider $S$ for $L$: $M \in L$ as long as $M$ accepts the string $a$, we don't care about any other input $w \in \Sigma^*$ -> so we're just running all $M$ on $a$ and $S$ accept when $M$ accept. 

3. $L \in \neg SD$ because we cannot build a decider for $L$: first we have to loop over all $M$ and check if $M$ only accepts $a$, but it might take forever to find a suitable $M$ so the decider never halts. 

4. Same as 2, draw Venn Diagram

5. $L \in D$ because it's a tautology; draw Venn Diagram. The decider only needs to check if input is a valid encoding. 

6. $L \in D$ because it's a tautology; $L((a+b)^*)$ is everything. The decider only needs to check if input is a valid encoding. 

# Set 2
---

1. $L \in \neg SD$ because the outer machine $S$ cannot halt even if $M$ accepts its input - there are infinite correct inputs $w \in a^*$ and $M$ has to accept all of them, so $M$ loops forevver. Reduce from $\neg HALT \in SD -D$ instead of $HALT$. ==🔵Use 2 definitions==

2. Same as 1.

3. $L \in SD - D$ because it's essentially asking if $L(M)$ contains at least one string in $a^*$. Build semidecider $S$ for $L$: 
	- $S$ without dovetailing might loop forever: suppose we feed $\epsilon$ to $M$ but $M$ loops forever on epsilon. We know that $M$ accepts $a$ (the next input) - but $M$ will never get to $a$ since it's stuck evaluating $\epsilon$, so the semidecider never accepts.
	- $S$ with dovetailing will eventually make $M$ run every input $w \in a^*$, so if $M$ accepts then $S$ accepts. 
	
4. $L \in D$ because tautology. 

# Set 3
---

1. $L \in D$ because we can build decider $Q$ for $L$. 
	- Originally, we might build $Q$ like this: run $M$ on $w$, if $M$ visits more than $k$ squares -> reject. Else -> accept.
	- This is problematic: what if $M$ loops on square 1 and 2 forever and $Q$ never halts? We need to set a max $N$ amount of steps that $M$ can run, and $Q$ will halt if $M$ halts before/at this new bound. How to design $N$?
	- We know $N$ cannot just be any number. If $N = 5$ and we halted $Q$ when $M$ had worked 5 steps, this doesn't mean $M$ will visit at most $k$ squares - what if $M$ will visit 67 squares, but we halted it early? We also know that $N$ cannot be infinitely large because then it's just an infinite loop.
	- The clever solution to $N$ is the maximum number of possible configurations for $M$. Because if $M$ has worked more than $N$ steps, then it **must** have repeated an existing configuration, meaning $M$ has entered some sort of loop and will simply loop forever. The nice thing is that if $M$ never exceeds the $k$ square upperbound through all of its possible configurations, then no matter how many steps afterwards if will never exceed the upperbound again, so we can safely halt $Q$ and accept. 
	- Therefore, $Q$ works like this: we will run $M$ for $N$ steps and count number of visited states:
		1. If $M$ visits $k+1$ squares, then reject.
		2. If $M$ halts, then accept.
		3. Accept ($M$ has reached all possible configs and is now looping)

2. $L \in SD - D$. 
	- We know $L \in SD$ because we can build a simple decider: Run $M$ on $w$ for $N$ (number of configurations for $M$) times. If $M$ halts, then $S$ accept. 
	- To prove $L \not \in D$, we reduce $HALT \rightarrow L$. Erase $x$, write $w$, and we will write a $\#$ by the end of $w$. Run $M$ on $w$. For each move of $M$ we will move $\#$ one square to the right, so it uses a countable amount of input. 