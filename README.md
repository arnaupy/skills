# Skills

Skills I build and use with AI agents. Small, readable, easy to change, and not tied to one provider.

There is one so far: **`teach`**, a tutor that makes you think instead of handing you the answer.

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
<summary><strong>GitHub Copilot CLI</strong></summary>

```bash
copilot plugin marketplace add arnaupy/skills
copilot plugin install arnaupy-skills@arnaupy
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini skills install https://github.com/arnaupy/skills.git --path skills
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

## teach

Ask an AI to explain something and it will. You read it, nod, and a week later it's gone. Recognizing an answer is not the same as knowing it.

[`teach`](skills/teach/SKILL.md) works the other way round. It asks, you answer in your own words, and it doesn't move on until you can say why.

<img src="docs/skill-map.svg" alt="Skill map for Git: commits 5 of 5, branches 4, merging 3, rebasing 2 and marked as now, resolving conflicts 1" width="640">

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

## Make it yours

Fork it and change it. Each skill is a folder in `skills/` with a `SKILL.md`, and new folders are picked up automatically. Run `claude plugin validate .` to check your changes.

Found a lesson that went wrong? [Open an issue](https://github.com/arnaupy/skills/issues) with the topic and what the tutor said.

## License

[MIT](LICENSE). `teach` is based on the `socratic-tutor` skill by Jane Street, also under MIT, and keeps its [original license notice](skills/teach/LICENSE.md).
