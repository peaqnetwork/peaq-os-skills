# peaqOS Agent Skills

Agent skills for [peaqOS](https://peaq.xyz): on-chain identity and financial rails for autonomous machines. Install a skill and your agent can guide you through onboarding and managing machines with the peaqOS CLI.

## Install

```bash
npx skills add peaqnetwork/peaq-os-skills
```

This uses the open source `skills` installer from npm. It finds your agent (for example Claude Code, Cursor or Windsurf) and installs to its skills folder.

## Available skills

| Skill | What it does |
|-------|-------------|
| [`peaqos`](skills/peaqos/README.md) | Everything the `peaqos` CLI does: machine activation on peaq and Solana, lifecycle and subscriptions, events and MCR, monetization, Stream data sales, Verify reads, and the Machine Market (paused) |

## Requirements

- Node.js ≥ 18
- Python ≥ 3.10
- [`peaq-os-cli`](https://pypi.org/project/peaq-os-cli/) 0.1.5 or newer: `pip install -U peaq-os-cli`
- For encrypted wallets: `pip install -U 'peaq-os-cli[ows]'`
- For Solana: `pip install -U 'peaq-os-cli[solana,ows]'`

## Development

Each skill is a folder under `skills/`. `AGENT-PROMPT.md` holds all the logic in plain language. `SKILL.md` is the entry file every agent loads, and `adapters/` has one per supported agent; they only point to `AGENT-PROMPT.md`. `manifest.json` holds the metadata.

This repo has its own small installer for tests from a clone. It needs no `npm install`:

```bash
git clone https://github.com/peaqnetwork/peaq-os-skills
cd peaq-os-skills
node bin/skills.js list
node bin/skills.js add peaqos --agent claude-code --dir "$(mktemp -d)"   # test install into an empty folder
node bin/skills.js add peaqos --agent claude-code                        # install for your agent
```

If the skill is already installed, it asks first. A yes deletes the installed folder, including your own changes in it.

To add a skill, copy the structure of `skills/peaqos/`. You need at least `SKILL.md`, `AGENT-PROMPT.md`, `manifest.json` and an adapter for each supported agent. Then check it with the first two `node` commands above.

## Learn more

[peaqOS documentation](https://docs.peaq.xyz/home)
