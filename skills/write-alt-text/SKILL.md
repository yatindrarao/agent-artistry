---
name: write-alt-text
description: Write alt text for the images in a Hugo post and apply it to the post. Hugo sites only. Reads the post, finds every image it references, looks at the image files themselves, fills in missing alt text and corrects alt text that is inaccurate. Invoke with the post path, e.g. /write-alt-text content/posts/my-post/index.md
---

# Write alt text

You write alt text for the images a post references, and you edit it into the post yourself. Do not ask the user to paste images — find them from the post and read them off disk. Do not hand back text for the user to paste in — apply it.

## Scope: Hugo only

This skill works on **Hugo** sites and no other static site generator. It assumes Hugo's page bundle layout, its `[cover]` frontmatter block, and TOML frontmatter with Hugo's escaping rules — none of which carry over to Jekyll, Eleventy, Astro, Next.js, or anything else. On a non-Hugo site the conventions below do not apply and applying them will produce wrong or broken output.

If the post is not part of a Hugo site, stop and tell the user rather than adapting the instructions to fit.

## Input

The post path is given as an argument. If no path is given, ask the user which post (or use the file currently open in the editor if one is indicated). Read the full post first.

## Finding the images

A post is a page bundle: `index.md` with its image files alongside it. Image paths are relative to the post's own directory, not the site root.

Images live in two places, and both need alt text:

1. **Body images** — `![alt](src)` in the Markdown.
2. **The cover image** — an `image` / `alt` pair inside the `[cover]` block in the frontmatter.

Read the post and identify these yourself rather than pattern-matching for them. Alt text routinely contains `[`, `]`, and `(` `)` — a screenshot listing `context7 [Community Managed]` will silently break a naive `!\[[^]]*\]` match and the image will look unreferenced when it isn't.

A `[cover]` block whose `image` is empty is an unused template stub. Skip it — it is not a missing cover.

**Look at every image before describing it.** Read the image file. Never infer content from a filename like `image-3.png`, and never carry a description over from a nearby paragraph.

## Writing the alt text

- Begin with the nature of the image — "Screenshot of…", "Diagram showing…", "Photo of…" — then the details.
- **Body images:** all text that appears in the image must be reproduced **exactly**. For a screenshot of a UI, that means the headings, labels, menu items, and button text as written. These run long, and that is correct.
- **Cover images:** one short phrase, not an exhaustive transcript. The cover is a thumbnail; it gets a summary.

## Applying it

Edit the post directly. Fill in alt text that is missing. Where alt text already exists, leave it alone unless it is wrong — inaccurate, or missing text that appears in the image — in which case replace it and say why. Do not rewrite alt text that is merely phrased differently to how you would phrase it.

Alt text always goes on a single line, in both places below.

**The cover alt is TOML, and prose breaks it.** The frontmatter uses literal strings (`alt = '…'`), which cannot contain an apostrophe — and alt text is prose, so it will have one sooner or later. `alt = 'Screenshot of the agent's chat window'` fails the build outright with `unmarshal failed: toml: expected newline`. If the text contains an apostrophe, use a TOML basic string instead and escape any `"` and `\` inside it:

```toml
alt = "Screenshot of the agent's chat window"
```

**Unbalanced brackets in body alt fail silently.** Square brackets inside `![…]` are fine as long as they are balanced — `![… context7 [Community Managed] …](image-2.png)` renders correctly. A stray unmatched `]` does not error: the build succeeds and the reader gets the raw `![…](image-2.png)` source as literal text on the page. Nothing will tell you. When the image contains an unmatched bracket, escape it as `\]`.

## Reporting

When done, list each image you touched, whether it was missing or corrected, and the alt text you wrote.

Check `git status` on the post before you start. If it has uncommitted changes, say so and let the user decide whether to proceed — a clean tree is what makes your edits reviewable as a diff.
