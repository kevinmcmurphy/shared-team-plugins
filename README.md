# Shared Team Plugins

A working starter from Kevin McMurphy’s [*Worth Your Attention*](https://kevinmcmurphy.email). Keep your team’s repeatable AI instructions in Git, then install the same skills in the tools people already use. The two examples turn supplied notes into a weekly status update or a meeting recap. They produce drafts in chat and need no keys, external integrations, or scripts.

## Try the demo

```sh
git clone https://github.com/kevinmcmurphy/shared-team-plugins.git
cd shared-team-plugins
```

| Skill | What it produces |
| --- | --- |
| [Weekly status](skills/weekly-status/SKILL.md) | Progress, next steps, and risks or decisions from the notes you provide |
| [Meeting recap](skills/meeting-recap/SKILL.md) | Confirmed decisions, action items, and open questions from a meeting |

After installing, use this prompt with the [fictional sample notes](examples/sample-notes.md), or paste notes of your own:

> Use the weekly-status skill on the notes below. Write for the project team.

The sample output should preserve the two-of-three test result and Sam’s February 9 deadline. It should keep the second-team rollout open. Try the same notes with the meeting-recap skill and check that it separates the handbook decision from the proposed rollout.

## Install in your tool

### Claude Code

Run these commands inside Claude Code:

```text
/plugin marketplace add kevinmcmurphy/shared-team-plugins
/plugin install team-prompts@team-tools
/reload-plugins
```

Run `/team-prompts:weekly-status` or `/team-prompts:meeting-recap` and supply your notes. For local authoring, run `claude plugin validate .` from the clone, then open `claude --plugin-dir .`. [Claude Code marketplace guide](https://code.claude.com/docs/en/plugins/create-marketplace)

### OpenAI Codex and ChatGPT

In the Codex CLI:

```sh
codex plugin marketplace add kevinmcmurphy/shared-team-plugins
codex plugin add team-prompts@team-tools
```

Start a fresh session and ask for the skill by name. In the ChatGPT desktop app, open the clone in a repo workspace and look for **Team Tools** in the Plugins Directory in Work or Codex. Select the plugin in a new chat. Workspace settings can govern which local or repo plugins you can install. [OpenAI plugin packaging and marketplaces](https://developers.openai.com/plugins/build/plugins)

In regular ChatGPT, paste the body of either `SKILL.md` into a chat with your notes. If your workspace has **Skills**, you can also upload a standalone skill there. Where you can edit a custom GPT, paste the skill body into its **Instructions** and test in Preview. [ChatGPT Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [GPT editor](https://help.openai.com/en/articles/8554397-create-a-gpt)

### Google Antigravity, Gemini CLI, and Gemini web

For Google Antigravity:

```sh
agy plugin install https://github.com/kevinmcmurphy/shared-team-plugins
```

Open a fresh Antigravity session and invoke `/weekly-status` or `/meeting-recap`. For local authoring, run `agy plugin validate .`. [Antigravity plugins](https://antigravity.google/docs/plugins/) · [Build plugins](https://antigravity.google/docs/build-plugins/)

If you still use Gemini CLI, install the extension and start a new session. Use `/skills list` to see the discovered skills, then ask for one by name. [Gemini CLI extensions](https://geminicli.com/docs/extensions/) · [Agent Skills](https://geminicli.com/docs/cli/skills/) · [Transition to Antigravity](https://geminicli.com/)

```sh
gemini extensions install https://github.com/kevinmcmurphy/shared-team-plugins
```

In Gemini web, go to **Settings → Gems → New Gem**. Name it, paste the Markdown below the YAML header into **Instructions**, and preview it with the sample notes. [Google’s Gems guide](https://support.google.com/gemini/answer/15146780?hl=en)

### GitHub Copilot CLI and VS Code

```sh
copilot plugin marketplace add kevinmcmurphy/shared-team-plugins
copilot plugin install team-prompts@team-tools
copilot plugin list
```

Open a new Copilot CLI session and run `/skills list`. In VS Code, the Copilot harness can discover the CLI install. You can also install from the clone through **Agent Customizations → Plugins**. [Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) · [VS Code agent plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins)

### Other skill-aware tools

Copy each complete skill directory from `skills/` into the destination project’s supported path. For example, place `skills/weekly-status/` at `.agents/skills/weekly-status/` and keep `SKILL.md` inside it.

| Tool | Documented project path |
| --- | --- |
| Cursor / Grok Build Agents Window | `.cursor/skills/` or `.agents/skills/`. [Agent Skills](https://docs.grok.com/build/agents-window/skills) |
| Grok Build Terminal | `.grok/skills/`. [Agent Skills](https://docs.grok.com/build/agents-window/skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/`. [Skill discovery](https://opencode.ai/docs/skills/) |
| Kiro CLI | `.kiro/skills/` or `.agents/skills/`. [Agent Skills](https://kiro.dev/docs/cli/skills/) |
| VS Code Copilot harness | `.github/skills/`. [Skill discovery](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) |

For a chat app without a skill importer, paste the instructions after the YAML header and enter your notes below them.

## Make it yours

1. Fork or clone this repository. For private team workflows, create a new private repository and push your copy there. A GitHub fork of this public repo is public.
2. Edit or add a folder under `skills/`. Give it a matching lowercase `name`, a description of when to use it, and clear steps. Start with one workflow your team repeats.
3. If you rename the plugin, update its name in all four manifests and both catalog entries. Give your catalogs distinct names when you run them alongside this demo. Update the marketplace and install commands you hand to your team.
4. When you ship a change, bump the version in the manifests and have teammates update or reinstall using their host’s documented workflow. Check one known input after loading it. [Sharing and updates in Claude Code](https://code.claude.com/docs/en/plugins/host-marketplace#keep-users-up-to-date)

### Build with your coding agent

Give your coding agent this prompt to turn one team workflow into a skill:

> Use https://github.com/kevinmcmurphy/shared-team-plugins as a starter. Ask me for one workflow my team repeats, the notes or files it uses, and an example of a good result. Turn it into a skill in a local copy of the starter. Reuse the existing plugin and marketplace JSON, changing only what’s needed. Validate it in Claude Code, test the skill with sample input, and show me the files you changed. Keep the copy local until I’m ready to share it.

`skills/` is the source of truth. The other files tell each host where to find those same skills. Keep client notes, credentials, and private examples out of anything you publish. [Agent Skills specification](https://agentskills.io/specification) · [MIT license](LICENSE)
