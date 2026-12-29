# peaqOS Skill

A framework-agnostic agent skill that helps machine operators to run [peaqOS](https://peaq.xyz). It guides you through the full setup using the `peaqos` CLI: giving your machine a permanent on-chain identity (peaqID), an ownership NFT, and a Machine Credit Rating (MCR) built from verified event history.

Onboards machines on **mainnet**. On the **agung testnet** it covers setup and an activation preview; activation is not possible there with the current release. Ships with adapters for Claude Code, Cursor, and Windsurf out of the box: porting to other agent frameworks requires only a thin adapter file.

---

## What it does

Invoke `/peaqos` in Claude Code and the skill will:

- **Demo mode**: set up a wallet on the testnet and preview an activation, step by step, without real money
- **Real onboarding**: ask five questions about your machine and deployment, recommend the right architecture (self-owned or machine-owned, operator-controlled), then activate in one transaction and verify with machine status
- **Solana onboarding**: home a machine on Solana mainnet in seven stages from one command (register the owner on peaq once, pay the bond on Solana in PEAQ or USDC, mint the machine, link it back to peaq through peaq's Trust Validator node), resume a stopped run from `peaqos.log`, and list every transaction with `peaqos machine history`. Needs the `[solana,ows]` extras.
- **Fleet management**: manage lifecycle, subscriptions, ownership and DID; check MCR and submit events
- **Scale / Machine Market** (paused: not open to new partners yet): register a machine in the Market, pair an AI agent, search for services, place and manage orders (confirm or dispute delivery), including x402 pay-per-request services
- **Verify** (experimental): read a machine's KYB and chip status with `peaqos verify status`, and build local chip preflight evidence for peaq's onboarding service with `peaqos verify chip` (Infineon OPTIGA Trust M Express, peaq-homed machines).
- **Stream / data sales**: package machine data into signed, encrypted chunks, grant or auto-deliver buyer access after payment, and pay for / decrypt purchased data
- **Troubleshooting**: diagnose common failures (funding, activation errors, MCR lag, key mismatches, Scale auth, Stream key/decryption errors) and walk you through the fix

Adapts its language to your background: concise and direct for developers, plain English with narrated steps for hobbyists and first-timers.

---

## Requirements

- **Python ≥ 3.10**
- **`peaq-os-cli` 0.1.5 or newer** installed (see below)
- A wallet private key (the skill can generate one for you if needed): not needed for the offline Stream crypto commands (`stream publish`/`grant`/`consume` in local mode)
- For mainnet: PEAQ for gas and the oracle-priced tier bond; preview the cost first
- For the testnet preview: nothing, the skill walks you through the agung faucet

---

## Install the CLI

```bash
python3 -m venv .peaqos-env
source .peaqos-env/bin/activate
pip install -U peaq-os-cli
peaqos --version
```

---

## Install the skill

**Claude Code**

Claude Code reads skills from `~/.claude/skills/`. Link or copy the whole skill folder from a clone of this repo:

```bash
mkdir -p ~/.claude/skills
ls -ld ~/.claude/skills/peaqos      # if this exists, move it away first, or the new one lands inside it

# Option A: link (picks up changes automatically)
ln -s /path/to/peaq-os-skills/skills/peaqos ~/.claude/skills/peaqos

# Option B: copy
cp -r /path/to/peaq-os-skills/skills/peaqos ~/.claude/skills/peaqos
```

Then invoke it from any Claude Code session:

```
/peaqos
```

**Other agent frameworks**

Load `AGENT-PROMPT.md` as the agent's system prompt or instructions. Make the `knowledge/` files and `GUIDE.md` accessible to the agent (as tool-readable files or injected context). Ask the questions with your framework's own input tools.

---

## Common commands

| Goal | Command |
|------|---------|
| Set up environment | `peaqos init` |
| Check wallet, network and deployment | `peaqos whoami` |
| Preview an activation | `peaqos activate ... --dry-run` (on testnet also `--skip-funding`) |
| Activate a machine (mainnet, real PEAQ) | `peaqos activate ...` |
| Machine state | `peaqos machine status <decimal-id> --json` |
| Submit an activity event (sent at once, costs gas) | `peaqos qualify event --machine-id <n> --type activity --value 0 --ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)"` |
| Check MCR score | `peaqos qualify mcr did:peaq:<decimal-id>` |
| List fleet | `peaqos show operator machines did:peaq:0x<operator>` |
| Read Verify status | `peaqos verify status <decimal-id> --json` (set `PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz`) |

`...` stands for the required flags: see [Activation](GUIDE.md#activation). Recipes for [Solana](GUIDE.md#solana), [the Machine Market](GUIDE.md#scale) and [Stream](GUIDE.md#stream) are in the guide, every command and flag in [cli-reference.md](knowledge/cli-reference.md).

**Real money:** `PEAQOS_DEPLOYMENT_ID` selects the network: `peaq-mainnet`, or `agung-dev` / `agung-qa` on testnet. Unset means `peaq-mainnet`. It does not cover the payments of `scale order` and `stream pay`: these spend real money on the chain they name. Networks and URLs: [network reference](GUIDE.md#network-reference).

---

## Files

- [AGENT-PROMPT.md](AGENT-PROMPT.md): the source of truth for all agent behaviour
- `SKILL.md` and `adapters/`: thin entry files that point an agent to it
- [GUIDE.md](GUIDE.md): operator manual with recipes
- `knowledge/`: [decision tree](knowledge/decision-tree.md), [concepts](knowledge/concepts.md), [commands](knowledge/cli-reference.md), [troubleshooting](knowledge/troubleshooting.md)
- [examples/.env.example](examples/.env.example): settings for both networks
- [TESTING.md](TESTING.md): manual test plan

---

## Security

- **Never paste your private key in chat.** The skill will refuse to accept it and redirect you to set `PEAQOS_PRIVATE_KEY` in your `.env` file.
- The skill never stores, echoes, or logs key values.
- `--machine-key` reads from a file (not a CLI flag) to keep keys out of shell history and `ps` output.

---

## Troubleshooting

See [troubleshooting.md](knowledge/troubleshooting.md). The most important one: on `PENDING` (exit 2) keep `peaqos.log` and rerun the same command to reconcile. Never submit a replacement.

---

## Learn more

- [peaq documentation](https://docs.peaq.xyz)
- [peaqOS](https://peaq.xyz)
- [Machine Explorer](https://machines.peaq.xyz)
- [peaq transaction and block explorer](https://peaq.subscan.io)
