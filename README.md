# Stepwise Math Tutor

> Make any AI solve math MCQs the way a good teacher does on the board: **formula first, values substituted, every step shown, nothing skipped.**

Works in **Hindi, Urdu, Hinglish and English**.

## The problem this fixes

AI tutors often give the right answer but jump straight from the question to a half-simplified expression, so the student never learns *where* each term came from. For example, when expanding $(a+b)^2$ they write $2x$ and $2y$ without ever saying that it came from $2 \cdot a \cdot b$.

This repo gives you three ways to stop that:

| What | Where | Use it with |
|---|---|---|
| A **Claude skill** | [`skills/stepwise-math-tutor/SKILL.md`](skills/stepwise-math-tutor/SKILL.md) | Claude (add as a skill) |
| A **short prompt** in Hindi / Urdu / Hinglish / English | [`prompts/`](prompts/) | NotebookLM, ChatGPT, Gemini, any chat AI |
| A **fully solved model answer** | [`examples/`](examples/) | Paste it as an example (few-shot) so the AI copies the format |

## The format every solution follows

1. **Formula** - heading, then the full general formula and its name
2. **Given values** - say what each letter stands for
3. **Substitute** - put the values into the formula, in brackets
4. **Solve** - one operation per line, with the reason for each (where did the `2` come from? which terms were combined?)
5. **Answer** - the correct option
6. **Why the other options are wrong**

Fractions are written as real fractions (numerator over denominator), never as a slash.

## Quick start

### With NotebookLM / ChatGPT / Gemini
1. Open [`prompts/`](prompts/) and copy the prompt in your language.
2. Paste it as the first message (or into *Custom instructions*).
3. If the AI still skips steps, also paste [`examples/binomial-square-mcq.md`](examples/binomial-square-mcq.md) and say: *"Solve every question in exactly this format."* A solved example works far better than a list of rules.

### With Claude
Add the folder `skills/stepwise-math-tutor/` as a skill. Claude will then use it automatically whenever you ask it to solve or explain a math question.

## Repo layout

```
stepwise-math-tutor/
  skills/stepwise-math-tutor/SKILL.md   # the Claude skill
  prompts/
    hindi.md  urdu.md  hinglish.md  english.md
  examples/binomial-square-mcq.md       # model answer
  LICENSE
```

## Contributing

More languages, more worked examples (quadratics, trigonometry, percentages, probability) and fixes are welcome. Open an issue or a pull request.

## License

MIT
