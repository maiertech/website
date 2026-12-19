---
title: Skills guide
description: How to manage agentic skills.
---

## Types of skills

In my everyday work, I use these three types of skills:

- **Craft skill:** makes the agent better at producing a specific kind of work, e.g. Nuxt UI code.
  It applies whenever the agent works in that domain.

- **Reference skill:** tells the agent where to find the facts, e.g. documentation or an API, rather
  than how to do the work.

- **Workflow skill:** walks you through a process you want to follow, e.g. a code review. It has a
  beginning and an end.

With newer, more capable models, I need fewer craft and reference skills. But I still rely heavily
on workflow skills that tie into my preferred workflow or my team's workflow. My workflow skills are
user-invoked, never agent-invoked: I trigger them myself.

## Installing skills

You can install skills from [skills.sh](https://skills.sh) with the Skills CLI: `npx skills add` for
project skills and `npx skills add -g` for global skills. `npx skills` runs without a local
installation. Alternatively, you can install the Skills CLI via Homebrew: `brew install skills`.
With the Homebrew install, you can drop the `npx` prefix from the commands on this page.

Skills can be malicious. Distrust any skill whose source you cannot verify, and read every skill
before you install it.

## Where to install skills

Craft and reference skills tend to be project skills, installed into `.agents/skills` in your
project. Workflow skills tend to be global skills, installed into `~/.agents/skills`. Both
directories are de facto standards, and the Skills CLI uses them by default. Some agents still roll
their own skill directories, e.g. Claude Code.

## Home repo pattern

To avoid agent-specific directories, I follow Matt Pocock's
[home repo pattern](https://www.aihero.dev/the-home-repo-pattern): I install my global skills as
project skills in a home repo and point my harness at a clone of that repo. This keeps my skills
under version control, which also syncs them across machines.

## Skills CLI

| Command                  | Description                    |
| :----------------------- | :----------------------------- |
| `[npx] skills list`      | List installed project skills. |
| `[npx] skills list -g`   | List installed global skills.  |
| `[npx] skills update`    | Update installed skills.       |
| `[npx] skills remove`    | Remove a project skill.        |
| `[npx] skills remove -g` | Remove a global skill.         |
