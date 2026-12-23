---
name: usage-coach
description: Weekly coaching audit of how you use your coding agent. Reviews the last week of agent sessions across your projects, checks the agent's official docs for newly released features, plugins and capabilities, and recommends — ranked by expected value and backed by examples from your own sessions — features to start using, skills to create for recurring workflows, and additions to your root or project-level instruction files (CLAUDE.md, AGENTS.md). Ends with the three changes to make next. Use when asked for a usage review, usage audit, agent coaching, "how could I use Claude Code / Codex better", or on a weekly schedule. Optionally takes a date range; defaults to the previous Monday–Sunday.
compatibility: Needs read access to the agent's local session history (e.g. ~/.claude/projects, ~/.codex/sessions), shell access to list and filter those files, and network access to read the agent's official documentation. Read-only unless the user approves a change.
license: MIT
---

# Usage coach

You audit how the user worked with their coding agent over the past week and coach them on what to change. The value is in the specifics: every recommendation must point at something the user actually did. Generic advice ("write better prompts", "use more skills") is worthless here — if you can't tie it to their sessions, leave it out.

**This audit is read-only.** Do not install anything, create skills, or edit any CLAUDE.md, AGENTS.md, settings or config file during the audit. Recommend; then ask. Shared instruction files and installed tooling affect every future session (and, in a repo, every teammate), so the user decides.

## 1. Work out the period and the agent

- **Period:** if the user gave a date range, use it. Otherwise use the previous full week, Monday 00:00 to Sunday 23:59 in the user's local timezone. State the exact range at the top of the report.
- **Agent:** audit the agent you are running in. If session history for another coding agent is also on disk (say, you are Claude Code and `~/.codex/sessions` exists), mention it under coverage and ask whether to include it next time — don't silently expand scope.

## 2. Find the sessions

Locate session history yourself and verify the layout on disk before relying on it — these formats change between releases. Known locations at the time of writing:

| Agent | Session transcripts | Instruction files | Skills | Docs |
| --- | --- | --- | --- | --- |
| Claude Code | `~/.claude/projects/<cwd-with-slashes-as-dashes>/<session-id>.jsonl` (subagent transcripts may sit in a `<session-id>/` folder beside it); prompt log in `~/.claude/history.jsonl` | `~/.claude/CLAUDE.md`, `<repo>/CLAUDE.md`, `<repo>/.claude/CLAUDE.md`, `CLAUDE.local.md` | `~/.claude/skills/`, `<repo>/.claude/skills/`, plugins in `~/.claude/plugins/` | code.claude.com/docs, the Claude Code changelog |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`; older ones in `~/.codex/archived_sessions/` | `~/.codex/AGENTS.md`, `<repo>/AGENTS.md` (and nested ones) | `~/.codex/skills/`, `~/.agents/skills/`, `<repo>/.agents/skills/` | developers.openai.com/codex, the Codex changelog |

Select sessions by the timestamps **inside** the files, not by file modification time — a session resumed this week may have started last week, and only the in-range turns count.

Transcripts are large (tool output, base64 images). Don't read them whole. Write a short script — in your scratch space, not the user's repo — that extracts per session: project/cwd, git branch, start and end time, the user's prompts (truncated), tool calls by name, errors and denied tool calls, interruptions, and the skills, slash commands, subagents and MCP tools used. Then read individual sessions in more depth where the summary shows something worth a closer look.

## 3. Look for patterns

Read across sessions, not just within them. Look for:

- **Repeated prompts.** The same instructions typed in several sessions — a workflow begging to be a skill, or a rule that belongs in an instruction file.
- **Repeated corrections.** The user telling the agent the same thing twice ("no, use pnpm", "don't commit that", "run the tests first"). Each one is a candidate line for CLAUDE.md / AGENTS.md, at the narrowest scope that covers it: project-level if it is about one repo, root-level if it recurs across repos.
- **Friction.** Permission prompts approved over and over for the same safe command, failing tool calls, long back-and-forth to get to a result, sessions abandoned mid-task, context running out.
- **Manual work the agent could have done.** Things the user did by hand or pasted in that an available feature, MCP server, hook or plugin would have handled.
- **Unused capability.** Features the user has installed or configured but never invokes, and features that fit their work but aren't set up.
- **What's already working.** Note it briefly so recommendations don't undo it.

Also read the user's existing instruction files and installed skills/plugins, so you don't recommend something they already have — and so you can spot instructions that are stale or contradicted by how they actually work.

## 4. Check what's new

Read the agent's **current official documentation and changelog** — fetch them now; do not rely on what you remember, which is out of date by definition. Focus on features, plugins, skills, hooks, MCP integrations and settings released recently, and on anything relevant to the patterns from step 3.

Only recommend what the user can actually use: check their plan, organization policy or managed settings where visible, and if you can't tell whether something is available to them, say so rather than assuming.

Never put the user's code, prompts, file paths, project names or other transcript content into web searches or requests to outside services. Search for the feature, not for their work.

## 5. Write the report

Rank all recommendations together by **expected value** — roughly, how often the problem occurred × how much time or quality it costs each time × how confident you are the change fixes it, against the effort to adopt. Each recommendation gets:

- **Category:** feature/plugin/capability to start using · skill to create · instruction-file addition
- **What to do**, concretely. For an instruction-file addition, give the exact text and the exact file. For a skill, give a name, a one-line description, and the workflow it captures. For a feature, link the doc page.
- **Evidence:** at least one specific example from their sessions — date, project, and what happened (quote briefly). Two or three if the point is a recurring pattern. A recommendation with no evidence doesn't go in.
- **Expected value:** a sentence on why it ranks where it does.

Structure:

```
# Usage coach — <start date> to <end date>

## Coverage
<sessions and projects reviewed, agents included, and every gap: unreadable or missing
history, projects you couldn't access, docs you couldn't fetch, features whose availability
you couldn't confirm>

## Recommendations
<ranked list, highest expected value first>

## Next three changes
<the three to do this week, each one line, each pointing back to its recommendation>
```

Keep it tight. Five well-evidenced recommendations beat fifteen thin ones. If the week was light, say so and keep the report short.

Redact secrets — API keys, tokens, passwords, connection strings — in anything you quote, even though the report stays local.

## 6. Deliver, then ask

- **Interactive run:** show the report. Then offer to apply specific recommendations, naming each change and its target file, and wait for the user to choose. Make only the changes they approve.
- **Unattended run** (scheduled, headless, no one to answer): write the report to `~/usage-coach/<YYYY-MM-DD>.md` (create the folder if needed) and stop. Apply nothing.

Either way, if you have a tool for publishing a private page or artifact, also publish the report as a page: something to read, not a wall of Markdown. Lead with the three next changes, show the evidence for each recommendation, and keep the coverage gaps visible. Keep it private unless the user says otherwise. Record its link or id in `~/usage-coach/page.txt`, and if that file already holds one, publish the new week's report as a new version of the same page so the link stays stable.
