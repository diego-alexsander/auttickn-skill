# auttickn skill

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/diego-alexsander/auttickn-skill)](https://skills.sh/diego-alexsander/auttickn-skill)
[![auttickn MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.auttickn/auttickn/badges/score.svg)](https://glama.ai/mcp/connectors/com.auttickn/auttickn)
[![AllMCPs Verified](https://allmcps.com/api/badge/https-api-auttickn-com-mcp)](https://allmcps.com/mcp/https-api-auttickn-com-mcp?verify=a2c90af2-65ac-42ee-897c-93635dee344f)

AI multiplies features. auttickn makes the docs keep up.

An Agent Skill for your coding agent. It turns a feature of your web app into a
narrated video tutorial and a help article with a screenshot of each step. The
agent reads your repository and declares the path a viewer should see.
[auttickn](https://auttickn.com) rehearses that path on your published app,
tells the agent which step failed so it can fix it, then records and narrates it
in its own cloud. No browser or recorder runs on your machine.

[![A tutorial auttickn recorded on its own web app: creating a new feature](https://raw.githubusercontent.com/diego-alexsander/auttickn-skill/main/assets/tutorial-create-a-new-feature.gif)](https://public.auttickn.com/public/tutorials/gdFdyNO1M36N2ZDPKN-dM640v8uUI-e1YSPmVkHouD0?utm_source=auttickn-skill&utm_medium=readme&utm_campaign=examples&utm_content=auttickn-new-feature)

*A tutorial auttickn recorded on its own web app: creating a new feature. The
GIF has no sound; the video you get is narrated.
[Open the narrated tutorial](https://public.auttickn.com/public/tutorials/gdFdyNO1M36N2ZDPKN-dM640v8uUI-e1YSPmVkHouD0?utm_source=auttickn-skill&utm_medium=readme&utm_campaign=examples&utm_content=auttickn-new-feature).*

## What you get

For each feature you ask for:

- a narrated **video** of the flow, recorded in auttickn's cloud on your
  published app (production, staging or a preview);
- a **help article** with the same steps;
- one **screenshot per step**.

When the UI changes, ask the agent to generate it again. Nothing is re-recorded
on its own.

## Try it in two steps

1. **Create an account** (free evaluation: 2 tutorials, no card):
   [app.auttickn.com/register](https://app.auttickn.com/register?utm_source=github&utm_medium=readme&utm_campaign=gtm-dez-26&utm_content=readme-top)
2. **Install the skill** and **connect the MCP** (below), then ask your agent:

   > Create a tutorial video for the checkout flow.

## Install

What has been tested so far: the one-line command below copies the skill to
`~/.agents/skills/auttickn/`. Loading the skill in each agent and the Claude
Code plugin commands follow each agent's docs and are not tested yet.

### Claude Code

```
/plugin marketplace add diego-alexsander/auttickn-skill
/plugin install auttickn@auttickn
```

### Kiro CLI, Codex and Gemini CLI

All three read skills from `~/.agents/skills/` (Kiro CLI 3.7.1 or later):

```sh
d="$(mktemp -d)" && git clone --depth 1 https://github.com/diego-alexsander/auttickn-skill.git "$d" && mkdir -p ~/.agents/skills && cp -R "$d/skills/auttickn" ~/.agents/skills/
```

Each agent also has its own folder, if you prefer it:

| Agent | Folder | Docs |
|---|---|---|
| Claude Code | `~/.claude/skills/auttickn/` or `.claude/skills/auttickn/` | [Skills](https://code.claude.com/docs/en/skills) |
| Kiro (IDE and CLI) | `~/.kiro/skills/auttickn/` or `.kiro/skills/auttickn/` | [Skills](https://kiro.dev/docs/skills/) |
| Codex | `~/.agents/skills/auttickn/` or `.agents/skills/auttickn/` | [Skills](https://developers.openai.com/codex/skills) |
| Gemini CLI | `~/.gemini/skills/auttickn/` or `.gemini/skills/auttickn/` | [Skills](https://geminicli.com/docs/cli/skills/) |

The first path is for your user, the second for one repository.

### Other agents

The skill is [`skills/auttickn/SKILL.md`](skills/auttickn/SKILL.md), in the open
[Agent Skills](https://agentskills.io) format. Agents that read that format can
load it from their skills folder: copy `skills/auttickn/` there.

## Connect the MCP

The skill talks to the auttickn MCP at `https://api.auttickn.com/mcp`.
Connect it with OAuth (any plan, the free evaluation included) or with an
organization API key (Pro).

With OAuth, request the scopes `auttickn:mcp` and `offline_access`. In Kiro CLI,
set them in `mcp.json`:

```json
"oauthScopes": ["auttickn:mcp", "offline_access"]
```

Without that, Kiro CLI adds the `stub` scope and the server answers
`invalid_scope`.

## How it works

1. The agent reads your repository and agrees with you on the steps of the video.
2. It declares the path: one action per interaction, with the selectors it found
   in the code.
3. auttickn rehearses the path on your published app, in its own cloud, and
   reports the first step that failed. The agent fixes it and sends it again.
4. When it passes, auttickn records the video and narrates it. Actions that save,
   send, pay or delete run once, only in the final recording.

## What to know first

- **It reads your code.** The skill works on apps whose repository your agent
  can read. It is not for apps you do not have the code for.
- **The app must be published and reachable.** Production, staging or a
  preview. Not localhost, not behind a VPN.
- **Your login stays with you.** The agent never asks for, reads or sends app
  credentials. You save the login yourself in the auttickn web app. Email and
  password logins run on their own. For SSO, MFA or a captcha, you sign in once
  through a live session at the step where it stopped, and the run continues.
- **Validations are limited.** Each tutorial has 3 free validations; the 4th
  uses the tutorial's credit, and 10 is the limit.
- **Links expire.** Video and article links last 7 days; the agent can request
  new ones. The agent also gives you the tutorial's page in the auttickn app.

## Get started

[Create a free account](https://app.auttickn.com/register?utm_source=github&utm_medium=readme&utm_campaign=gtm-dez-26&utm_content=readme-bottom):
2 tutorials, no card.

## Privacy and support

- Privacy policy: [auttickn.com/privacy](https://auttickn.com/privacy)
- Support: [diego@auttickn.com](mailto:diego@auttickn.com)

## License

[Apache-2.0](LICENSE). The license does not grant rights to the auttickn name
or trademark.
