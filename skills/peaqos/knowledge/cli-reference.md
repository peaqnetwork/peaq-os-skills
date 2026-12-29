# peaqOS CLI Reference

Full reference for the `peaqos` command, for CLI 0.1.5 or newer on Python 3.10 or newer. `peaqos <command> --help` prints the live flags. Chain commands read `.env` in the working directory. Offline Stream commands need no wallet and no RPC.

```bash
python3 -m venv .peaqos-env
source .peaqos-env/bin/activate
pip install -U peaq-os-cli                  # add extras as needed: 'peaq-os-cli[ows]', '[solana,ows]', '[s3]'
```

| Extra | Needed for |
|-------|------------|
| `ows` | Encrypted OWS wallets (`peaqos wallet`, `PEAQOS_OWS_WALLET`) |
| `solana` | Everything on Solana: onboarding, events and management of Solana-homed machines, `stream pay --chain solana` |
| `s3` | `stream publish --s3`, `stream distribute` |

---

## Global flags

They go before the command name.

| Flag | Effect |
|------|--------|
| `--version` | Print CLI and SDK versions |
| `-v` / `--verbose` | DEBUG logging to stderr |
| `-q` / `--quiet` | Log errors only and hide progress; results still print |
| `--svm-rpc-url`, `--svm-network` | Override `PEAQOS_SVM_RPC_URL` and `PEAQOS_SVM_NETWORK` |
| `--orchestration-url`, `--orch-api-key` | Override the Scale settings |
| `--verify-api-url` | Override `PEAQOS_VERIFY_API_URL` |

---

## `peaqos init`

Wizard that writes `.env` (mode `0600`) and then runs `whoami`. It asks for the network, the private key source (`paste`, `generate` or `wallet`), RPC URL, deployment ID, Solana RPC URL, Gas Station URL and the two optional Scale settings. `wallet` creates an OWS vault wallet and writes `PEAQOS_OWS_WALLET` instead of `PEAQOS_PRIVATE_KEY`.

```bash
peaqos init
peaqos init --force            # overwrite an existing .env without asking
peaqos init --non-interactive  # read all values from the environment
peaqos init --network testnet --deployment-id agung-dev  # testnet, previews only
```

`PEAQOS_DEPLOYMENT_ID` alone selects the contracts. Unset means `peaq-mainnet`, also when `PEAQOS_NETWORK=testnet`. The CLI ignores `TOKENOMICS_DEPLOYMENT_ID`, the `*_ADDRESS` variables and `PEAQOS_MCR_API_URL`; only `peaqos -v` names the ones that are set.

## `peaqos whoami`

Read-only. Prints the signing address, network, chain ID, RPC URL and a `Deployment:` block with the deployment ID, its chain ID and the contract addresses (`--json` prints them in full). Check it after `init`: network and deployment must both be the ones you want. An exported variable wins over `.env`.

- With a raw key and a Solana RPC in `.env` it prints `Address: not configured`. `PEAQOS_SVM_RPC_URL= PEAQOS_SVM_NETWORK= peaqos whoami` shows the address.
- It says nothing about the chain that a `scale order` or `stream pay --rpc-url` pays on, and it does not check the Solana cluster.

## `peaqos activate`

Onboards a machine on peaq: one transaction, after a token approval if one is needed. It mints the NFT, stores the DID document, bonds the subscription tier and records the home chain. If it fails, a confirmed approval stays. For a machine on Solana see [Solana activation](#solana-activation---chain-solana). On `peaq-mainnet`, which is also the default, it costs real PEAQ. Activation is not possible on the agung testnet with the current release: on `agung-dev` and `agung-qa` use `--dry-run` only.

```bash
# Preview: machine ID, bond, voucher credit, fees, net PEAQ. Submits nothing.
peaqos activate \
  --machine-type Sensor \
  --credential-subject-hex 0xdeadbeef \
  --manufacturer 0x3333333333333333333333333333333333333333 \
  --tier entry \
  --did-document ./did.json --dry-run
```

Drop `--dry-run` to submit. Add `--for 0xMachine --machine-key ./machine.key` for machine-owned mode.

| Flag | Required | Meaning |
| :-- | :-- | :-- |
| `--machine-type` | yes | Identity domain. With the next flag it fixes the permanent machine ID. |
| `--credential-subject-hex` | yes | `0x`-prefixed identity-anchor bytes. |
| `--manufacturer` | yes | Manufacturer address. Recorded, never verified. |
| `--tier` | yes | `entry`, `basic` or `pro`. |
| `--did-document` | yes | Path to a UTF-8 JSON DID document ([schema](../GUIDE.md#did-document)). |
| `--for` | no | Machine EOA address. Switches to machine-owned mode; requires `--machine-key`. |
| `--machine-key` | no | File with the machine's `0x`-prefixed hex private key. There is no inline key flag: a file keeps the key out of shell history and `ps`. |
| `--payment` | no | Keep the default `peaq`. `usdt` (with `--slippage-bps`) is not configured on peaq mainnet and fails there. |
| `--skip-funding` | no | Skip the Gas Station funding step. The quoted cost is still checked. |
| `--dry-run` | no | Preview and stop. |
| `--json` | no | One JSON object on stdout. Never consent. |
| `--yes` / `-y` | no | Accepts the fresh quote of this run without a question. |

The machine ID is `uint256(keccak256(abi.encode(machineType, credentialSubject)))`. Neither input can change later, and the same pair can never be activated twice.

| Mode | Who signs, owns and pays | DID controller |
| :-- | :-- | :-- |
| Self-owned (no `--for`) | Your configured signer | Same address |
| Machine-owned, operator-controlled (`--for` + `--machine-key`) | The **machine** wallet: gas and the bond | Your configured signer (OWS wallet or `PEAQOS_PRIVATE_KEY`), which signs nothing here |

The owner can transfer the NFT and set or clear the controller. The controller can suspend, resume, renew and update the DID arrays, but cannot transfer the NFT or change the controller.

#### Output, exit codes and `error_code`

Progress, preview and prompts go to stderr. stdout carries only the summary, or one JSON object with `--json`. Machine IDs and other large integers are **decimal strings** in JSON. `status` is `preview`, `activated`, `already_active` or `pending`; a failure carries a stable `error_code`. Input errors before that point have no JSON report.

| Exit | `error_code` examples |
| :-- | :-- |
| `1` | `INVALID_INPUT`, `INVALID_TIER`, `CANCELLED_BEFORE_SUBMIT` |
| `2` | `ORACLE_UNPRICED`, `INSUFFICIENT_PEAQ`, `QUOTE_MOVED`, `TX_REVERTED`, `EVENT_MISMATCH`, `PENDING`, `TECHNICALLY_PAUSED`, `RPC_FAILED`, `RPC_RATE_LIMITED` |
| `3` | `DEPLOYMENT_UNKNOWN`, `DEPLOYMENT_RETIRED`, `CHAIN_MISMATCH`, `PEER_MISMATCH`, `ADDRESSES_UNSET`, `NOT_ECONOMIC_AUTHORITY` |

A dry run with too little PEAQ still exits `0` and names the shortfall. What to do for each code: `troubleshooting.md`.

#### Pending transactions and `peaqos.log`

A submitted transaction without a receipt is reported as `PENDING` (exit `2`) with its hash. It may still mine. Every hash is written to `./peaqos.log` **before** the wait. Rerun the same command in the same directory without `--yes`: it checks the recorded hash first and asks before it sends anything new. Never submit a second activation for the same machine, and never delete `peaqos.log` while a transaction is open.

### Solana activation (`--chain solana`)

Mainnet only in this skill. Needs `pip install -U 'peaq-os-cli[solana,ows]'` and both RPCs in `.env`. The seven stages, the setup and the full command are in [GUIDE.md](../GUIDE.md#solana). Without `--phase`, one command runs every stage the onboarding still needs. All `activate` identity flags above apply, with base58 keys for `--manufacturer` and the DID controllers.

| Solana option | Meaning |
| --- | --- |
| `--solana-owner` | Required. The owner wallet's base58 public key. |
| `--operator-wallet`, `--owner-wallet` | OWS wallet names. Both default to `PEAQOS_OWS_WALLET`, which names only one, so the one-command run needs both. |
| `--tier` | `entry`, `basic` or `pro`. The quote refuses a tier the deployment does not price. |
| `--pay-in` | `PEAQ` (default, 9 decimals) or `USDC` (6 decimals, swapped for exactly the bond). USDT is listed but has no route (`SETTLEMENT_UNAVAILABLE`). |
| `--max-in` | Required to open a request: the escrow in base units of the pay-in token. `--dry-run` suggests it. What the bond does not use comes back at settlement. |
| `--slippage-bps` | Default `100`: the cushion on the suggested escrow. |
| `--max-native-fee-lamports`, `--max-native-rent-lamports` | Required ceilings for each Solana write (network fee, rent). |
| `--compute-unit-price-micro-lamports` | Default `10000`. `0` sends without priority, which the public endpoint can drop under load. |
| `--compute-unit-limit` | Optional budget for the mint. By default it is sized from the simulation. |
| `--max-link-push-fee-lamports` | Only when the preview names a LayerZero route; at least `1`. The Trust Validator route that mainnet uses has no messaging fee. Refused with any phase other than `linkage`. |
| `--wait-minutes` | `0` to `60`, default `0`: budget for the waits. The credit wait also stops after 3 minutes and the bond wait after 6. Refused with `--dry-run`. |
| `--timeout-seconds` | Time per write attempt, default `300`. Not a spending limit. |
| `--solana-controller` | Optional controller; omitted means owner only. |
| `--evm-operator` | Optional check: must equal the operator wallet's peaq address. Omit it. |
| `--phase` | `registration`, `request`, `finalise`, `native_onboarding`, `linkage` or `cancel_request`. |
| `--nonce` | With `cancel_request` only: the request to cancel, default the latest. |
| `--audit` | With `--dry-run` only: re-reads every transaction of the onboarding from `peaqos.log`. |

`--for` and `--machine-key` are rejected. `--payment`, `--max-net-peaq-amount` and `--max-usdt-amount` are refused with `OPTION_NOT_FOR_CHAIN`. Done is exit `0` with `next_step.phase` equal to `complete`; exit `0` on one stage is not completion. Every stop prints `resume_command`.

## `peaqos machine`

Everything after onboarding. On mainnet every write costs real gas. Never run `subscription activate` or `subscription renew` for a testnet user: they revert there and have no `--dry-run`.

```text
peaqos machine status MACHINE_ID
peaqos machine history MACHINE_ID --chain solana
peaqos machine suspend MACHINE_ID
peaqos machine resume MACHINE_ID

peaqos machine subscription activate MACHINE_ID --tier TIER
peaqos machine subscription renew MACHINE_ID

peaqos machine approve MACHINE_ID OPERATOR
peaqos machine approve-all OPERATOR --allow|--revoke
peaqos machine transfer MACHINE_ID TO --dry-run
peaqos machine transfer MACHINE_ID SOLANA_RECIPIENT --chain solana --evm-operator NEW_OWNERS_PEAQ_OPERATOR --dry-run

peaqos machine did set-controller MACHINE_ID CONTROLLER
peaqos machine did clear-controller MACHINE_ID
peaqos machine did set-verification-methods MACHINE_ID --file PATH
peaqos machine did set-authentication MACHINE_ID --index N    # repeat --index, or pass --clear
peaqos machine did set-services MACHINE_ID --file PATH

peaqos machine set-evm-operator MACHINE_ID EVM_OPERATOR --chain solana
peaqos machine registry-push status MACHINE_ID
peaqos machine registry-push escrow MACHINE_ID
peaqos machine registry-push request MACHINE_ID
peaqos machine registry-push flush MACHINE_ID
peaqos machine relocation status MACHINE_ID --destination-rpc-url URL --destination-deployment-id ID
peaqos machine journal list
peaqos machine journal export --out FILE
```

Machine IDs are canonical decimals: no `0x`, no leading zeros. Every write accepts `--yes`, `--json` and, except `subscription activate` and `subscription renew`, `--dry-run`. A write checks the journal for an open transaction, shows a preview, asks, submits once and records the hash before it waits. A rerun reconciles an open hash. Once that is confirmed, the next rerun is a **new write**, so check state with `machine status` and never rerun a write with `--yes` to look.

- **Who may sign.** Suspend, resume, renew and DID updates: owner or controller. `set-controller`, `clear-controller` and transfer: owner only. Points from a renewal go to the **owner**, also when the controller pays.
- **`transfer` cannot be undone and does not check the receiver.** A machine sent to a contract that cannot handle NFTs can be lost for good. Confirm the full receiving address with the user and run it with `--dry-run` first. It keeps the DID controller. The preview shows a fee for telling the connected chains. `--unsafe` and `--data-hex` are refused (`SAFE_TRANSFER_UNSUPPORTED`).
- **Approvals do not permit transfers** on the current contracts. `approve-all` still covers every machine the signer owns, including later ones. On Solana, `approve` and `approve-all` do not exist.
- **`suspend` does not pause billing.** It only sets a flag on the machine. The subscription period and renewal date stay the same.
- **Price first.** Without a terminal and without `--yes`, a write shows its preview, exits `1` and sends nothing. For `subscription activate` and `subscription renew` this is the way to see the maximum price: add `< /dev/null`.
- **Renewal** keeps the stored tier and extends from the stored period end. Do not pass `--tier`: it is refused with `RENEWAL_TIER_UNSUPPORTED` (exit `3`). Pay in PEAQ; `--payment usdt` is not configured on peaq mainnet.
- **DID setters replace the whole array.** The file or index list is the complete new state. Authentication indices point into the verification methods by position.
- **Relocation is read-only** and disabled on chain today.
- **Solana-homed machines** need `--chain solana`, the `[solana,ows]` extras and the owner's or controller's OWS wallet in `PEAQOS_OWS_WALLET`. A live write also needs `--max-native-fee-lamports` and `--max-native-rent-lamports`; the dry run prints both. `registry-push` has its own fee flags, and the subscription commands have no `--chain`.
- **`registry-push`** shows and repairs how a machine's record reaches the connected chains. peaq's Trust Validator node delivers it without a messaging fee, so read `status` first and wait. `flush` is only for a pending LayerZero destination. `--fund` tops up the escrow: treat that money as given away, because it creates no refund claim.
- **`machine history --chain solana`** lists every transaction of an onboarding on both chains, then totals per payer. It needs no journal or wallet. A source it could not read is named and it exits `2`; the rows shown are exact.
- **`machine journal`** reads `peaqos.log` offline.

```bash
peaqos machine status <machine-id> --json
peaqos machine subscription renew <machine-id> < /dev/null   # shows the maximum price, sends nothing
peaqos machine transfer <machine-id> 0xRecipient --dry-run   # confirm the address, then run it without --dry-run
```

`machine status` reads the chain. Without a peaq record it falls back to Solana when `PEAQOS_SVM_RPC_URL` is set: `status: "observed"` with `native_current_state`. With `--chain solana` it reads the Solana state and the `link` block (`not_pushed`, `pending_application`, `linked` or `unavailable`). `present` proves the accounts exist, not that the link is complete. Exit codes and `error_code` values are the ones of `peaqos activate`.

## `peaqos qualify event`

Submits one machine event to the EventRegistry of the machine's home chain. The signer must be the machine's **owner or DID controller**, and the subscription must be Active or in Grace.

**On peaq the event is sent at once, without a preview or a question**, and costs gas. `--dry-run` exists only for Solana-homed machines and exits `1` on peaq.

```bash
# Revenue: 123 = USD 1.23
peaqos qualify event --machine-id <decimal-id> --type revenue --value 123 --ts 1735000000

# Activity, ISO timestamp
peaqos qualify event --machine-id <decimal-id> --type activity --value 0 --ts "2026-04-22T12:00:00Z"

# Backed by a transaction on the source chain
peaqos qualify event --machine-id <decimal-id> --type revenue --value 500 --ts 1735000000 \
  --trust onchain --source-tx 0x<64-hex>
```

| Flag | Default | Purpose |
|------|---------|---------|
| `--machine-id` | required | On-chain machine ID, decimal |
| `--type revenue\|activity` | required | Event type |
| `--value` | required | Integer in the currency's smallest unit, 0 or more. `1000` is USD 10.00, not USD 1000 |
| `--ts` | required | Unix seconds or ISO 8601 with timezone, not later than the chain's block time |
| `--currency` | `USD` for revenue, empty for activity | 3 to 10 uppercase letters or digits, for example `HKD`. Must stay empty for activity |
| `--trust self\|onchain\|hardware` | `self` | Trust level |
| `--source-chain same\|peaq\|base` | `same` | Source chain |
| `--source-tx` | none | 32-byte transaction hash. Required with `--trust onchain` |
| `--raw-data` | none | File; its hash is stored as the data hash |
| `--metadata` | none | File; its bytes go on chain. At most 4096 bytes on peaq, 256 on Solana |
| `--json` | off | One JSON object. Never consent |
| `--dry-run`, `--yes`, `--resume` | off | Solana-homed machines only |

| `error_code` | Exit |
|------|------|
| `SUBSCRIPTION_NOT_ELIGIBLE`, `METADATA_TOO_LARGE`, `INVALID_CURRENCY_SHAPE`, `FUTURE_TIMESTAMP` | `1` |
| `NOT_OWNER_OR_CONTROLLER`, `MACHINE_NOT_FOUND`, `MACHINE_HOMED_ELSEWHERE` | `2` |

<a id="solana-events"></a>

### Events for a Solana-homed machine

Run it in the machine's onboarding directory, with the `[solana,ows]` extras and `PEAQOS_SVM_RPC_URL`. The OWS wallet with the machine's Solana owner or controller key signs and pays. The first event of a machine costs about 0.003 SOL (rent), later ones only the network fee.

```bash
PEAQOS_OWS_WALLET=<owner-wallet> peaqos qualify event --machine-id <decimal-id> \
  --type activity --value 1 --ts "$(date +%s)" --dry-run     # drop --dry-run to send; it shows the preview and asks
```

`PENDING` (exit `2`), or exit `1` naming an unresolved attempt, means that an event may still land. Do not send it again. Run `peaqos qualify event --resume <submission-id>` in the same directory; it only reads:

- `confirmed`: the event landed.
- `expired_unlanded`: nothing landed, sending again is safe.
- `unresolved`: run it again later.

## `peaqos qualify mcr` and `peaqos show`

```bash
peaqos qualify mcr did:peaq:<decimal-id> --json
peaqos show machine did:peaq:<decimal-id> --json
peaqos show operator machines did:peaq:0x<operator-address> --json
```

All three read the MCR of the selected deployment over HTTP (`https://mcr.peaq.xyz` on `peaq-mainnet`) and need no signer. They do not read the chain; `peaqos machine status` does. A machine DID holds the decimal machine ID, an operator DID an address. The wrong form exits `1`. `agung-dev` and `agung-qa` have no MCR: exit `3` with `CONFIG_ERROR`. A failed query exits `2`, for example with `NOT_FOUND` or `SERVICE_UNAVAILABLE`.

`qualify mcr` prints rating, score, bond status, event counts, revenue trend and `FX Degraded`. When `rating_unavailable` is present, the score is only a floor and the event count can read `0`: report the reason, not a low rating. `show operator machines` lists peaqID, machine ID, MCR score and rating.

## `peaqos wallet`

Encrypted OWS (Open Wallet Standard) wallets in `~/.ows/`. Needs `pip install 'peaq-os-cli[ows]'`; without it every wallet command exits `3`. The vault passphrase is prompted or read from `OWS_PASSPHRASE`.

```bash
peaqos wallet create my-operator                # --words 24 for a longer phrase
peaqos wallet import my-operator --mnemonic     # prompts for the phrase; --index N for another derivation
peaqos wallet import my-operator --private-key-file ./key.txt
peaqos wallet list
peaqos wallet show my-operator                  # address on every chain
peaqos wallet use my-operator                   # writes PEAQOS_OWS_WALLET to .env
peaqos wallet export my-operator                # prints the recovery phrase, asks first
peaqos wallet delete my-operator                # asks first
```

**`create` does not show the recovery phrase.** Back it up right after with `wallet export`, in the user's own terminal and never in chat. Without that phrase a deleted wallet or a lost passphrase cannot be recovered. `create`, `import`, `list` and `show` take `--json`.

---

## `peaqos stream`

A machine's data is chunked, encrypted per chunk (XChaCha20-Poly1305), and signed as a chain (Ed25519); buyers get the chunk keys re-wrapped to their X25519 public key. The crypto commands (`publish`, `grant`, `consume` in local mode) need no wallet and write nothing on-chain: their only network I/O is `publish --input <url>` downloads and the optional `publish --s3` upload. The paid-flow commands (`distribute`, `pay`, `payproof`) talk to HTTP endpoints and chains.

**Key files:** **private** keys are passed as **file paths**, never inline: 64 hex chars (optional `0x` prefix), one per line, `chmod 600`. X25519 **public** keys are shared openly and passed inline as flags (`--owner-public-key`, `--buyer-public-key`, …).

### `peaqos stream publish`

Seller: chunk, encrypt, and sign a data file into an output directory. Writes `chunk-<i>.json` (envelope) + `chunk-<i>.bin` (ciphertext) per chunk plus a `manifest.json` (`peaq.stream.chunks.v1`).

```bash
peaqos stream publish \
  --input ./telemetry.bin \
  --output-dir ./out \
  --owner-public-key 0x<64hex> \
  --operator-public-key 0x<64hex> \
  --machine-public-key 0x<64hex> \
  --signing-key-file ./machine-ed25519.key \
  --machine-did <machine-did> \
  --machine-key-id "<machine-did>#keys-1"   # did:peaq:<decimal machine id>
```

**Required:** `--input` (file path or http(s) URL), `--output-dir`, the three X25519 recipient public keys (owner/operator/machine), `--signing-key-file` (Ed25519 private key file), `--machine-did`, `--machine-key-id`.

**Optional:** `--chunk-size` (bytes, default `262144`), `--json`, and S3 upload: `--s3 s3://bucket/prefix/`, `--s3-region`, `--s3-endpoint` (MinIO/R2). S3 needs `pip install "peaq-os-cli[s3]"` plus `PEAQOS_S3_ACCESS_KEY_ID` / `PEAQOS_S3_SECRET_ACCESS_KEY` (or the boto3 chain). AWS charges for storage and requests, also for a testnet machine.

**Exit codes:** 0 success · 1 validation (bad key hex, missing input) · 2 URL download or S3 upload failure

### `peaqos stream grant`

Seller: re-wrap the chunk keys for one buyer: fully offline, a local re-key, not an on-chain grant. Writes `peaq.stream.buyer-access.v1` files.

```bash
peaqos stream grant \
  --chunk-dir ./out \
  --buyer-public-key 0x<64hex> \
  --buyer-id did:peaq:0x<buyer> \
  --owner-private-key-file ./owner-x25519.key \
  --output-dir ./buyer-access
```

**Optional:** `--max-file-size` (bytes per access file, default `512000`), `--json`.

**Exit codes:** 0 success · 1 validation · 2 key-commitment mismatch (**wrong owner key**: the most common failure)

### `peaqos stream consume`

Buyer: verify, decrypt, and reassemble purchased data. Two input modes:

```bash
# Local mode: offline
peaqos stream consume \
  --chunk-dir ./out --access-dir ./buyer-access --data-dir ./out \
  --buyer-private-key-file ./buyer-x25519.key \
  --buyer-id did:peaq:0x<buyer> \
  --output ./recovered.bin

# Remote mode: fetch a self-contained release bundle
peaqos stream consume \
  --download-url "https://bundles.example.com/releases/ord-001/" \
  --buyer-private-key-file ./buyer-x25519.key \
  --buyer-id did:peaq:0x<buyer> \
  --output ./recovered.bin
```

- `--download-url` is **mutually exclusive** with `--chunk-dir`/`--access-dir`/`--data-dir`. The URL must serve a **self-contained release package**: chunk envelopes + `.bin` blobs + access files: as a `manifest.json` file listing or a ZIP archive.
- ⚠️ `--download-url` does **not** accept the pre-signed URL printed by `peaqos stream distribute`: that URL delivers only the first buyer-access file. A full distribute→consume roundtrip needs a self-hosted bundle.
- Optional: `--work-dir` / `--keep-files` (remote mode), `--skip-verify` (debugging only), `--json`.

**Exit codes:** 0 success · 1 validation (missing dirs, `--download-url` combined with a dir flag) · 2 decryption/integrity/download failure. Error messages are specific: `access not granted for this buyer private key` = wrong buyer key; `No buyer access for chunk N` = `--buyer-id` doesn't match the access files.

### `peaqos stream distribute`

Seller: wait for a buyer's payment confirmation, then auto-generate access files (same re-key as `grant`) and deliver them to S3 (AWS charges for it, also for a testnet machine), returning a pre-signed download URL (for the first access file). Polls `--confirmation-url` every `--poll-interval`s (default 30) until confirmed or `--timeout`s (default 3600). The endpoint must return JSON with `status` (`confirmed`), the matching `order_id`, a non-empty `tx_hash`, `buyer_id` and `buyer_public_key_hex`; a response with a non-confirmed `status` or a mismatched `order_id` is retried until the timeout, a confirmed response missing `tx_hash`, `buyer_id` or `buyer_public_key_hex` stops `distribute` at once with exit 1.

```bash
peaqos stream distribute \
  --chunk-dir ./out \
  --owner-private-key-file ./owner-x25519.key \
  --confirmation-url https://api.example.com/orders/ord-001/status \
  --order-id ord-001 \
  --delivery s3 \
  --s3 s3://my-bucket/distributes/
```

**Required:** `--chunk-dir`, `--owner-private-key-file`, `--confirmation-url`, `--order-id`, `--delivery` (**only `s3`**: the SDK's P2P delivery channel has no CLI flag), `--s3`.

**Optional:** `--poll-interval`, `--timeout`, `--s3-region`, `--s3-endpoint`, `--presign-expiry` (default 3600), `--max-file-size`, `--json`.

**Exit codes:** 0 success · 1 validation or wrong owner key · 2 confirmation timeout or S3 failure · 3 `boto3` missing (`pip install "peaq-os-cli[s3]"`)

### `peaqos stream pay`

**Spends real money.** It asks for no confirmation. On `peaq` it pays through `PEAQOS_RPC_URL`, on `base` and `solana` through `--rpc-url`. `peaqos whoami` does not protect these payments: never run it for a testnet user.

Buyer: transfer tokens on-chain to the seller: native or ERC-20/SPL on `peaq`, `base`, or `solana`: and optionally submit the tx hash as proof in the same run. Without `--confirmation-url`, only the transfer runs and the CLI prints the matching `payproof` command. `submitted` means sent, not confirmed. The tx hash prints before the proof step; with `--json` it comes at the end. A proof counts only when `accepted` is true, also on exit `0`.

**After an error the money may still have left.** Check the paying wallet on the chain's explorer. If a transfer is there, submit its hash with `payproof`. A missing one can still arrive: do not pay again until it is certain that the first can no longer go through.

```bash
peaqos stream pay \
  --seller-address 0x<seller> \
  --amount 1.0 \
  --chain base \
  --order-id order-002 \
  --rpc-url https://mainnet.base.org \
  --token-address 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 \
  --confirmation-url https://api.example.com/payments/proof
```

**Required:** `--seller-address` (EVM `0x…` or Solana base58), `--amount` (human-readable), `--chain`, `--order-id`.

**Optional:** `--confirmation-url`, `--token-address` (omit for native token), `--token-decimals`, `--rpc-url` (**required** for `base` and `solana`), `--private-key-file` (falls back to `PEAQOS_PRIVATE_KEY`), `--json`.

Solana needs `pip install 'peaq-os-cli[solana,ows]'` and signs with the active OWS wallet's Solana account (`PEAQOS_OWS_WALLET`, `OWS_PASSPHRASE` when non-interactive); `--private-key-file` and `PEAQOS_PRIVATE_KEY` cover EVM chains only.

**Exit codes:** 0 success · 1 validation/signing (never leaks key material) · 2 insufficient balance, revert, or proof HTTP failure · 3 config

### `peaqos stream payproof`

Buyer: submit proof for a transfer done outside `stream pay`, or retry a failed proof step.

```bash
peaqos stream payproof \
  --tx-hash 0x<hash> --order-id order-001 \
  --confirmation-url https://api.example.com/payments/proof \
  --chain peaq --payer-address 0x<payer> --payee-address 0x<seller> \
  --amount 10.5
```

**Required:** `--tx-hash`, `--order-id`, `--confirmation-url`, `--chain`, `--payer-address`, `--payee-address`, `--amount` (must match the transfer). **Optional:** `--token`, `--token-address`, `--json`.

---

## `peaqos scale`

**Scale is paused: Machine Markets is not open to new partners yet.** The commands use the production Machine Market, and orders spend real money on the chain they name. `peaqos whoami` does not protect these payments: never run them for a testnet user.

All commands need `PEAQOS_ORCHESTRATION_URL`. `PEAQOS_ORCH_API_KEY` is only needed when the Market answers `AUTH_REQUIRED`. Only an active, bonded machine homed on peaq or Solana is accepted; others get `MACHINE_NOT_ACTIVATED`.

| Command | Auth |
|---------|------|
| `scale machine onboard`, `machine list`, `machine status`, `order list`, `order status` | Platform (API key if set) |
| `scale search`, `scale service list`, `service show`, `service execute`, `scale order <service-id>`, `order execute`, `order received`, `order dispute`, `scale iot ...` | Pairing token: `--pairing-token-file` |

Exit codes for all of them: `0` success or a declined question, `1` bad input, `2` API, proof or payment error, `3` missing `PEAQOS_ORCHESTRATION_URL`.

### `peaqos scale machine onboard`

Registers a machine in the Market. The machine must be activated first. It returns the Market machine ID (`mach_...`), which all other `scale` commands use.

| Flag | Required | Purpose |
|------|----------|---------|
| `--identity-ref` | yes | `did:peaq:<decimal machine id>` or `peaqos:machine:<decimal machine id>` |
| `--display-name`, `--owner-id` | yes | Name and operator identifier |
| `--machine-type`, `--runtime-profile` | yes | For example `edge-node` and `linux-docker` |
| `--capabilities`, `--skill-keys`, `--labels` | no | Comma-separated; labels as `key=value` |
| `--identity-key-file` | no | DID controller key: `0x` + 64 hex for a machine on peaq, a `solana-keygen` JSON keypair for one on Solana |
| `--skip-activate` | no | Register as a draft |
| `--yes`, `--json` | no | Skip the question; JSON output |

The CLI signs the identity challenge with `--identity-key-file`, else with the active OWS wallet, else it asks for a pasted signature (EIP-191 for peaq, base58 Ed25519 for Solana). `PEAQOS_PRIVATE_KEY` does **not** sign it.

```bash
peaqos scale machine list
peaqos scale machine status mach_<id>
```

### `peaqos scale agent pair` and `agent refresh`

Pairs an AI agent with a machine. The **pairing token is shown once** and lasts one hour by default. `agent refresh <pairing-id>` issues a new one for the same pairing; its limits stay.

| Flag | Required | Purpose |
|------|----------|---------|
| `--machine-id` | yes | `mach_...` |
| `--agent-address` | yes | EVM or Solana address; it decides the signature type |
| `--agent-provider`, `--agent-role` | yes | For example `teneo` and `machine-market-buyer` |
| `--agent-did` | no | Pass the same value on refresh, or the Market refuses the proof |
| `--agent-key-file` | no | Agent key: `0x` + 64 hex, or a `solana-keygen` JSON keypair |
| `--agent-wallet` | no | OWS wallet of a **Solana** agent. `--json` needs this or `--agent-key-file` |
| `--per-tx-limit`, `--daily-limit`, `--currency` | no | Spending limits (`pair` only) |
| `--allowed-skills`, `--denied-skills`, `--allowed-service-ids`, `--denied-service-ids`, `--description` | no | Restrictions and a note (`pair` only) |

### `peaqos scale search`

Needs `--machine-id`, `--service-type` and `--pairing-token-file`. Also pass `--agent-pairing-id`: without it the Market takes the machine's first active pairing and refuses the token of another one.

Optional: `--operation`, `--capabilities`, `--region`, `--max-results`, `--budget-amount`, `--budget-max`, `--budget-currency`, `--native-only`, `--allow-handoff`, `--provider-credentials <json file>`, `--json`. `--service-type` takes a fixed list; `peaqos scale search --help` prints it. In `--json` output the search ID is `.id` and the quote IDs are `.quotes[].id`.

### `peaqos scale order <service-id>`

Places an order and pays for it. **Follow [GUIDE.md, step 4](../GUIDE.md#place-an-order) before every order**: it says how to find the price, cap it and read the payment type. In short:

- The CLI's question does not show the amount. `--json` and `--yes` skip even that question and pay at once.
- Always pass the approved amount as `--budget-amount` with `--budget-currency`. The provider can charge more than the quote, so also keep the pairing's limits low. Only oneM2M orders go without both flags.
- The order exists before the CLI asks. After a no, an error or a stop, check `scale order status` before you order again.
- Never pay before the order, and never pass `--payment-tx-hash`, `--payment-chain`, `--payment-token` or `--skip-payment`. Every run creates a new order, and an earlier payment does not count.

Flags: `--machine-id`, `--agent-pairing-id`, `--pairing-token-file`, `--search-id`, `--quote-id`, `--operation`, `--input <json file>`, `--budget-amount`, `--budget-currency`. `PEAQOS_ORDER_STEP_DELAY_SEC` pauses between the steps.

### Other `scale order` commands

```bash
peaqos scale order status <order-id>
peaqos scale order list --machine-id mach_<id> --limit 10      # --cursor for the next page
peaqos scale order received <order-id> --pairing-token-file ./pairing.token
peaqos scale order dispute <order-id> --reason "<reason>" --pairing-token-file ./pairing.token   # --evidence <json file>
```

`received` confirms the delivery. The order becomes `confirmed` and a held payment `release_pending`; the command itself moves no money. `dispute` freezes the payment. After `confirmed` a dispute is no longer possible. An x402 order is confirmed automatically.

`scale service list`, `service show`, `service execute`, `scale order execute` and `scale iot ...` cover the service catalogue and oneM2M devices. Read their `--help`. `order execute` triggers a real device action, such as opening a door: show the user the device and the action and ask first. `--json` and `--yes` skip the CLI's own question, also for `scale iot subscription delete`.

---

## `peaqos monetize`

A machine's monetization decision in the MCR. Mainnet only: `agung-dev` and `agung-qa` have no MCR and exit `3` with `CONFIG_ERROR`.

```bash
peaqos monetize status <decimal-id> --json
peaqos monetize opt-in <decimal-id>
peaqos monetize opt-out <decimal-id>
```

The key is a decimal machine ID or `did:peaq:<decimal machine id>`. `status` is a public read. The two writes are signed off-chain decisions, ask first and accept `--yes`. The CLI signs with the active OWS wallet, or with `PEAQOS_PRIVATE_KEY` when no wallet is selected, and the signer must be the machine's current **owner or DID controller**. For a Solana-homed machine only the OWS wallet of the current owner can sign.

The state starts at `PENDING`. After a timeout the decision may already be stored: read `status` first.

| Situation | Exit |
| :-- | :-- |
| Invalid key or option; declined prompt; write without a terminal and without `--yes` | `1` |
| `UNAUTHORIZED_SIGNER`, `MACHINE_NOT_BONDED`, `MACHINE_DEACTIVATED`; network, timeout or API rejection | `2` |
| Unknown or retired `PEAQOS_DEPLOYMENT_ID`; `MONETIZATION_API_INCOMPATIBLE` | `3` |

### `peaqos monetize provision`

**Only the user runs these commands, in their own terminal, after reading the plan. An agent never runs them.** For an opted-in machine, `peaqos monetize provision run <provider> --machine <decimal-id>` sets up a provider; `preflight` and `verify` check it and also run commands from the provider's plan. They need `PEAQOS_MANIFEST_REPO_URL` (or `--manifest-repo`) from the peaq team and `PEAQOS_MACHINE_WALLET_ADDRESS`, the machine's payout address. **Clear that address before you change machines**, or the next machine gets the wrong payout address. Read `peaqos monetize provision --help` first.

---

## `peaqos verify`

Experimental: the command names are stable for v1 beta, the output may still change. Reads a machine's Verify record and builds local chip preflight artifacts. Nothing here writes a Verify record.

```text
peaqos verify status MACHINE_ID [--json]
peaqos verify chip prepare --context FILE --certificate FILE --out FILE [--json]
peaqos verify chip controller-request --context FILE --certificate FILE --chip-signature FILE --out FILE [--json]
peaqos verify chip finalize --context FILE --certificate FILE --chip-signature FILE --controller-signature FILE --out FILE [--json]
```

### `peaqos verify status`

```bash
export PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz
peaqos verify status 123
peaqos verify status 123 --json
peaqos --verify-api-url https://mcr.peaq.xyz verify status 123
```

One read of `GET /v1/verify/machines/{machineId}` through the SDK read client. The CLI does not retry. It needs only the origin: no wallet, key, RPC or `PEAQOS_DEPLOYMENT_ID`. The origin comes from the root `--verify-api-url` (which wins even when empty), then `PEAQOS_VERIFY_API_URL` from the shell or `.env`. There is no default. `MACHINE_ID` is a canonical decimal in `1..2^256-1` with no leading zeros; a DID or an address exits `1`.

Human output: `Verification for machine <id>`, then `Machine DID`, `Home Chain` (`peaq (EVM)`, `Agung testnet (EVM)`, `EVM chain <id>` for an unnamed EVM chain, or `Solana`; the CLI has labels for all four, but this release covers peaq mainnet Verify only, and it returns `peaq (EVM)` machines only), `DID Controller`, `Operator Address` (both truncated on a terminal), `KYB`, `Chip` and `Source: Verify API`.

`--json` prints one object with full identifiers:

```json
{
  "machineId": "123",
  "machineDid": "did:peaq:123",
  "homeChain": { "kind": "evm", "chainId": "3338" },
  "didController": { "kind": "evm", "address": "0x..." },
  "operator": { "kind": "evm", "address": "0x..." },
  "verification": { "kyb": { "status": "unverified" }, "chip": { "status": "unverified" } }
}
```

`homeChain` is `{ "kind": "solana", "genesisHash": "..." }` for a Solana home in the schema, but peaq mainnet Verify does not serve Solana-homed reads (see exit `2`). Each status is `unverified`, `verified`, `expired`, `revoked` or `lapsed`, per topic, with no aggregate field. `lapsed` exists for `chip` only: the record exists, but the registry cannot confirm right now that the machine is homed on peaq, not relocating, and in an Active or Grace subscription.

| Exit | Message | When |
| :-- | :-- | :-- |
| `0` | record printed | Includes both topics `unverified` |
| `1` | `MACHINE_ID must be a canonical decimal integer in 1..2^256-1 (no leading zeros).` | Bad ID, DID or address |
| `2` | `Machine not found in the Verify service.` | API `404 MACHINE_NOT_FOUND`: no machine with that ID in the Verify service (expected for an agung testnet machine, because this release covers peaq mainnet Verify only); never means `unverified` |
| `2` | `Verify state is temporarily unavailable; retry later.` | API `503 VERIFY_READ_UNAVAILABLE` (always for a Solana-homed machine on mainnet; can be transient for a peaq-homed one) or `INTERNAL_ERROR` |
| `2` | `Verify API rate limit reached; retry later.` (plus `Retry after N seconds.` when the API sends 1 to 60) | API `429 RATE_LIMITED`. The read route allows 60 requests per minute per IP address; v1 sends no `Retry-After` |
| `2` | `Verify status request timed out; retry later.` / `Verify API could not be reached; check your connection and retry.` / `Verify status request was canceled; retry when ready.` | Transport failure or Ctrl-C |
| `2` | `Verify API returned an invalid response; do not treat it as verification state.` | Response failed the SDK's shape checks |
| `2` | `Verify status could not be read.` | Any other API error, for example `VERIFY_ROUTE_NOT_FOUND` from an origin without the Verify route |
| `3` | `Set PEAQOS_VERIFY_API_URL to a valid HTTPS origin.` | Origin missing, empty or not a valid HTTPS origin |
| `3` | `Install a peaq-os-sdk package with public Verify read support.` | Installed SDK lacks `peaq_os_sdk.verify` |

### `peaqos verify chip`

Three stateless stages: each re-reads its files and rebuilds the earlier stages, so nothing is cached or resumed. They never contact the chip, a wallet or the Verify API and hold no key. External signers produce the two signatures. Chip preflight is EVM-only and supports one profile: Infineon OPTIGA Trust M Express, leaf certificate under the CA306 chain.

| Stage | Reads | Writes (`--out`) | Then |
| :-- | :-- | :-- | :-- |
| `prepare` | `--context`, `--certificate` | `chip-prehash`: 32 bytes | Chip key `0xE0F0` signs it with ECDSA without hashing; do not hash it again |
| `controller-request` | adds `--chip-signature` | `controller-message` | The current DID controller signs it once as an EIP-191 personal message, no extra framing |
| `finalize` | adds `--controller-signature` | `evidence`: canonical `peaq.verify.chip-evidence/1` document | Hand it to the peaq contact who issued `context.json` |

| Flag | Content | Limit |
| :-- | :-- | :-- |
| `--context` | Challenge context JSON from peaq's onboarding service | UTF-8 without BOM, one object with exactly `chainId`, `didController`, `expiresAt`, `machineDid`, `machineId`, `nonce`, all strings; at most 4096 bytes. The raw challenge response also has `profile`, `protocol` and `verifier` and is rejected; strip them with `jq '{chainId, didController, expiresAt, machineDid, machineId, nonce}'` |
| `--certificate` | Raw DER leaf certificate read from chip object `0xE0E0` | At most 1300 bytes |
| `--chip-signature` | Chip's native signature from `0xE0F0`: `r` and `s` as two DER integers, no `SEQUENCE` header (`trustm_ecc_sign -o` output minus its first 2 bytes) | At most 80 bytes |
| `--controller-signature` | Controller's EIP-191 signature, raw bytes | Exactly 65 bytes, low-s, last byte 27 or 28 (`0x1b`/`0x1c`); 0/1 is rejected, not normalized, and fails `finalize` with exit 1 |
| `--out` | Artifact to create | Must not exist; created with mode `0600`, never overwritten, no `--force` |

Inputs must be regular files; symlinks, directories and FIFOs are refused. The challenge is valid for at most five minutes: every stage checks `now < expiresAt <= now + 300` (Unix seconds) against the local clock.

Human output: `Chip preflight artifact created.`, then `Stage`, `Artifact` (`chip-prehash`, `controller-message` or `evidence`), `Byte Length` and `Authority: local preflight only`. `finalize` adds `Protocol: peaq.verify.chip-proof/1`, `Profile: infineon-optiga-trust-m-express-ca306/1`, `Evidence Schema: peaq.verify.chip-evidence/1`, `Trust Bundle: infineon-optiga-trust-m-express-ca306-roots/1` and `Revocation Status: not_evaluated` (revocation was not checked locally; not a claim that the certificate is unrevoked). `--json` prints one object with `artifact`, `authority` (`local_preflight_only`), `byteLength` and `stage`, plus `evidenceSchema`, `profile`, `protocol`, `revocationStatus` and `trustBundle` on `finalize`. No artifact bytes, path, DID, address, evidence hash or chip ref is printed.

A successful `finalize` is local preflight, not a submission and not a verified machine. peaq's onboarding service submits the evidence, the Verify API revalidates it and consumes the challenge, and `chip` reads `verified` once peaq records the chip attestation; read the result with `peaqos verify status`. The chip challenge and evidence API routes take peaq's onboarding service token and are not for operators to call.

| Exit | When |
| :-- | :-- |
| `0` | Artifact written |
| `1` | Invalid input file, rejected certificate or signature, expired challenge, or `--out` cannot be created (`Chip <stage> failed because <reason>.`, see troubleshooting) |
| `2` | `Chip <stage> could not be completed.` (unexpected failure) or `Chip <stage> was canceled; retry when ready.` |
| `3` | `Install a peaq-os-sdk package with public Verify read support.` (SDK without the preflight functions) |

---

## Environment variables

Read from the shell or from `.env` in the working directory. An exported variable wins over `.env`.

| Variable | Needed for | Purpose |
|----------|----------|---------|
| `PEAQOS_DEPLOYMENT_ID` | Always set it | Selects peaq's contracts: `peaq-mainnet`, `agung-dev` or `agung-qa`. Unset means `peaq-mainnet`. Does not select the chain of a `stream pay` or `scale order` payment |
| `PEAQOS_NETWORK` | `init` defaults, Gas Station | `mainnet` or `testnet`. Does not select the contracts |
| `PEAQOS_RPC_URL` | Chain commands | peaq RPC endpoint |
| `PEAQOS_PRIVATE_KEY` | Writes without an OWS wallet | `0x`-prefixed hex key |
| `PEAQOS_OWS_WALLET` | Writes with an OWS wallet | Wallet name, instead of the raw key |
| `OWS_PASSPHRASE` | Optional | Vault passphrase; prompted when absent |
| `PEAQOS_GAS_STATION_URL` | Optional | `https://depinstation.peaq.xyz` on mainnet; not needed with `--skip-funding` |
| `PEAQOS_SVM_RPC_URL` | Solana | Solana RPC endpoint |
| `PEAQOS_SVM_NETWORK` | Optional | Must match the deployment when set: `mainnet-beta` on mainnet |
| `PEAQOS_VERIFY_API_URL` | `verify status` | `https://mcr.peaq.xyz`; no default |
| `PEAQOS_ORCHESTRATION_URL` | Scale | `https://orchestration.peaq.xyz` |
| `PEAQOS_ORCH_API_KEY` | Optional, Scale | Platform API key. The Python SDK reads the same key as `PEAQOS_API_KEY` |
| `PEAQOS_ORDER_STEP_DELAY_SEC` | Optional, Scale | Seconds between the `scale order` steps |
| `PEAQOS_S3_ACCESS_KEY_ID`, `PEAQOS_S3_SECRET_ACCESS_KEY` | Stream with S3 | Credentials; the usual boto3 sources work too |
| `PEAQOS_S3_REGION`, `PEAQOS_S3_ENDPOINT` | Optional | Defaults for `--s3-region` and `--s3-endpoint` |
| `PEAQOS_TELEMETRY` | Optional | `0` turns off the anonymous usage data (`DO_NOT_TRACK=1` too) |

---

## Exit codes

| Code | Meaning | Common causes |
|------|---------|---------------|
| 0 | Success | |
| 1 | User or validation error | Bad flag values, invalid DID, declined prompt |
| 2 | Network, RPC or on-chain error | Connection failure, revert, open transaction, API 404 or 503. Also an unknown option |
| 3 | Configuration error | Missing setting, wrong deployment, missing extra |
| 4 | `DEPLOYMENT_GENERATION_UNSUPPORTED` | The selected deployment does not have this operation |
