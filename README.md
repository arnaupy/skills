# Skills

**Stop nodding along to AI. `/teach` makes it question you until you can explain it yourself.**

AI explains things so well that it feels like learning. A week later, it's gone. [`teach`](skills/teach/SKILL.md) turns that around: it asks, you answer in your own words, and it won't move on until you can say why.

<img src="docs/skill-map.svg" alt="Skill map for Git: commits 5 of 5, branches 4, merging 3, rebasing 2 and marked as now, resolving conflicts 1" width="640">

There is also [`research`](#research), which answers a question with checked, linked sources.

Free and open source, for Claude Code, Codex, Cursor and more.

## Install

It works in any agent that supports [Agent Skills](https://agentskills.io). Run this and pick yours from the list (Cursor, OpenCode, Windsurf, Amp and many more):

```bash
npx skills@latest add arnaupy/skills -g
```

`-g` makes it available in all your projects. Or use your agent's own installer:

<details>
<summary><strong>Claude Code</strong></summary>

```
/plugin marketplace add arnaupy/skills
/plugin install arnaupy-skills@arnaupy
```

Update:

```
/plugin marketplace update arnaupy
/plugin update arnaupy-skills@arnaupy
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add arnaupy/skills
codex plugin add arnaupy-skills@arnaupy
```

</details>

<details>
<summary><strong>Cursor</strong></summary>

```bash
npx skills@latest add arnaupy/skills -g -a cursor
```

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong></summary>

```bash
copilot plugin marketplace add arnaupy/skills
copilot plugin install arnaupy-skills@arnaupy
```

</details>

<details>
<summary><strong>A chat app without skills</strong></summary>

Paste the contents of [SKILL.md](skills/teach/SKILL.md) into a new chat, then say what you want to learn.

</details>

Pick one way per agent, or you'll get the skill twice. Then start a new session and say:

```
teach me git rebasing
```

or

```
/research should I use Playwright or Cypress for a new web app?
```

## How a lesson works

1. **It finds your level.** Up to five short questions. "I don't know" is a useful answer.
2. **It draws your map.** Every subskill from 0 to 5, what depends on what, and where you are now.
3. **It asks, one question at a time.** You always write the answer. There is no multiple choice, because that lets you guess.
4. **It helps when you're stuck.** New to something? It explains first. Wrong? It finds the belief behind the mistake and tests it with a real case.
5. **It checks that it stuck.** Old subskills come back without warning, and a high level stays provisional until you pass again another day.

If your agent can show HTML in the chat, you get the map and pictures inline. If not, the map is plain text.

A question looks like this:

> You made commits C and D on `feature`. Meanwhile, someone added E to `main`. You're on `feature` and run `git rebase main`.
>
> **What happens to C and D, and why?**

### Say this anytime

| Say | It will |
| - | - |
| `show progress` | Draw your map |
| `harder` / `easier` | Change the difficulty |
| `just tell me` | Explain this one, give no credit, and ask again later |
| `save state` | Give you a block to paste into another session |
| `resume from:` | Pick up from that block |

### Where it comes from

It started from Jane Street's `socratic-tutor` skill. I then reworked it using Plato's dialogues, learning research and studies of AI tutors. In [one experiment with 400 adults](https://arxiv.org/abs/2611.20061), people taught by a Socratic AI tutor scored higher than people given explanations, though it took them nearly twice as long. That study tested a different tutor, not this one.

## Research

[`research`](skills/research/SKILL.md) searches the web and gives you a short answer with a link for each claim. It tells you what it couldn't confirm. It's meant to run only when you call it by name.

It picks the depth from your question, or you can say it:

| Depth | For | Aims for | You get |
| - | - | - | - |
| `quick` | One fact | 15 seconds | An answer in chat |
| `standard` | Comparing a few options | 1 minute | An answer in chat |
| `deep` | Broad or important questions | 5 minutes | An HTML report and a summary in chat |

For `deep`, several agents search in parallel, another checks the main claims, and a last one checks the result against your question. If your agent can't run subagents, it does these steps itself and may take longer.

Name the sources you prefer and it searches them first. Say "only" and it stays there:

```
/research deep: what open-source tools exist for self-hosted web analytics? Only search GitHub.
```

It needs no API keys, just an agent that can search the web. For GitHub repos it looks at recent activity as well as stars.

## Make it yours

Fork it and change it. Each skill is a folder in `skills/` with a `SKILL.md`, and new folders are picked up automatically. Run `claude plugin validate .` to check your changes.

Found a lesson or an answer that went wrong? [Open an issue](https://github.com/arnaupy/skills/issues) with what you asked and what it said.

## License

[MIT](LICENSE). `teach` is based on the `socratic-tutor` skill by Jane Street, also under MIT, and keeps its [original license notice](skills/teach/LICENSE.md).
