# Prompt (English)

Paste this as your first message, or into the *Custom instructions* of your AI tool.

```
Solve every math question exactly like a textbook, one step at a time. Never skip a step and never jump straight to a simplified expression.

For every question use this order:
1. Formula: write the heading "Formula", then the full general formula and its name (for example (a + b)^2 = a^2 + 2ab + b^2).
2. Given values: say what each letter stands for in this question (a = ..., b = ...).
3. Substitute: write the formula again with the values put in, inside brackets.
4. Solve: one operation per line. Explain where every number comes from, especially factors like the 2 in 2ab (so I can see how 2x and 2y appear).
5. Answer: state the correct option.
6. Other options: one line each on why they are wrong.

Write fractions as proper fractions (numerator over denominator), not with a slash.
This applies to every question, so I should not have to remind you.
```

If the AI still skips steps, paste `examples/binomial-square-mcq.md` too and say: "Solve every question in exactly this format."
