---
name: how-skills-load
description: Use when writing, splitting or shortening an agent skill, or when an agent stops following one in a long conversation. Covers what enters the context, what survives compaction and where each rule belongs.
---

# How skills load, and what survives a long conversation

A skill guides the agent only while its text is in the context. Two moments decide that: when the
skill is loaded, and when a long conversation is compacted (replaced by a summary to free space).

**The limits and tables on this page are about Claude Code.** Other harnesses, such as Kiro and
GitHub Copilot, read the same `SKILL.md` format and have their own loading rules, which were not
checked here. The advice in "Write for this" is safe in any of them; for the numbers, read the
manual of the tool you use.

## Harness, model or both

The harness is the application around the model. It builds the text that goes to the model in each
request, and the model sees nothing else.

| Behaviour | Decided by |
|---|---|
| What enters the context when a session opens | Harness |
| How much of a skill comes back after compaction | Harness |
| Which hooks run, and when | Harness |
| When compaction starts | Both: the harness sets the threshold, the model sets the size of the window |
| Which skill fits a request | Both: the harness lists the descriptions, the model picks |
| How well the agent follows the text it has | Model, helped by clear wording in the skill |

So the same model in another harness follows other loading rules, and a new version of the harness
can change them while the model stays the same.

## Write for this

1. Put the rules that cannot be forgotten at the top of `SKILL.md`. When Claude Code shortens a
   skill, it keeps the start of the file.
2. Keep every such rule in `SKILL.md` itself. Reference files are for tables, examples and detail.
3. Keep `SKILL.md` under 500 lines, and move the detail to reference files.
4. Open the description with the main use case, in the words the user would type. The description is
   what decides whether the skill gets loaded.
5. Word guidance for the whole task: "run the tests after every edit", not "run the tests".
6. A rule for every conversation belongs in the instructions file that the harness always loads
   (the root `CLAUDE.md` in Claude Code).
7. A rule that must hold every time, with no judgment involved, belongs in a hook.

## Claude Code: what the manual says

Read in December 2026.

| Moment | What enters the context |
|---|---|
| The session opens | The name and description of each skill. The list has a budget, 1% of the context window; over it, the least used skills lose their description and keep the name. Each description is cut at 1,536 characters. |
| The skill is invoked | The whole `SKILL.md`, once. It stays for the later turns. |
| The file changes after that | Nothing. The conversation keeps the old text until the skill is invoked again. |
| The agent opens a reference file | The text of that file, like any other file it reads. |

| Before compaction | After it |
|---|---|
| Root `CLAUDE.md`, rules without `paths:`, auto memory | Reloaded from disk |
| Skill names and descriptions | Rebuilt from the current skills (version 2.1.304 or later) |
| Skills that were invoked | The first 5,000 tokens of each, up to 25,000 in total, starting from the most recently invoked. Older ones can be dropped entirely. |
| Files the agent read or edited | The paths of up to five recently modified files (version 2.1.345 or later), without their text. The manual does not name a skill's reference files, so expect to read them again. |
| `CLAUDE.md` in subfolders, rules with `paths:` | Reloaded on demand |
| `SessionStart` hooks with the `compact` matcher | They run, and their output is added. Each output is capped at 10,000 characters; a longer one becomes a file path and a preview. |

## Claude Code: what was measured

One harness and one model: the Claude Code desktop application, version 2.1.358, with Claude Opus
5.6, in 11 automatic compactions across 5 conversations.

| | Manual | Measured |
|---|---|---|
| Limit per skill | 5,000 tokens | One skill of about 123,000 characters came back cut at 60,000, with a notice at the end. The others, up to about 25,000, came back whole. |
| Limit for all skills | 25,000 tokens | Seven skills came back whole, about 122,000 characters together |
| Text that comes back | The most recent invocation | The same: the text as it was when invoked, even if the file changed later |

The reason for the difference in the limits is unknown, and it can change with a version. Write for
the limits in the manual.

## When the agent stops following a skill

- The conversation was compacted: load the skill again.
- The skill was edited during the conversation: load it again, or open a new conversation.
- The rule sits in the part that was cut, or only in a reference file: move it up.
- The text is in the context and is still ignored: this one is the model. Reword the rule so that it
  applies to the whole task, or turn it into a hook.

## A hook that puts a skill back

In Claude Code, a `SessionStart` hook with the `compact` matcher can print a skill after each
compaction. Check first whether the application already brings it back. In the measurement above, a
hook that always printed two skills made both arrive twice, all 11 times. Print the skill only when
it was never invoked in that conversation, when the file changed since then, or when it is longer
than what the application returns.

## Sources

- [Skills](https://code.claude.com/docs/en/skills): loading, limits, "Skill content lifecycle"
- [Context window](https://code.claude.com/docs/en/context-window): "What survives compaction"
- [Hooks](https://code.claude.com/docs/en/hooks): the `compact` matcher and the output cap
