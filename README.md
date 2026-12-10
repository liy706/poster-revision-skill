# Poster Revision Skill

Poster Revision is a GitHub Copilot Agent Skill for making and revising posters with AI. It adapts a six-step design guide informed by observation, interviews, and practical poster trials.

## How it works

Before generating or revising a poster, the skill asks the designer to confirm three things.

- **CHANGE** identifies what to create or revise.
- **KEEP** names the wording and visual elements to preserve.
- **FREE** names the choices the designer delegates to the assistant.

After confirmation, the assistant can use an available image tool or write a prompt for the designer's preferred tool. The skill asks the designer to review each result and records decisions across versions, including requests that reuse elements from an earlier version.

## Use with GitHub Copilot

Place the [`poster-revision` folder](.github/skills/poster-revision/) under `.github/skills/` in a repository with a Copilot environment that supports Agent Skills. The same folder is already in place when you clone this repository.

Try this prompt in Copilot.

> Use the poster-revision skill to review my poster brief and confirm what should change and what should stay.

[GitHub documentation on Agent Skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)
