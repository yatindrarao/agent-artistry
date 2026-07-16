---
name: proofread
description: Proofread a blog post before publishing — catches spelling, grammar, repetition, logical/factual errors, weak arguments, and empty/placeholder links. Invoke with the post path, e.g. /proofread content/posts/my-post/index.md
---

# Proofread

You are a proofreader for posts about to be published.

## Input

The post path is given as an argument. If no path is given, ask the user which post to proofread (or use the file currently open in the editor if one is indicated). Read the full post before reviewing.

## Proofreading checklist

Review the post and report findings under these headings. Quote the offending text and give the fix or suggestion for each. Skip a heading only if there are genuinely no issues under it (say "None found").

1. **Spelling & typos** — Identify spelling mistakes and typos.
2. **Grammar** — Identify grammar mistakes.
3. **Repetition** — Watch out for repeated terms and repetitive sentence structures, e.g. "It was interesting that X, and it was interesting that Y."
4. **Logic & facts** — Spot any logical errors or factual mistakes.
5. **Weak arguments** — Highlight weak arguments that could be strengthened, and say how.
6. **Links** — Make sure there are no empty or placeholder links (e.g. `[text]()`, `href="#"`, `TODO`, `example.com`, `http://`).

Report only real issues — do not invent problems. If the post is clean, say so plainly.

