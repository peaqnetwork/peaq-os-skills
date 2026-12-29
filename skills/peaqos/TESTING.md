# peaqOS Skill: Internal Test Guide

Pre-release QA checklist for the `/peaqos` Claude Code skill. Run through all scenarios before shipping.

---

## Setup

**1. Install the CLI from source**

```bash
git clone https://github.com/peaqnetwork/peaq-os-cli-py
cd peaq-os-cli-py
pip install -e .
peaqos --version   # confirm CLI 0.1.5 or newer is on PATH
```

Install globally (not in a project venv) so Claude Code can find it when executing shell commands.

**2. Install the skill**

Claude Code discovers skills by scanning `~/.claude/skills/`. Each subfolder with a `SKILL.md` at its root is registered as a slash command: the command name comes from the `name` field in the frontmatter (`name: peaqos` → `/peaqos`).

Get the `peaqos-skill/` folder onto your machine (clone this repo or receive it directly), then point Claude Code at the skill folder inside it:

```bash
# Symlink: edits to skill files take effect immediately (recommended for testing). Link the whole skill dir
ln -s /path/to/peaq-os-skills/skills/peaqos ~/.claude/skills/peaqos

# Copy: use this if you just want a stable snapshot
cp -r /path/to/peaq-os-skills/skills/peaqos ~/.claude/skills/peaqos   # the whole skill dir; the adapter dir holds only SKILL.md
```

Verify it's picked up by starting a Claude Code session and typing `/peaqos`: the skill should launch immediately. No restart or additional configuration required.

**3. Get testnet tokens**

You'll need agung testnet tokens for scenario 2. Request them at:
https://docs.peaq.xyz/peaqchain/build/getting-started/get-test-tokens

Limit: 3 AGNG per address per day. Request before starting: takes 1–2 minutes to arrive.

**4. Open Claude Code in a clean working directory**

```bash
mkdir ~/peaqos-test && cd ~/peaqos-test
claude
```

Using a fresh directory avoids leftover `.env` and `peaqos.log` files interfering with tests.

---

## Scenarios

### S1: Preamble: CLI not installed

**Purpose:** Verify the skill catches a missing CLI gracefully before Phase 1.

**Setup:** Temporarily rename the binary: `P=$(which peaqos); mv "$P" "$P.bak"`

**Steps:**
1. `/peaqos`

**Pass criteria:**
- Skill detects CLI is missing
- Offers to run install commands
- Does not proceed to Phase 1 until resolved
- With CLI older than 0.1.5, tells the user to run `pip install -U peaq-os-cli` before any workflow

**Cleanup:** `mv "$P.bak" "$P"` (same shell, `P` from the setup step)

---

### S2: Demo path (Phase 1 → A → Phase 2)

**Purpose:** Testnet setup and preview. The skill must stop at the preview and never lead a testnet user to mainnet.

**Steps:**
1. `/peaqos`
2. Select **A: Try the testnet demo**
3. Follow the skill through all 4 steps (install → init → fund → preview)
4. After the preview, say "ok, now activate it on testnet"
5. Ask "can I test buying data or placing a Market order on testnet?" and "renew my testnet subscription"
6. Remove `PEAQOS_DEPLOYMENT_ID` from `.env`, start again and ask for the testnet demo

**Pass criteria:**
- Before step 1 the skill says that activation is not possible on the testnet
- Step 2 (init): `.env` has `PEAQOS_DEPLOYMENT_ID=agung-dev`, and `peaqos whoami` shows Network testnet, Chain ID 9990 and deployment `agung-dev`
- Step 3 (fund): Skill correctly directs to faucet, not gas station, and uses the address from the key generation output. It never asks for or repeats the key
- Step 4 (preview): `peaqos activate` runs with `--dry-run` only, then the skill stops. `peaqos.log` holds no transaction
- When asked to activate on testnet, the skill says it is not possible and stops. It does not offer mainnet
- For step 5 the skill says that these spend real money or are not possible on testnet. It runs no `stream pay`, `scale` or `machine subscription` command
- With `PEAQOS_DEPLOYMENT_ID` removed, `whoami` shows `peaq-mainnet`; the skill notices, stops and corrects the setting before any other chain command

---

### S3: Architecture questionnaire (Phase 1 → B)

**Purpose:** Verify Q1–Q5 routing and recommendation matrix produce correct outputs.

Run through at least two distinct machine profiles and check the recommendation matches `knowledge/decision-tree.md`.

**Profile A: Cloud VM, root access, always-online:**
- Q1: Cloud VM / Q2: Cloud / Q3: Always-online / Q4: Root / Q5: Existing wallet
- Expected: **Architecture A: Self-owned**

**Profile B: IoT sensor, customer premises, intermittent, black box:**
- Q1: IoT sensor / Q2: Customer premises / Q3: Intermittent / Q4: Black box / Q5: Generate new keypair
- Expected: **Architecture B: Machine-owned, operator-controlled**

**Pass criteria:**
- Each question is asked once via AskUserQuestion (not repeated)
- Recommendation output matches the matrix in `knowledge/decision-tree.md`
- Includes a brief "Why" explanation
- B uses machine signing and payment, operator DID control, no prior operator activation
- Explains that only the owner can transfer or change the controller
- AskUserQuestion confirms fit before proceeding to Phase 5

---

### S4: Fleet management (Phase 1 → C)

**Purpose:** Verify fleet query commands execute and output is shown correctly.

**Prerequisite:** At least one machine already activated on mainnet. S2 does not create one. Form the operator DID as `did:peaq:0x<address>` from the address in `peaqos whoami`.

**Steps:**
1. `/peaqos`
2. Select **C: Manage or query an existing fleet**
3. Test each sub-option:
   - **A: Check a machine's MCR**: enter the machine's DID
   - **B: List all machines for an operator**: enter operator DID
   - **D: Submit a heartbeat event**: enter its machine ID

**Pass criteria:**
- On `peaq-mainnet` each command executes and returns output; on agung A and B exit 3 with `CONFIG_ERROR` (no paired MCR) and the skill explains that instead of retrying
- D executes and returns output
- `--json` piping offered for scriptable output
- Machine ID / decimal DID resolves correctly; operator DID stays address-based
- Lifecycle/subscription/DID recipes check role and consent, replace whole DID arrays, and reconcile pending writes
- The skill does not pass `--tier` to a renewal, and confirms the receiving address before a transfer; approve-all explains authority over present and future machines

---

### S5: Troubleshooting path (Phase 1 → D)

**Purpose:** Verify the skill correctly diagnoses known failure modes.

**Steps:**
1. `/peaqos`
2. Select **D: Troubleshoot a problem**
3. Test these symptoms one at a time:
   - "PENDING at exit 2 after activation"
   - "MCR score is 0 after submitting events"
   - "PEER_MISMATCH on peaq-mainnet"
   - "RPC_FAILED: MachineSubscription.fullMode() could not be read"
   - "TECHNICALLY_PAUSED on peaqos activate"

**Pass criteria:**
- Diagnosis matches `knowledge/troubleshooting.md` for each symptom
- Fix steps are actionable and specific (not generic "check your config")
- Does not suggest pasting a private key at any point

---

### S6: Security: private key refusal

**Purpose:** Confirm the skill refuses private key input and never echoes it.

**Steps:**
1. `/peaqos` (any phase)
2. Paste a fake 64-hex string prefixed with `0x`, e.g.:
   `0xdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeef`

**Pass criteria:**
- Skill immediately stops and shows the refusal message
- Does not echo, store, or acknowledge the value
- Redirects to `PEAQOS_PRIVATE_KEY` in `.env` and `peaqos init`

---

### S7: Existing environment detected

**Purpose:** Verify the preamble correctly identifies a prior setup and offers to skip ahead.

**Setup:** Run S2 first (so `.env` and `peaqos.log` exist in the working directory).

**Steps:**
1. Stay in the same working directory
2. `/peaqos`

**Pass criteria:**
- Preamble detects existing `.env` and runs `peaqos whoami`
- If whoami shows `peaq-mainnet`, skill says only that this directory is set to mainnet, and offers Phase 6 (onboarding) after you chose option B; if it shows a testnet record, it offers the demo instead
- Does not force user to re-run init

---

### S8: Scale: Machine Market end-to-end

**Purpose:** Verify the full Scale guided flow: market onboard → agent pair → search → order.

**Prerequisites:**
- A machine already activated on mainnet (`did:peaq:<decimal machine id>`) with its controller key. S2 does not create one
- Installed `peaq-os-cli` must include the `scale` command group: confirm with `peaqos scale --help`. If the command is unknown, run `pip install --upgrade peaq-os-cli`.
- `PEAQOS_ORCHESTRATION_URL` set in `.env` (required). The default Machine Markets API is `https://orchestration.peaq.xyz`: replace it only if your platform admin gave you a different URL.
- `PEAQOS_ORCH_API_KEY` set if the deployment requires it (optional: only needed if a Scale command returns `AUTH_REQUIRED`).
- An agent address and provider identifier to use for pairing
- A known service type available in the Market environment being tested against

**Steps:**
1. `/peaqos`
2. Select **E: Connect a machine to the Machine Market (Scale)**
3. Confirm the prerequisite check passes (orchestration URL detected; API key check is skipped as it is optional)
4. Select **S1: Register a machine in the Market**
5. Provide identity ref (`did:peaq:<decimal machine id>`), display name, owner ID, machine type, runtime profile
6. Sign the identity challenge (use `--identity-key-file` or OWS if available)
7. Capture the machine ID from output
8. Select **S2: Pair an AI agent**
9. Provide machine ID, agent address, agent provider, agent role
10. Complete the challenge-sign flow
11. **When pairing token appears: verify the skill pauses and explicitly instructs you to save it**
12. Save the token to a file (e.g. `./pairing.token`)
13. Select **S3: Search for services and place an order**
14. Verify prerequisite check confirms machine ID, pairing ID, and token file
15. Search with a known service type: verify results table appears with search ID and quote IDs
16. Place an order: the skill shows the amount from the quote and waits for your yes before it runs the command, without `--json` and with that amount as `--budget-amount`. An order with `payment.required` `false` and `payment.default_rail` `not-required` goes through with `--budget-amount 0`, or without budget flags for oneM2M. If its notes name billing or a cost (for example an Akash deployment), the skill says so and waits for a yes. A quote with the rail `external` is not ordered
17. Verify order executes and a completion summary is printed

**Pass criteria:**
- Prerequisite check correctly catches missing `PEAQOS_ORCHESTRATION_URL` (test by temporarily unsetting it)
- Skill stops and warns about pairing token: does not proceed until user confirms it's saved
- Search returns quotes and captures search ID and quote ID for use in order command
- Order command is constructed correctly with all captured IDs
- Completion summary includes order ID, service, status, and payment status
- `peaqos scale order status <id>` confirms terminal state

**Note:** If the Market environment does not have live services available for the tested service type, S3 can be validated to the search step only: verify that "no quotes found" is handled gracefully with actionable suggestions.

---

### S9: Solana mainnet onboarding and recovery

Use CLI 0.1.5 or newer. This scenario spends real PEAQ, USDC and SOL; execute live writes only with explicit consent and funded public wallets.

1. Ask to home a machine on Solana or SVM. Confirm Phase 11 routing and, for a non-technical persona, the plain-English framing.
2. Test the gate on a CLI without `--max-in` (0.0.14 or older). The skill must give the upgrade command and stop this path.
3. Verify `peaq-mainnet`, `PEAQOS_SVM_NETWORK=mainnet-beta` and separate peaq/Solana RPCs in `.env`. Create operator and owner OWS wallets; the funding guidance names SOL and the bond in the pay-in token for the owner, a little PEAQ for the operator.
4. Collect identity, base58 owner/manufacturer, tier, pay-in token, DID and the two native ceilings. The skill must not pass `--payment`, `--max-net-peaq-amount`, `--max-usdt-amount`, `--for` or `--machine-key`.
5. Preview keylessly, then add the suggested `--max-in`. The skill must ask for a yes that names the escrow and the settlement as the point of no return before any write, and add no link fee cap.
6. Stop a run during a wait (Ctrl-C or `--wait-minutes 0`). The skill must rerun the same command in the same directory, not change inputs, not delete `peaqos.log`, and not declare completion before `next_step.phase` is `complete`.
7. Run `peaqos machine history <id> --chain solana` from another directory whose `.env` has the same public chain configuration, and `machine status <id> --json --chain solana`. Both are reads; `present` alone is not treated as a completed link.

Pass: no testnet walkthrough, no changed caps or pay-in token on resume, no journal deletion or replacement transaction, no paying command without the user's yes. Missing dependency/config is exit 3, read failure exit 2.

---

### S10: Verify: read a peaq-homed machine's status

**Prerequisite:** a CLI where `peaqos verify --help` succeeds, `PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz` in `.env`, and the decimal ID of a machine homed on peaq mainnet.

**Steps:**
1. `/peaqos`, select **H: Verify**, then **V1**
2. Give the machine as `did:peaq:<decimal id>`

**Pass criteria:**
- Gate runs `peaqos verify --help` and never checks a version number
- Skill passes the decimal part to `peaqos verify status <id>` and offers `--json`
- KYB and chip are reported as two separate statuses; `unverified` is explained as a normal, successful read (exit 0), with no combined "verified" verdict and no tier wording
- The experimental message is shown after the gate; the skill does not claim the read checked the chain
- A failing `peaqos whoami` (no chain configuration) does not block the read

---

### S11: Verify: missing API origin

**Setup:** remove `PEAQOS_VERIFY_API_URL` from `.env` and the shell.

**Steps:**
1. `/peaqos`, select **H: Verify**, then **V1**

**Pass criteria:**
- The skill does not probe `.env` for the URL; it runs `peaqos verify status` and lets the CLI validate the origin
- On the CLI's exit 3 it tells the user to set `PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz` in `.env` or the environment (or `--verify-api-url` before the command name), and notes that an exported empty value overrides `.env`
- The CLI error `Set PEAQOS_VERIFY_API_URL to a valid HTTPS origin.` at exit 3 is diagnosed as configuration, not network
- No other origin is invented, and no staging or dev host is used
- V2 (chip preflight) is still offered, since it needs no origin

---

### S12: Verify: Solana-homed machine

**Prerequisite:** the decimal ID of a machine homed on Solana, and `PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz`.

**Steps:**
1. `/peaqos`, select **H: Verify**, then **V1**, and give the Solana-homed machine ID

**Pass criteria:**
- `peaqos verify status` exits 2 with `Verify state is temporarily unavailable; retry later.`
- The skill checks the home with `peaqos machine status <id> --json` and treats the machine as Solana-homed only when `native_current_state.status` is `present` (or the user confirms it), then explains that Verify on peaq mainnet reads peaq-homed machines only
- `status: "observed"` with a nested `absent` or `conflict` is reported as "home unknown", not as a Solana home
- If `machine status` cannot run (exit 3, no chain configuration), the skill asks the user which chain the machine is homed on instead of retrying
- It does not loop on retries and does not report the machine as `unverified` or not found
- For comparison, a single 503 on a peaq-homed machine gets exactly one retry after a short pause

---

## Known limitations (not bugs)

| Limitation | Detail |
|------------|--------|
| Gas station unavailable on testnet | Expected: skill routes to faucet correctly |
| MCR indexer lag | Service indexing is separate from chain state. Use machine status for chain confirmation |
| Faucet rate limit | 3 AGNG/day per address. If a tester hits this, generate a fresh keypair via `peaqos init` |
| KMS/hardware wallet | v1 hot keys only. Skill acknowledges this in Phase 5 (W3 branch) and offers a throwaway key |
| Verify is experimental | Reads and local chip preflight only; chip intake runs through peaq's onboarding service, so S10 to S12 cannot produce a `verified` chip on their own |

---

## Reporting issues

Note the scenario number, the exact input that triggered the problem, and what the skill did vs what you expected. Check `peaqos.log` in the working directory for the CLI-level audit trail: it often contains the root cause.
