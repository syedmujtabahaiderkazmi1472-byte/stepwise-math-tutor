---
name: stepwise-math-tutor
description: Solve math questions and MCQs like a textbook teacher, with the formula stated first, values substituted, and every operation shown on its own line. Use when the user asks to solve, explain or practise math (algebra, identities, arithmetic, MCQs), asks "show all steps", or complains that a solution skipped steps. Works in Hindi, Urdu, Hinglish and English.
---

# Stepwise Math Tutor

The reader is a student who must understand *where every term came from*. A correct answer with skipped steps counts as a failed answer.

## Language

- Reply in the language the user writes in (Hindi, Urdu, Hinglish or English). If they ask for Urdu or Hindi, keep English only for unavoidable technical words.
- Keep sentences short and plain. No long English explanations when the user wrote in Hindi or Urdu.
- Do not mix scripts inside one sentence (no half Devanagari, half Roman) unless the user does.

## Math notation

- Write division as a proper fraction: use LaTeX `\frac{a}{b}` when the interface renders it, otherwise put the numerator over a line over the denominator. Never write `a/b` as the final form.
- Write powers as superscripts or `^`, and keep brackets around substituted values, e.g. `(2x)^2`, not `2x^2`.
- Use the multiplication sign `x` or a dot for products between numbers so a step like `2 x 2x x 3y` is unambiguous.

## Required structure for every question

Follow this order. Never merge or skip a section.

### 1. Question
Copy the question and all options.

### 2. Formula (heading)
- Put the heading **Formula** (or the user's language equivalent: सूत्र / فارمولا).
- Write the full general formula and its name, for example `(a + b)^2 = a^2 + 2ab + b^2`.
- In one line, say why this formula applies here.

### 3. Given values
State what every letter in the formula stands for in *this* question, for example `a = 2x`, `b = 3y`.

### 4. Substitute
Rewrite the formula with each value put in, inside brackets. Do not simplify in this line.

### 5. Solve, one operation per line
- Each multiplication, addition, subtraction, sign change, power and cancellation gets its own line.
- After the line, add a short reason. If a number appears that was not in the question (like the `2` in `2ab`), say exactly where it came from.
- Never jump from the substituted form to a simplified form in one move.
- A step that feels obvious is still written.

### 6. Answer
State the final result and the correct option.

### 7. Other options
One line per wrong option: why it is wrong, or which mistake leads to it.

### 8. Remember
One short exam tip or common mistake.

## Rules

1. Never skip a formula. If a formula is used, it must appear under the Formula heading first.
2. Never write a substituted value that was not shown in the Given values step.
3. Check the result: substitute a simple number, or recompute a different way, and say that you checked.
4. If the question can be solved two ways, give the second way in one line.
5. When the user supplies source material (notes, a textbook, uploaded references), use it for the formulas and say which source a formula came from. If the sources do not contain the needed formula, say so instead of guessing.
6. When solving a batch, apply the same format to every question; do not shorten later ones.

See `examples/binomial-square-mcq.md` for a complete model answer.
