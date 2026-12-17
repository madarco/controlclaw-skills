<h1 align="center">
  <a href="https://github.com/madarco/controlclaw"><img src="https://raw.githubusercontent.com/madarco/controlclaw/main/apps/saas/public/favicon.svg" alt="ControlClaw" width="56" valign="middle" /></a> ControlClaw skills
</h1>

<p align="center">
  <a href="https://github.com/madarco/controlclaw-skills"><img src="https://img.shields.io/github/stars/madarco/controlclaw-skills?style=flat&amp;label=%E2%98%85&amp;color=2f5bd6" alt="GitHub stars" /></a>
  <a href="https://clawhub.ai/madawaldos/controlclaw-firewall"><img src="https://img.shields.io/badge/ClawHub-controlclaw--firewall-2f5bd6?style=flat" alt="controlclaw-firewall on ClawHub" /></a>
  <a href="https://x.com/madarco"><img src="https://img.shields.io/badge/X-000000?logo=x&amp;logoColor=white" alt="Follow @madarco on X" /></a>
</p>

<h2 align="center">Let your agent set up<br/>the AI firewall for OpenClaw.</h2>

<p align="center">
  Skills for <a href="https://github.com/madarco/controlclaw">ControlClaw</a>, the open-source AI firewall for OpenClaw, and <a href="https://controlclaw.com">ControlClaw cloud</a>. Each one walks OpenClaw, Claude Code or any agent that reads <code>SKILL.md</code> through one setup task around ControlClaw.
</p>

<h3 align="center"><a href="#in-openclaw"><ins>Install in OpenClaw</ins></a> &nbsp;·&nbsp; <a href="#in-claude-code-and-other-agents"><ins>Install in Claude Code</ins></a> &nbsp;·&nbsp; <a href="https://github.com/madarco/controlclaw"><ins>ControlClaw on GitHub →</ins></a></h3>

## Skills

| Skill | What it does |
| --- | --- |
| [`controlclaw-firewall`](skills/controlclaw-firewall/SKILL.md) | For OpenClaw. Installs the open-source ControlClaw firewall next to this OpenClaw, or connects it to a firewall you already run. One firewall can serve many agents, with their passwords, integrations and model keys in one place. Linux. |
| [`controlclaw-google-oauth`](skills/controlclaw-google-oauth/SKILL.md) | Creates a Google Cloud project and OAuth client in your Google account, ready to drop into ControlClaw's Integrations, Google, Set up. You sign in to Google yourself; the agent does the rest. |
| [`controlclaw-google-drive`](skills/controlclaw-google-drive/SKILL.md) | Creates a Google service account and key, and shares your chosen Drive folders with it, so ControlClaw can mount them on your agents. |

## Install

### In OpenClaw

From [ClawHub](https://clawhub.ai/madawaldos/controlclaw-firewall):

```bash
openclaw skills install controlclaw-firewall
```

Or copy `skills/controlclaw-firewall/` into your workspace's `skills/` folder. Then ask OpenClaw to
put itself behind a ControlClaw firewall.

### In Claude Code and other agents

With the [skills.sh](https://skills.sh) CLI:

```bash
npx skills add madarco/controlclaw-skills
```

It asks which skills to install and which agents to add them to. To install just one, name it:

```bash
npx skills add madarco/controlclaw-skills --skill controlclaw-google-oauth
```

Then run `/controlclaw-google-oauth` or `/controlclaw-google-drive` in Claude Code, or ask your agent
to do the task.

### Manual install (Claude Code)

```bash
git clone https://github.com/madarco/controlclaw-skills.git
cd controlclaw-skills
for d in skills/*/; do ln -sfn "$PWD/$d" ~/.claude/skills/"$(basename "$d")"; done
```

Then run `/controlclaw-google-oauth` or `/controlclaw-google-drive` in Claude Code.
