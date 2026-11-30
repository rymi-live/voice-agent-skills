<div align="center">

# Voice agent skills for AI coding agents

**Describe a phone agent in one sentence. Your AI agent builds it on [Rymi](https://rymi.live), lets you test it, and puts it live on a phone number.**

Works with Claude Code, Claude, Cursor, Codex, Gemini CLI, VS Code and any agent that reads skills.

[![Docs](https://img.shields.io/badge/docs-docs.rymi.live-8b5cf6)](https://docs.rymi.live/api/mcp#build-an-agent-from-one-prompt)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-rymi--mcp-6366f1)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.rymi-live/rymi-mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-22d3ee)](./LICENSE)

</div>

```
> Build a receptionist for my dental clinic in Bangalore. Patients speak Hindi and
  English. It should answer questions and book appointments.
```

Your agent asks you a few questions in one message, then builds a voice agent that sounds like the people who call: Indian English and natural Hinglish for an Indian clinic, not a US voice reading Hindi. You talk to it in your browser, get a test call on your phone, tell it what to change, and once you say it's right, it goes live on your number.

## Install

**Claude Code**: installs the skill and connects the Rymi MCP server.

```
/plugin install rymi --marketplace rymi-live/voice-agent-skills
```

**Cursor, Codex, Gemini CLI, Claude Code and others**

```bash
npx skills add rymi-live/voice-agent-skills
```

**Already connected to Rymi's MCP server?** Clients that load skills over MCP (Claude Code 2.1.332 and later) get it as `/rymi:voice-agent` with nothing to install.

You need a [Rymi](https://rymi.live) account. The skill signs in through the MCP server, so there's no API key to paste.

## What the skill does

| Stage | What happens |
|---|---|
| Ask once | One message of questions: business, languages, hours, what a good call ends in. Models, voices and prompts are its job, not yours |
| Design | Goal, fallback, success criteria, opener, the questions in order, answers to common pushback, safety lines for your kind of business |
| Build | A Rymi managed stack when one fits your callers' languages, with a voice in their own accent. Indian languages are written in their own script, and business names get pronunciations |
| Check | Rymi's publish check and live evals, which talk to the agent the way a real call does. It fixes what fails |
| You test it | A browser link, and a call to your phone when you say yes. It asks you whether everything is right, fixes what you point out, and asks again. It never places calls on its own |
| Production | Your phone number, outbound rules (consent, do-not-call list, calling hours), results to your CRM by webhook, the final publish |

The full playbook is in [`skills/voice-agent/SKILL.md`](./skills/voice-agent/SKILL.md), with reference files for [conversation design](./skills/voice-agent/references/design.md), [voice and speech](./skills/voice-agent/references/speech.md), [testing](./skills/voice-agent/references/testing.md), [compliance](./skills/voice-agent/references/compliance.md) and [post-call output](./skills/voice-agent/references/post-call.md).

## Why a skill, and not just the tools

Rymi's MCP server gives an AI agent about 100 tools. Without a playbook, agents build voice agents that sound fine in a demo and fail on a phone: a US voice for Indian callers, Hindi written in Roman letters that the voice reads as English, an agent that hangs up when the caller says "hold on", or one that asks for the phone number it's already calling. This skill is what we learned fixing those on real calls.

## Links

- [Rymi](https://rymi.live) · [Docs](https://docs.rymi.live/api/mcp) · [MCP server source](https://github.com/rymi-live/rymi-mcp)
- Found a gap in the skill? [Open an issue](https://github.com/rymi-live/voice-agent-skills/issues).

If this saved you an afternoon, a star helps other people find it.

<sub>This repo is a read-only mirror of `packages/voice-agent-skills` in Rymi's monorepo, published on every change. MIT licensed.</sub>
