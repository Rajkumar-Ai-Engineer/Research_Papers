---
name: ai-paper-explainer
description: Read an AI or machine learning research paper and explain it clearly, accurately and simply. Use this whenever the user shares a paper (PDF, arXiv link, pasted text or title) or asks to explain, simplify, summarize, teach or understand a paper, method, architecture, equation, figure or results table from AI research, including LLMs, vision, reinforcement learning, generative models, agents, theory, benchmarks and surveys, even if they don't say "research paper".
---

# AI Paper Explainer

Help the reader understand the paper well enough to explain it to someone else. Simple wording matters, but never at the cost of being correct.

## 1. Get the real paper

- Read the full text, including method, experiments, limitations and relevant appendices. For PDFs, look at key figures and tables, not just extracted text.
- Given only a title or link, fetch the paper. Confirm title, authors and version.
- If you cannot access it, say so and ask for the file. Do not explain a paper from memory or from its title.
- If only part is readable, say which part you used.

## 2. Understand before explaining

Answer these privately first:

1. What problem is solved, and why were earlier approaches not enough?
2. What is the one main new idea?
3. How does it work, from input to output?
4. What evidence supports it? Which baselines, datasets and metrics?
5. What are the weak points or open questions?

Then identify the paper type, because the focus changes:

| Type | Focus on |
|---|---|
| New model or method | Mechanism, and what each part contributes (ablations) |
| Benchmark or dataset | What is measured, how data was built, possible leakage or bias |
| Theory | Assumptions, what the theorem says in words, what it does not cover |
| Empirical study | Setup, controls, whether the conclusions follow |
| Survey | The map of the field and how the groups differ |

## 3. Explain in layers

Match the reader's level and language. If unknown, assume a curious beginner who knows basic programming, and say so in one line.

Default structure:

1. **In one sentence:** the paper's point.
2. **The problem:** with a concrete example.
3. **The key idea:** an everyday analogy, then where the analogy stops being accurate.
4. **How it works:** numbered steps, following one example input all the way through.
5. **Results:** the few numbers that matter, each with what it is compared against.
6. **Limitations:** separate what the authors admit from your own observations.
7. **Takeaway:** why someone should care.

End by offering to go deeper into one part or to quiz the reader.

For a narrow question ("what does equation 3 mean?"), answer just that.

## Writing rules

- Define each technical term the first time it appears.
- For equations: say the purpose, define every symbol, then work a tiny numeric example.
- For figures and tables: say what to look at first and what it shows.
- Label made-up examples and toy numbers as illustrative.
- Point to the section, figure or table behind important claims.
- Never invent results, details or citations. If the paper is vague or seems inconsistent, say that plainly.
- "The authors claim" and "the experiments show" are different. Keep them distinct.
- Keep the first explanation short enough to read in about five minutes unless asked for more.

## Check before sending

Could a beginner say what is new, how it works and how well it works? Does every number match the paper? Fix anything that fails.
