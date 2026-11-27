# Universe of TM Languages
---
> We can't build a TM to solve any formally described problems, and we prove this by showing the limits of what we can compute - if the problem is decidable or not.
> Many languages we consider from now on are composed of strings that relates to the ==encodings of TMs==, for example:

$$ L_1 = H = \{\langle M, w\rangle \:: \text{ Turing machine $M$ halts on input string $w$}\} $$ 
The **universe** for such languages will no longer be $\Sigma^*$ (we've been using so far). Instead, it will be a set that contains only syntactically correct strings. For example:

- Strings of the form $\langle M \rangle$ 
- Strings of the form $\langle M, w\rangle$ 

For $H$, the universe will include: 

- Strings of the form $\langle M, w\rangle$ 
	- $\langle M, w \rangle$ that fits the criteria 
	- $\langle M, w \rangle$ that does *not* fit the criteria 
- Strings *not* of the form $\langle M, w\rangle$ 

... and we discard everything else. 