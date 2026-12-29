# peaqOS Operator Guide

Framework-agnostic manual for the `peaqos` CLI. Any agent or human can read and follow this top-to-bottom. Covers mainnet, and setup and previews on the agung testnet.

---

## Install

Requires Python 3.10 or newer and CLI 0.1.5 or newer.

```bash
python3 -m venv .peaqos-env
source .peaqos-env/bin/activate
pip install -U peaq-os-cli
peaqos --version
```

Extras: `'peaq-os-cli[ows]'` for encrypted wallets, `'peaq-os-cli[solana,ows]'` for Solana, `'peaq-os-cli[s3]'` for Stream uploads. **Before you upgrade**, finish or cancel every Solana onboarding and every pending transaction: a newer version may not be able to resume an old `peaqos.log`.

---

## Demo happy path

A testnet walkthrough: set up a wallet and preview an activation. Activation is not possible on the agung testnet with the current release. It reverts there, even after a successful preview, so this walkthrough ends at the preview and spends no real money.

### Step 1: Install CLI

See [Install](#install).

<a id="step-2-init"></a>

### Step 2: Configure environment

```bash
peaqos init --network testnet --deployment-id agung-dev
```

When prompted:
- **Private key source:** `generate` (creates a fresh keypair and prints `Address:` and `Key:`; save the key securely and never share that line). Alternatively, choose `wallet` to create an OWS encrypted vault wallet: see `#admin-wallet-options` for details.
- **RPC URL:** `https://peaq-agung.api.onfinality.io/public`
- **Deployment ID:** `agung-dev` (written as `PEAQOS_DEPLOYMENT_ID`). Unset means `peaq-mainnet`, so never leave it out.
- **Solana RPC URL:** accept the default; the demo does not use it.
- **Gas Station URL:** leave blank (not available on agung)
- **Orchestration API URL** and **Orchestration API key:** leave both blank. The Machine Market is production and not part of the demo.

Run `peaqos whoami`. Continue only if it shows Network testnet, Chain ID 9990 and deployment `agung-dev`. If it shows `peaq-mainnet`, stop and set `PEAQOS_DEPLOYMENT_ID=agung-dev` in `.env`. An exported variable wins over `.env`, so also run `unset PEAQOS_DEPLOYMENT_ID PEAQOS_NETWORK PEAQOS_RPC_URL`. `Address: not configured` is expected here: with a raw key and a Solana RPC in `.env`, `whoami` does not show the address.

<a id="step-3-fund"></a>

### Step 3: Fund the wallet

The gas station is not available on agung testnet. Fund via the web faucet:

1. Copy the address from the `Address:` line that `peaqos init` printed, never the `Key:` line. If that output is gone, run `PEAQOS_SVM_RPC_URL= PEAQOS_SVM_NETWORK= peaqos whoami`
2. Go to: https://docs.peaq.xyz/peaqchain/build/getting-started/get-test-tokens
3. Request test tokens
4. Wait for the funds to appear in the block explorer

Block explorer: https://agung-testnet.subscan.io

<a id="step-4-activate"></a>

### Step 4: Preview the activation, then stop

The values below are examples. Write `did.json` using the [DID document schema](#did-document).

```bash
peaqos activate \
  --machine-type Sensor \
  --credential-subject-hex 0xdeadbeef \
  --manufacturer 0x3333333333333333333333333333333333333333 \
  --tier entry --did-document ./did.json --skip-funding --dry-run
```

A preview with too few test tokens still works and names the shortfall. The demo ends here. Do not run the command without `--dry-run` on the testnet. Activating a real machine happens on mainnet, costs real PEAQ and starts in a new directory: see [Activation](#activation).

---

## Admin wallet options

### W1: Existing wallet

You already have an EOA with PEAQ.

1. Add `PEAQOS_PRIVATE_KEY=0x<your-key>` to `.env`
2. Run `peaqos whoami` to confirm address and network

### W2: Generate fresh keypair

```bash
peaqos init
# Choose: Private key source → generate
```

The CLI generates a secp256k1 keypair, prints the address, and writes the key to `.env`.
**The private key is shown once on stderr: save it immediately to a secure location.**

Fund the new address:
- **Testnet:** web faucet (Step 3 above)
- **Mainnet:** transfer PEAQ to the address `peaqos init` printed

### W2.5: OWS encrypted vault wallet

Recommended for production. The key is stored encrypted in `~/.ows/` behind a passphrase instead of as plain text in `.env`.

```bash
pip install 'peaq-os-cli[ows]'
peaqos init                                  # Private key source → wallet, then a name and a passphrase
peaqos wallet export <name>                  # back up the recovery phrase right away
```

The recovery phrase is **not** shown when the wallet is created. Run the export in your own terminal and keep the phrase somewhere safe. Without `init`, use `peaqos wallet create <name>` and `peaqos wallet use <name>`.

To avoid repeated prompts, export `OWS_PASSPHRASE` in your shell. More commands: `knowledge/cli-reference.md` (`peaqos wallet`).

### W3: KMS / hardware wallet / multisig

The CLI signs with a raw key or an OWS wallet only. It has no KMS, Fireblocks, Ledger or Safe option. Use an OWS wallet (W2.5) with the CLI. For a KMS-backed signer, build on the SDK instead.

---

<a id="activation"></a>

## Machine activation

### Self-owned mode

The configured signer signs, owns and pays. Collect the machine type, permanent credential subject, manufacturer, tier and DID contents. Preview the current oracle-priced bond first.

```bash
peaqos activate \
  --machine-type Sensor \
  --credential-subject-hex 0xdeadbeef \
  --manufacturer 0x3333333333333333333333333333333333333333 \
  --tier entry --did-document ./did.json --dry-run
peaqos activate \
  --machine-type Sensor \
  --credential-subject-hex 0xdeadbeef \
  --manufacturer 0x3333333333333333333333333333333333333333 \
  --tier entry --did-document ./did.json
```

The second command spends real PEAQ on mainnet. It shows a fresh price and asks; check the bond before you answer. Activation is not possible on the agung testnet with the current release. On `agung-dev` or `agung-qa`, run them with `--skip-funding --dry-run` only.

### Machine-owned, operator-controlled mode

The machine key signs and pays gas and the bond. The machine owns the NFT. The configured operator becomes DID controller and signs nothing during activation. No prior operator activation is needed. Have the user save the machine key privately in a file with mode 0600, never in chat or a shell command containing the key.

```bash
peaqos activate \
  --machine-type Sensor \
  --credential-subject-hex 0xdeadbeef \
  --manufacturer 0x3333333333333333333333333333333333333333 \
  --tier entry --did-document ./did.json --for 0xMachine --machine-key ./machine.key --dry-run   # preview; run it without --dry-run to pay
```

The owner can transfer the NFT and rotate or clear the controller. The controller can suspend, resume, renew and update DID arrays, but cannot transfer the NFT or change the controller.

### Tier, payment and output

`--tier` is `entry`, `basic` or `pro`. The bond is priced at the oracle rate; voucher credit reduces the net payment. **The bond cannot be withdrawn.** Pay in PEAQ, the default: USDT is not configured on peaq mainnet and `--payment usdt` fails there.

`--dry-run` previews. `--json` writes one result object and does not grant consent. `--yes` is the only non-interactive consent. See `knowledge/cli-reference.md` for the complete flag and error tables.

Machine ID: `uint256(keccak256(abi.encode(machineType, credentialSubject)))`. Both inputs are permanent. IDs are canonical decimal strings, with no `0x` or leading zeros.

<a id="did-document"></a>

### DID document schema

Exactly three root fields, all required. Unknown fields, duplicate keys, and a root `id` or `controller` are rejected: `id` is computed on-chain and `controller` is set by the CLI from the mode.

```json
{
  "verificationMethods": [
    {
      "id": "#key-1",
      "methodType": "Ed25519VerificationKey2020",
      "controller": "0x1111111111111111111111111111111111111111",
      "publicKeyMultibase": "z6MkiExamplePublicKey"
    }
  ],
  "authentication": [0],
  "serviceEndpoints": [
    {
      "id": "#telemetry",
      "serviceType": "TelemetryService",
      "serviceEndpoint": "https://machine.example/telemetry"
    }
  ]
}
```

Each `authentication` entry is an index into `verificationMethods`. The CLI bounds-checks them because the contract stores them unchecked at mint.
Put documentation and API URLs into `serviceEndpoints`. The agent writes this file from the user's answers. Use real public verification keys, not the illustrative placeholders above.

---

<a id="solana"></a>

## Solana onboarding

A Solana-homed machine keeps its identity record, DID document and Machine NFT in Solana accounts that name a Solana key as owner. The bond is paid on Solana, in PEAQ or USDC, and booked on peaq, so the machine still has one subscription and one credit rating on peaq. Onboarding has seven stages; peaq's Trust Validator node carries the messages between the chains:

| Stage | Signer | `--phase` |
| --- | --- | --- |
| `[1/7]` Operator registration on peaq | operator wallet (once per owner wallet; later machines send nothing) | `registration` |
| `[2/7]` Activation request on Solana | owner wallet: the escrow moves in, the bond is sized and frozen | `request` |
| `[3/7]` Credit from peaq | the node; a wait, nothing signed | none |
| `[4/7]` Settlement on Solana | owner wallet: PEAQ to the vault, or USDC swapped for exactly the bond. **The point of no return** | `finalise` |
| `[5/7]` Bond on peaq | the node and peaq; a wait | none |
| `[6/7]` Native onboarding on Solana | owner wallet: mints the machine and its DID, and opens the link to peaq | `native_onboarding` |
| `[7/7]` Link Solana to peaq | the node delivers it on peaq without a messaging fee; the owner signs only on a LayerZero route | `linkage` |

Needs `pip install -U 'peaq-os-cli[solana,ows]'`. This skill covers it on mainnet only, with real money. If the user asked for testnet, stop here.

### Configure and prepare two wallets

One directory per machine, kept for every run: it holds `.env`, `did.json`, the journal `peaqos.log` and the record `onboarding-<machine-id>.json`.

```bash
mkdir -p solana-onboarding && cd solana-onboarding
peaqos init --network mainnet --deployment-id peaq-mainnet   # enter your own peaq RPC and a Solana mainnet RPC when asked
peaqos wallet create svm-operator
peaqos wallet create svm-owner
peaqos wallet show svm-operator --json
peaqos wallet show svm-owner --json
```

The run names both wallets, so the key source from `init` signs nothing here. Back up both recovery phrases with `peaqos wallet export`. Keep endpoint URLs in `.env`: an exported variable wins over `.env`, and the CLI warns when they differ. Use your own provider endpoint for peaq; the free public endpoints rate-limit an onboarding's reads (`RPC_RATE_LIMITED`). The public Solana endpoint works; a provider endpoint avoids the occasional rerun.

- **Operator wallet (peaq):** signs `[1/7]` only, about 0.01 PEAQ of gas, once per owner wallet. It owns the machine's points and revenue on peaq and pays no bond. Fund it with 0.05 PEAQ.
- **Owner wallet (Solana):** signs every Solana write and pays the bond from its own token account, in PEAQ on Solana (the OFT, mint `PEAQjk7SRS6rXHVFFmpRr7zrC4g5ZuEebpwTxvaLr3b`, 9 decimals) or USDC (mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, 6 decimals), plus rent and fees in SOL. Fund it with at least 0.015 SOL per machine and the bond in the pay-in token plus the cushion the preview shows. Getting PEAQ or USDC onto Solana is outside the CLI.

**Send the SOL before the first preview**: the preview simulates the writes with the owner wallet as the payer and refuses a wallet without SOL (`INSUFFICIENT_SOL`). Wallet creation does not fund anything. Each wallet has its own passphrase; the run asks for each once. Keep any `OWS_PASSPHRASE` in a private environment, never chat.

### Keep one original argument set

Write `did.json` using the [DID schema](#did-document): `controller` is the owner wallet's base58 address, `methodType` `Ed25519VerificationKey2020`, `publicKeyMultibase` its real key. Replace example service endpoints with the machine's own: they are written on chain and shown on its public MCR profile. Every invocation takes the same arguments. Set your own values first and use Bash; an empty one stops the command with an error:

```bash
OWNER=<base58 owner wallet>
MANUFACTURER=<base58 key>
MACHINE_TYPE=<type>
CREDENTIAL_SUBJECT_HEX=<0x...>

ARGS=(
  --chain solana
  --solana-owner "${OWNER:?}"                        # base58 owner wallet
  --manufacturer "${MANUFACTURER:?}"                 # base58, recorded without verification
  --machine-type "${MACHINE_TYPE:?}"                 # with the credential subject it fixes the machine ID for good
  --credential-subject-hex "${CREDENTIAL_SUBJECT_HEX:?}"
  --tier basic --did-document ./did.json
  --pay-in PEAQ                                      # or USDC
  --max-native-fee-lamports 50000                    # network + priority fee of each Solana write
  --max-native-rent-lamports 6000000                 # rent of each Solana write
  --timeout-seconds 300
)
```

Omit `--evm-operator`: the machine takes the operator from the registration. `--payment` belongs to the peaq flow; here it is `--pay-in`. All options: `knowledge/cli-reference.md`.

The request freezes the tier, the rail and the escrow, and the SDK fingerprints the owner, DID document, controller, manufacturer, identity and ceilings. Keep every value for every later run, and finish a machine before you upgrade the CLI.

### Preview, then run

```bash
peaqos activate "${ARGS[@]}" --operator-wallet svm-operator --dry-run   # signs nothing; ends with "Run it with --max-in N"
MAX_IN=<N from the preview>                         # escrow in base units of the pay-in token
ARGS+=(--max-in "$MAX_IN")
peaqos activate "${ARGS[@]}" \
  --operator-wallet svm-operator --owner-wallet svm-owner \
  --wait-minutes 60 --yes
```

`--operator-wallet` in the preview reads only the wallet's public address (no unlock); an owner wallet that is not registered yet cannot be quoted without it. The preview shows where the onboarding stands, the registration, the bond and the escrow against the owner's balance, the rents, the settlement path (on USDC, check it names the lookup table as verified) and all seven stages. `--yes` accepts every stage's terms as printed, so give it only after the user agreed to the whole plan; to decide at settlement, run stage by stage instead (`--phase registration` with the operator wallet, then `request`, `finalise`, `native_onboarding`, `linkage` with the owner wallet). Add no link fee cap: `--max-link-push-fee-lamports` is only for a LayerZero route, and only if the preview names one.

With a healthy node a first run took about 10 minutes. Done means exit `0` and `next_step.phase` equal to `complete` (the summary prints `link seq N applied`). Exit `0` on a single stage is not completion.

### The point of no return

Until `[4/7]` the owner can step out: `--phase cancel_request --owner-wallet svm-owner` returns the escrow in the pay-in token and the request's rents, from a request that is still `Pending` or `Committed`. After the settlement there is no cancel. If peaq refuses the bond, the Trust Validator refunds it in PEAQ to the owner's PEAQ token account (`ACTIVATION_REFUNDED`) and a rerun opens a new request. Bonds are not withdrawable.

### If it stops early

Run the printed `resume_command` in the same directory. It has no `--yes`, so it asks before the next step that pays. It reads `peaqos.log`, works out where the onboarding stands and starts there; no confirmed step is paid twice. Only a mint that provably never landed is signed again. That covers `PENDING` (exit `2`, naming `operator_binding`, `credit`, `bond` or `link_application`: the waits are also capped by the SDK, 3 minutes for the credit and 6 for the bond), Ctrl-C (`CANCELLED`, exit `1`, or `PENDING`, exit `2`, when a journaled write's outcome still needs reconciling), a timeout and a lost connection. After a refund or a cancelled request a rerun opens a new request and escrows again. Never delete the journal, change the inputs or send a replacement transaction yourself.

### See what ran and read the state

```bash
peaqos machine history <decimal-id> --chain solana       # every transaction on both chains, then totals per payer
peaqos -v machine history <decimal-id> --chain solana    # plus full references and explorer links
peaqos machine status <decimal-id> --json --chain solana # native state, with the top-level link block
```

`machine history` needs no journal or wallet, only the chain configuration in `.env`. How to read both outputs: `knowledge/cli-reference.md` (`peaqos machine`).

---

<a id="events"></a>

## Event submission

Events build the machine's MCR history. The machine's owner or DID controller signs. **On peaq the command sends at once: no preview, no question.** Check the values first.

```bash
# Revenue: the machine earned money
peaqos qualify event \
  --machine-id <decimal-id> --type revenue --value 123 --currency USD \
  --ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)"

# Activity: the machine did work
peaqos qualify event \
  --machine-id <decimal-id> --type activity --value 0 \
  --ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)"

# Backed by a transaction on the source chain (more weight in the MCR)
peaqos qualify event \
  --machine-id <decimal-id> --type revenue --value 500 --ts 1735000000 \
  --trust onchain --source-tx 0x<64-hex>
```

- `--value` is in the currency's smallest unit: `123` is USD 1.23, `100` with `JPY` is 100 yen.
- `--ts` must not be later than the chain's block time (`FUTURE_TIMESTAMP`). Unix seconds or ISO 8601 with timezone.
- A Solana-homed machine sends its events on Solana, with a dry run, a question and its own recovery command. Read [its section](knowledge/cli-reference.md#solana-events) first.

---

<a id="queries--fleet-management"></a>

## Queries and fleet management

`qualify mcr` and `show machine` use decimal machine DIDs at the MCR host of the selected deployment: `https://mcr.peaq.xyz` on `peaq-mainnet`, which is also what an unset `PEAQOS_DEPLOYMENT_ID` selects. `agung-dev` and `agung-qa` have no MCR. `show operator machines` always uses an address DID. MCR reads go over HTTP only and need no signer.

### Check a machine's MCR

```bash
peaqos qualify mcr did:peaq:<decimal-id>

# Machine-readable output
peaqos qualify mcr did:peaq:<decimal-id> --json | jq '.mcr_score'
```

### Inspect a machine's full profile

```bash
peaqos show machine did:peaq:<decimal-id>
```

### List an operator's fleet

```bash
peaqos show operator machines did:peaq:0x<operator-address>
```

### Machine lifecycle, ownership and DID management

All commands and rules are in `knowledge/cli-reference.md` (`peaqos machine`). Read them before a write. The most used:

```bash
peaqos machine status <decimal-id> --json
peaqos machine subscription renew <decimal-id>   # shows the maximum price, then asks
peaqos machine transfer <decimal-id> 0xRecipient --dry-run   # cannot be undone: confirm the address, then run it without --dry-run
```

On mainnet every write costs real PEAQ or SOL. `subscription activate` and `subscription renew` have no `--dry-run`. In a terminal they show the maximum price and ask; without a terminal and without `--yes` they show it, exit `1` and send nothing.

### Fleet management recipes

**Count machines in fleet:**
```bash
peaqos show operator machines did:peaq:0x<operator> --json | jq '.machines | length'
```

**Get MCR scores for all machines:**
```bash
peaqos show operator machines did:peaq:0x<operator> --json | jq '.machines[] | {did, mcr_score, mcr}'
```

**Find machines with no rating (NR):**
```bash
peaqos show operator machines did:peaq:0x<operator> --json \
  | jq '.machines[] | select(.mcr == "NR") | .did'
```

**Find machines rated A or above:**
```bash
peaqos show operator machines did:peaq:0x<operator> --json \
  | jq '.machines[] | select(.mcr_score >= 75) | {did, mcr_score, mcr}'
```

---

## Monetization

Mainnet only.

```bash
peaqos monetize status <decimal-id> --json
peaqos monetize opt-in <decimal-id>
peaqos monetize opt-out <decimal-id>
```

Status is a public read. Opt-in and opt-out are signed by the machine's current owner or DID controller, for a Solana-homed machine only by the owner's OWS wallet; use `--yes` only after consent. After a timeout, read `peaqos monetize status` first. Provider setup for an opted-in machine: only you run it, in your own terminal, after reading the plan. See `peaqos monetize provision` in `knowledge/cli-reference.md`.

---

<a id="scale"></a>

## Scale / Machine Market

**Scale is paused: Machine Markets is not open to new partners yet.** Commands and flags may still change. The commands use the production Machine Market, and orders spend real money on the chain they name; `peaqos whoami` does not protect these payments. Do not use them for testing on agung.

Set `PEAQOS_ORCHESTRATION_URL=https://orchestration.peaq.xyz` in `.env` first. `PEAQOS_ORCH_API_KEY` is only needed when a command answers `AUTH_REQUIRED`. Only an active, bonded machine homed on peaq or Solana is accepted (`MACHINE_NOT_ACTIVATED` otherwise).

### Two machine IDs: don't mix them up

- **On-chain machine ID**: the full-width `uint256` returned by `peaqos activate`, written as a decimal string of up to 78 digits. Used by `peaqos qualify event --machine-id` and every `peaqos machine` command.
- **Market machine ID**: string like `mach_abc123` returned by `peaqos scale machine onboard`. Used by every `peaqos scale ...` command.

### Step 1: Register the machine in the Market

```bash
peaqos scale machine onboard \
  --identity-ref did:peaq:<decimal machine id> \
  --display-name "Solar Inverter #4821" \
  --owner-id <owner-id> \
  --machine-type edge-node \
  --runtime-profile linux-docker \
  --capabilities inference,data-feed \
  --identity-key-file ./controller.key
```

Signing the identity challenge (checked in this order):
1. `--identity-key-file ./controller.key`: the DID controller key, `0x` + 64 hex for a machine on peaq, a `solana-keygen` JSON keypair for one on Solana
2. Active OWS wallet (`PEAQOS_OWS_WALLET` set): signs via the vault
3. Manual prompt: the CLI displays the challenge and asks you to paste the signature (EIP-191 for a peaq-homed machine, base58 Ed25519 for a Solana-homed one)

The plain `PEAQOS_PRIVATE_KEY` in `.env` does **not** auto-sign the identity challenge: without `--identity-key-file` or an OWS wallet, the CLI falls through to the manual prompt every time.

Capture the `mach_*` machine ID from the output: you'll need it for every other `scale` command.

### Step 2: Pair an AI agent

Pairing returns a **pairing token**, shown once and valid for one hour by default, that authorises the agent to search and order on the machine's behalf.

```bash
peaqos scale agent pair \
  --machine-id mach_<id> \
  --agent-address 0x<agent-address> \
  --agent-provider teneo \
  --agent-role machine-market-buyer \
  --per-tx-limit 10.00 \
  --daily-limit 100.00 \
  --currency USD
```

Run it in your own terminal, not through an agent. Save the token in a file only you can read (`chmod 600 ./pairing.token`), never in chat. The agent signs the pairing challenge with `--agent-key-file`, a Solana agent also with `--agent-wallet`; without them the CLI asks for a pasted signature.

If the token is lost or expired (`AGENT_AUTH_INVALID`, `AGENT_AUTH_EXPIRED`), get a new token for the same pairing. Its limits stay as they are, and the new token is also shown once:

```bash
peaqos scale agent refresh <pairing-id> \
  --machine-id mach_<id> \
  --agent-address 0x<agent-address> \
  --agent-provider teneo \
  --agent-role machine-market-buyer
```

If you paired with your own `--agent-did`, pass the same one here. Otherwise the Market expects the default DID and refuses the proof.

### Step 3: Search the Market

```bash
peaqos scale search \
  --machine-id mach_<id> \
  --service-type oracle.price-feed \
  --agent-pairing-id <pairing-id> \
  --pairing-token-file ./pairing.token \
  --operation get-latest-price \
  --budget-amount 5.00 \
  --budget-currency USD
```

Useful filters:
- `--native-only`: only return services that execute directly via the API (no external handoff)
- `--allow-handoff`: explicitly include services that hand off to an external endpoint
- `--region eu-west`: preferred region
- `--capabilities realtime,verified`: required service capabilities

Output includes a search ID and, per quote, a quote ID, service ID, score and execution mode. In `--json` output the two IDs are `.id` and `.quotes[].id`. Capture the top-ranked quote for the order step.

If nothing comes back: remove `--native-only`, add `--allow-handoff`, raise `--budget-max`, or broaden `--service-type`.

<a id="place-an-order"></a>

### Step 4: Place an order

The search table and the CLI's own question do not show the amount. Get it from the quote in `peaqos scale search ... --json`: `.quotes[].pricing.amount` and `.quotes[].pricing.currency`. Agree to it before you run the command. `--json` and `--yes` skip the question and pay at once. If a payment is required and the quote has no amount, do not place the order.

The provider sets the real charge only after the order is created, so it can be higher than the quote. Pay only quotes in USD or USDC; if a quote names another currency, stop and tell the user. Always pass the approved amount as `--budget-amount`, with the quote's currency as `--budget-currency`: above it the Market can answer `AGENT_SPEND_LIMIT_EXCEEDED`; agree to a new amount before you raise it. The budget is no guarantee: also keep the pairing's `--per-tx-limit` and `--daily-limit` low.

Read `.quotes[].payment.required` and `.quotes[].payment.default_rail` together. `required: false` alone does not make an order free:
- **x402** (`true` and `x402`): a paid order. Everything above applies.
- **Not required** (`false` and `not-required`): the Market takes no payment, and `pricing.amount` can be empty. Pass `--budget-amount 0`. oneM2M orders are always of this kind and refuse both budget flags: leave them out there. They act on a real device, for example open a door; for `execute-action` a missing `action` in the input means `OPEN`. This does not mean that nobody pays. Some services bill an account outside the order, for example an Akash deployment or Walrus storage. Read `.quotes[].pricing.notes` and `.quotes[].payment.notes` first. If one of them names a cost, billing or a funded account or wallet, or `.quotes[].pricing.mode` is `quote-required`, the order can cost money although the quote shows no amount.
- **Anything else**, such as `external`: do not place the order, also when `required` is `false`. This command cannot finish it. Use the link in `.quotes[].payment.external_url` instead.

Most services also need the request itself, such as the question for Wolfram Alpha. `peaqos scale service show <service-id> --machine-id <id> --pairing-token-file ./pairing.token --json` lists the fields of each operation. Put them in a JSON file and pass it as `--input`, with the `--operation` of the quote. A provider can charge for a request it rejects, so check the file before a paid order.

```bash
peaqos scale order <service-id> \
  --machine-id mach_<id> \
  --agent-pairing-id <pairing-id> \
  --pairing-token-file ./pairing.token \
  --search-id <search-id> \
  --quote-id <quote-id> \
  --operation <operation> \
  --input ./input.json \
  --budget-amount <approved-amount> \
  --budget-currency <currency>
```

Payment shape depends on the service:
- **No payment required**: 2-step create → execute
- **x402**: 6-step create → intent → sign → proof → execute → confirm, used by paid-HTTP Agentic Market services (e.g. Wolfram Alpha over USDC on Base). The CLI signs the provider's payment challenge locally with the active wallet: no separate on-chain transfer, no tx-hash prompt: and confirms delivery automatically.

Never pay before the order or outside the CLI, and never pass `--payment-tx-hash`, `--payment-chain`, `--payment-token` or `--skip-payment`. `peaqos scale order` always creates a new order and cannot attach an earlier payment to it, and the Market accepts a payment proof only for x402. The money sent first would not count, and an x402 order would charge again.

The CLI creates the order, prints a summary with the payment status, not the amount, and asks once before it pays. Run it in a terminal where you can answer. Capture the `order_id` and read the result with `peaqos scale order status <order-id>`. If it stops or fails after the order was created, check that status. Do not place the order or pay again.

### Step 5: Confirm or dispute

x402 orders skip this step: they are confirmed automatically at placement, `order received` on them fails with `ORDER_CLOSED`, and disputes are unavailable once confirmed. For all other rails:

```bash
# Confirm delivery: a held payment becomes release_pending; the command moves no money
peaqos scale order received <order-id> --pairing-token-file ./pairing.token

# Dispute: freezes payment, --reason is required
peaqos scale order dispute <order-id> \
  --reason "Service output did not match expected schema" \
  --pairing-token-file ./pairing.token
```

### Order management recipes

```bash
# Status of one order (platform auth: no pairing token needed)
peaqos scale order status <order-id>

# All orders for a machine, paginated
peaqos scale order list --machine-id mach_<id> --limit 20

# Next page
peaqos scale order list --machine-id mach_<id> --limit 20 --cursor <cursor-from-previous-output>

# Machine-readable for scripts
peaqos scale order list --machine-id mach_<id> --json | jq '.[] | {id, status, service_id}'   # with --limit the output is an envelope: use '.items[]'
```

---

<a id="stream"></a>

## Stream / data sales

Sell the data a machine produces: chunk, encrypt and sign it, grant paying buyers access, get paid. Experimental. Full flag tables in `knowledge/cli-reference.md`.

**Private** keys (owner/buyer X25519, machine Ed25519) are passed as **file paths**: one line of 64 hex chars, `chmod 600`, never inline. X25519 **public** keys are shared openly and passed inline as flags. The seller's owner X25519 private key is the only thing that can grant access; the buyer's X25519 private key is the only thing that can decrypt. Neither is recoverable: back both up.

### Seller: package data

```bash
peaqos stream publish \
  --input ./telemetry.bin --output-dir ./out \
  --owner-public-key 0x<64hex> --operator-public-key 0x<64hex> --machine-public-key 0x<64hex> \
  --signing-key-file ./machine-ed25519.key \
  --machine-did <machine-did> --machine-key-id "<machine-did>#keys-1"   # did:peaq:<decimal machine id>

# Optional: host the ciphertext on S3 (AWS charges for it, also for a testnet machine; needs pip install "peaq-os-cli[s3]" + S3 creds in env)
peaqos stream publish ... --s3 s3://my-bucket/streams/ --s3-region eu-west-1
```

No wallet, no on-chain writes: the only network I/O is URL input and the optional S3 upload. Output: `chunk-<i>.json` envelopes, `chunk-<i>.bin` ciphertext, `manifest.json`. Use a new folder each time: files with the same name are replaced, also by `grant` and `consume`.

### Seller: grant access

```bash
# Manual: re-wrap chunk keys for one known buyer (offline)
peaqos stream grant \
  --chunk-dir ./out --buyer-public-key 0x<64hex> --buyer-id did:peaq:0x<buyer> \
  --owner-private-key-file ./owner-x25519.key --output-dir ./buyer-access

# Automatic: wait for payment confirmation, then grant + deliver to S3 (AWS charges for it)
peaqos stream distribute \
  --chunk-dir ./out --owner-private-key-file ./owner-x25519.key \
  --confirmation-url https://api.example.com/orders/ord-001/status \
  --order-id ord-001 --delivery s3 --s3 s3://my-bucket/distributes/
```

`distribute` blocks (default: poll every 30s, give up after 1h) and prints a pre-signed download URL for the **first** buyer-access file. `--delivery` supports only `s3`: the SDK's machine-to-machine P2P delivery channel has no CLI flag. On `grant`, exit 2 on a key-commitment mismatch means the wrong owner key; `distribute` reports the same mismatch as a validation error at exit 1. Point `--confirmation-url` only at an endpoint you or your platform control: its response decides who gets access.

### Buyer: pay

**This spends real money.** On peaq it pays through `PEAQOS_RPC_URL`, on Base and Solana through `--rpc-url`. `peaqos whoami` does not protect these payments: do not run it for a testnet user.

```bash
# Transfer + submit proof in one run
peaqos stream pay \
  --seller-address 0x<seller> --amount 1.0 --chain base --order-id ord-001 \
  --rpc-url https://mainnet.base.org \
  --token-address 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 \
  --confirmation-url https://api.example.com/payments/proof

# Proof only: transfer already done, or the proof step failed
peaqos stream payproof \
  --tx-hash 0x<hash> --order-id ord-001 --confirmation-url <url> \
  --chain base --payer-address 0x<buyer> --payee-address 0x<seller> --amount 1.0 \
  --token-address 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913   # repeat the token of the transfer; omitted means native token
```

Chains: `peaq`, `base`, `solana` (`--rpc-url` required for base/solana; solana needs `pip install 'peaq-os-cli[solana,ows]'` and an active OWS wallet with a Solana account, `PEAQOS_OWS_WALLET`, a raw key is refused). If proof fails or is not `accepted`, resubmit with `payproof`, never pay twice. After any error, check the paying wallet on the explorer. A missing transfer can still arrive: do not pay again until it is certain that the first one can no longer go through.

### Buyer: decrypt

```bash
# Local mode (offline)
peaqos stream consume \
  --chunk-dir ./out --access-dir ./buyer-access --data-dir ./out \
  --buyer-private-key-file ./buyer-x25519.key --buyer-id did:peaq:0x<buyer> \
  --output ./recovered.bin

# Remote mode: fetch a self-contained release bundle
peaqos stream consume \
  --download-url "https://bundles.example.com/releases/ord-001/" \
  --buyer-private-key-file ./buyer-x25519.key --buyer-id did:peaq:0x<buyer> \
  --output ./recovered.bin
```

> ⚠️ `--download-url` needs a **self-contained bundle** (chunk envelopes + `.bin` blobs + access files, served as a `manifest.json` listing or a ZIP). It does **not** accept the pre-signed URL from `peaqos stream distribute`: that URL carries only the first buyer-access file.

Every chunk is verified (hash, signature, chain link) before decryption; `--skip-verify` is for debugging only.

---

## Verify

> **Experimental.** The CLI reads a machine's KYB and chip records and builds chip evidence locally. Nothing in the CLI writes a Verify record.

A read needs only the API origin: no wallet, key, RPC or deployment ID.

```bash
export PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz   # or put it in .env, or pass --verify-api-url before the command name
peaqos verify status <decimal-id> --json
```

`kyb` and `chip` each report their own status; there is no combined one. `unverified` on an existing machine is a normal, successful read. Verify reads machines homed on peaq only: a Solana-homed machine always gets `Verify state is temporarily unavailable; retry later.` (exit 2).

The chip preflight (`peaqos verify chip prepare`, `controller-request`, `finalize`) is for machines on peaq with an Infineon OPTIGA Trust M Express. It starts from a challenge that peaq's onboarding service issues and that is valid for at most five minutes. All steps: https://docs.peaq.xyz/peaqos/functions/verify#verify-a-chip-end-to-end. Flags and exit codes: `knowledge/cli-reference.md`.

---

## Network reference

### agung testnet

| Parameter | Value |
|-----------|-------|
| `PEAQOS_NETWORK` | `testnet` |
| `PEAQOS_DEPLOYMENT_ID` | `agung-dev` or `agung-qa` |
| Activation | Not possible with the current release: previews only |
| Chain ID | 9990 |
| RPC URL | `https://peaq-agung.api.onfinality.io/public` |
| MCR API | None: `qualify mcr` and `show` exit 3 with `CONFIG_ERROR` |
| Gas Station | Not available: use web faucet |
| Block explorer | https://agung-testnet.subscan.io |
| Faucet | https://docs.peaq.xyz/peaqchain/build/getting-started/get-test-tokens |

### mainnet

| Parameter | Value |
|-----------|-------|
| `PEAQOS_NETWORK` | `mainnet` |
| `PEAQOS_DEPLOYMENT_ID` | `peaq-mainnet` (also the default when unset) |
| MCR API | `https://mcr.peaq.xyz` |
| Chain ID | 3338 |
| RPC URL | `https://peaq.api.onfinality.io/public` |
| Gas Station | `https://depinstation.peaq.xyz` |
| Transaction and block explorer | https://peaq.subscan.io |

The CLI takes every contract address from the SDK's deployment record. `peaqos whoami --json` prints them in full; without `--json` they are shortened.

Machine Explorer: `https://machines.peaq.xyz/machine/<decimal machine id>`. Allow indexing time. Use Subscan for transactions and blocks.
