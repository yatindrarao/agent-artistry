# agent-artistry

Skills, plugins, and other bits I use with coding agents day to day.

## Skills

| Skill | What it does |
| --- | --- |
| [proofread](skills/proofread/SKILL.md) | Proofreads a blog post before publishing — spelling, grammar, repetition, logic and factual errors, weak arguments, placeholder links. |
| [usage-coach](skills/usage-coach/SKILL.md) | Weekly audit of your coding-agent sessions against the agent's latest docs. Recommends features to adopt, skills to create and CLAUDE.md / AGENTS.md additions, ranked and backed by examples from your own work. |

## Using a skill

Skills are picked up from `.claude/skills/` in a project, or `~/.claude/skills/` for every project. Symlink the one you want:

```sh
# For a single project
mkdir -p /path/to/project/.claude/skills
ln -s "$PWD/skills/proofread" /path/to/project/.claude/skills/proofread

# Or for every project
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/proofread" ~/.claude/skills/proofread
```

Copying the directory works too, but then updates here don't reach it.

Invoke a skill by name: `/proofread content/posts/my-post/index.md`

## Adding a skill

One directory per skill under `skills/`, each with a `SKILL.md` whose frontmatter carries a `name` and a `description`. The `description` is what the agent matches against to decide the skill is relevant, so it should say both what the skill does and when to reach for it.

```
skills/
└── my-skill/
    └── SKILL.md
```
