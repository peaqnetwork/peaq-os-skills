# Troubleshooting

Symptom → cause → fix, by phase. For CLI 0.1.5 or newer. An older CLI reads other settings and lacks commands: check `peaqos --version` first and run `pip install -U peaq-os-cli`, but not while a Solana onboarding or a transaction is still open.

Exit codes: 1 = input, 2 = network, chain or API, 3 = configuration.

---

## Phase: Init / Config (exit 3)

**Symptom:** `Missing required env var: PEAQOS_PRIVATE_KEY` (or any required var)
**Cause:** `.env` not found, not in working directory, or variable missing from it.
**Fix:** Run `peaqos init` to regenerate `.env`, or `export PEAQOS_PRIVATE_KEY=0x...` in shell.

**Symptom:** `Error: invalid private key` / exit 3
**Cause:** `PEAQOS_PRIVATE_KEY` value is wrong length, not hex, or missing `0x` prefix.
**Fix:** Verify the key is exactly 64 hex characters with `0x` prefix (66 chars total).
Generate fresh: `peaqos init` → choose "generate".

**Symptom:** `peaqos whoami` shows deployment `peaq-mainnet` but you expect testnet, or wrong contract addresses
**Cause:** `PEAQOS_DEPLOYMENT_ID` is missing from `.env`, so the CLI uses `peaq-mainnet`, or an exported variable overrides the file. `PEAQOS_NETWORK=testnet`, `TOKENOMICS_DEPLOYMENT_ID` and the `*_ADDRESS` variables do not select the contracts.
**Fix:** Stop before any other chain command. Run `unset PEAQOS_DEPLOYMENT_ID PEAQOS_NETWORK PEAQOS_RPC_URL`. Set `PEAQOS_DEPLOYMENT_ID=agung-dev` in `.env`, or rerun `peaqos init --network testnet --deployment-id agung-dev`, then `whoami` again.

**Symptom:** `peaqos whoami` shows `Address: not configured` although a key is set
**Cause:** `.env` has a raw key and a Solana RPC. In that case the CLI does not load the key for `whoami`.
**Fix:** Nothing is broken. `PEAQOS_SVM_RPC_URL= PEAQOS_SVM_NETWORK= peaqos whoami` shows the address.

**Symptom:** `peaqos whoami` shows `Chain ID: 3338` but you expect testnet
**Cause:** `PEAQOS_RPC_URL` points at a mainnet endpoint; `PEAQOS_NETWORK` is only a label, the chain ID comes from the RPC.
**Fix:** Run `unset PEAQOS_DEPLOYMENT_ID PEAQOS_NETWORK PEAQOS_RPC_URL`, because exported values win over the file. Set the agung RPC and `PEAQOS_DEPLOYMENT_ID=agung-dev` in `.env` (or rerun `peaqos init --network testnet --deployment-id agung-dev`), then `whoami` again.

**Symptom:** `open-wallet-standard is not installed` or similar (exit 3)
**Cause:** OWS wallet support not installed.
**Fix:** `pip install 'peaq-os-cli[ows]'`, then retry.

**Symptom:** `Wallet '<name>' not found in vault` (exit 3)
**Cause:** Wallet name doesn't exist in `~/.ows/`, or the wrong vault passphrase was entered.
**Fix:** Run `peaqos wallet list` to see available wallets. Verify the name and passphrase are correct.

**Symptom:** Commands using `PEAQOS_OWS_WALLET` succeed but prompt for passphrase on every call
**Cause:** `OWS_PASSPHRASE` is not set in the environment.
**Fix:** Add `export OWS_PASSPHRASE="your-passphrase"` to your shell profile, or set it in `.env`. Note: storing the passphrase in `.env` reduces the security benefit of OWS: prefer exporting it in your shell session.

---

## Phase: Funding / Balance

**Symptom:** `peaqos activate` reports too little PEAQ
**Cause (testnet):** Wallet not yet funded. Gas station is not available on agung testnet.
**Fix:** Fund via web faucet: https://docs.peaq.xyz/peaqchain/build/getting-started/get-test-tokens
Then re-run the preview with `--skip-funding --dry-run`. Activation is not possible on the agung testnet with the current release.

**Cause (mainnet):** The paying wallet has no PEAQ. In self-owned mode that is the configured signer shown by `peaqos whoami`; in machine-owned mode (`--for` + `--machine-key`) it is the machine wallet, and funding the operator does nothing for the activation.
**Fix:** Transfer PEAQ to the wallet that pays: the `INSUFFICIENT_PEAQ` message names the amount short. Gas Station (`https://depinstation.peaq.xyz`) can fund a fresh machine wallet with gas after 2FA.

**Symptom:** 2FA enrollment fails / QR code doesn't appear
**Cause:** Gas station unreachable, or `PEAQOS_GAS_STATION_URL` is blank.
**Fix (testnet):** Don't use gas station on agung. Fund via faucet and preview with `--skip-funding --dry-run`.
**Fix (mainnet):** Confirm `PEAQOS_GAS_STATION_URL=https://depinstation.peaq.xyz` in `.env`.

**Symptom:** TOTP code rejected (`INVALID_2FA`)
**Cause:** The code was wrong or entered after the 30-second TOTP window.
**Fix:** The CLI exits on `INVALID_2FA`; rerun the command and enter the next code immediately. Only the expired codes (`TOTP_EXPIRED`, `TWO_FA_EXPIRED`, `2FA_EXPIRED`) get an automatic re-prompt.

---

## Phase: Activation and machine management

Read exit status and `error_code` together. Exit 0 is success or preview; 1 is user/input, 2 network/chain, 3 config. Input/flag errors before validation completes can be plain errors with no JSON report. `--json` never grants consent.

| Code / symptom | Exit | Action |
|---------------|------|--------|
| `INVALID_INPUT`, `INVALID_TIER` | 1 | Check canonical decimal IDs, required flags, matching machine key/address and DID schema. EVM tiers are entry/basic/pro. |
| `CANCELLED_BEFORE_SUBMIT` | 1 | Stopped or declined before anything was sent. Ask the user before you go on. |
| `ORACLE_UNPRICED` | 2 | Contracts are reachable but have no committed PEAQ price. Wait for the oracle; do not invent a bond amount. |
| `INSUFFICIENT_PEAQ` | 2 | Fund the actual payer for the net bond plus gas. In machine-owned mode this is the machine wallet. A `--dry-run` with too little PEAQ still exits 0 and names the shortfall. |
| `--payment usdt` fails | 2 or 3 | USDT is not configured on peaq mainnet. Pay in PEAQ. |
| `QUOTE_MOVED` | 2 | Preview again and show the user the changed quote and ask again. |
| `TX_REVERTED`, `EVENT_MISMATCH`, `ALREADY_ACTIVATED_RACE` | 2 | Inspect receipt and chain state with `machine status`; retain journal evidence before any retry. |
| `PENDING` | 2 | The transaction may still mine. Rerun the same command in the same directory without `--yes` to check it, never resubmit or delete the journal. An unreceipted hash blocks resubmission regardless of age. |
| `DEPLOYMENT_UNKNOWN` | 3 | Use `agung-dev` or `agung-qa` for testnet, `peaq-mainnet` for mainnet. |
| `DEPLOYMENT_RETIRED` | 3 | The testnet record was replaced. Use `agung-dev` or `agung-qa`. |
| `CHAIN_MISMATCH` | 3 | RPC and `PEAQOS_DEPLOYMENT_ID` name different networks. Ask which network the user wants. For testnet set `PEAQOS_DEPLOYMENT_ID=agung-dev`; never switch the RPC to mainnet to clear this error. |
| `activate` or `subscription renew` reverts on `agung-dev` / `agung-qa` | 2 | Expected, even after a successful preview. Activation is not possible on the agung testnet with the current release. Stop; do not retry and do not move to mainnet. |
| `ADDRESSES_UNSET` | 3 | The network is supported but required contracts are not deployed there. Use a supported deployment. |
| `PEER_MISMATCH` | 3 | The deployment's contracts do not match the record in the SDK. Run `pip install -U peaq-os-cli`, then try again. |
| `PEER_UNSET` | 3 | The protocol is being upgraded or is set up wrongly. Nothing was submitted. Retry later. |
| `RPC_RATE_LIMITED` | 2 | The RPC endpoint limits requests. Wait, or use your own endpoint in `PEAQOS_RPC_URL`. |
| `RPC_FAILED` | 2 | A read failed. If the message says the transaction already mined, do **not** submit again: check `PEAQOS_RPC_URL`, then run `peaqos machine status`. |
| `APPROVAL_FAILED` | 2 | The token approval before the write failed. Read the reported transactions, then preview again. |
| `NOT_ECONOMIC_AUTHORITY` | 3 | This deployment cannot activate or fund a subscription. For a mainnet user set `PEAQOS_DEPLOYMENT_ID=peaq-mainnet`; for a testnet user stop. Changing the RPC does not help. |
| `RENEWAL_TIER_UNSUPPORTED` | 3 | `subscription renew` was called with `--tier`. Leave it out: a renewal keeps the stored tier. |
| `SAFE_TRANSFER_UNSUPPORTED` | 1 | `machine transfer` was called with `--unsafe` or `--data-hex`. Leave both out. |
| `MACHINE_ID_MISMATCH` | 1 | `--machine-type` or `--credential-subject-hex` changed between preview and submission. Use the original values. |
| `TECHNICALLY_PAUSED` | 2 | A protocol technical pause (global or for this machine) blocks activation and renewal; on a Solana onboarding it means the suite's upgrade lock is set, either as a refusal before signing or on a transaction that landed and failed (check `phases[]` and the references before saying nothing was spent); rerun once `--dry-run` shows the lock released. Read the reported transactions before you say that nothing was spent: a renewal can stop here after its approval, with that gas spent. Wait for the pause to clear, then preview again. |
Machine writes reconcile the recorded action before previewing or submitting. Do not treat uncertain receipts as permission for a replacement. EVM activation is one atomic transaction; confirm it with `peaqos machine status <decimal-id> --json`.

---

## Phase: Event Submission (exit 1 or 2)

**Symptom:** Exit 1: `--source-tx is required when --trust is 'onchain'`
**Cause:** `--trust onchain` used without providing `--source-tx`.
**Fix:** Add `--source-tx 0x<64-hex-chars>` pointing to the source chain transaction.

**Symptom:** Exit 1: `--value must be greater than or equal to 0`
**Cause:** Negative value passed.
**Fix:** `--value` must be a non-negative integer in ISO 4217 subunits.

**Symptom:** Exit 1: `--ts` parse error
**Cause:** Timestamp format not recognized.
**Fix:** Use Unix seconds (digits only) or ISO 8601 with explicit timezone: `2026-04-22T12:00:00Z`.

**Symptom:** a code from the table

| `error_code` | Exit | Action |
|------|------|--------|
| `FUTURE_TIMESTAMP` | 1 | `--ts` is later than the chain's block time. Use a time at or before now; check the computer's clock. |
| `INVALID_CURRENCY_SHAPE` | 1 | Use 3 to 10 uppercase letters or digits. For `activity` leave `--currency` out. |
| `METADATA_TOO_LARGE` | 1 | At most 4096 bytes on peaq, 256 bytes for a Solana-homed machine. |
| `SUBSCRIPTION_NOT_ELIGIBLE` | 1 | The subscription is not Active or in Grace. Check `peaqos machine status <decimal-id> --json`. On peaq: offer a renewal, show the maximum price and ask first. For a Solana-homed machine an active peaq subscription may still be on its way to Solana: wait and retry, or resume an unfinished onboarding (Phase 11). |
| `NOT_OWNER_OR_CONTROLLER` | 2 | The signer must be the machine's owner or DID controller. Select that wallet. |
| `MACHINE_NOT_FOUND`, `MACHINE_HOMED_ELSEWHERE` | 2 | First check the ID for a typing error. Then check the deployment in `peaqos whoami`. A Solana-homed machine also needs `PEAQOS_SVM_RPC_URL`. |
| `ADDRESSES_UNSET` | 3 | The selected deployment has no event contract. Check `PEAQOS_DEPLOYMENT_ID`. |
| `PENDING`, or an unresolved attempt | 2 or 1 | Solana-homed machine: the event may still land. Do not send it again. Run `peaqos qualify event --resume <submission-id>` in the same directory until it says `confirmed` or `expired_unlanded`. |

A failed event does not mean that the activation failed.

---

## Phase: MCR Query

| Symptom | Exit | Action |
|---------|------|--------|
| Machine DID rejected | 1 | Use `did:peaq:<decimal machine id>`. `show operator machines` takes `did:peaq:0x<address>`. |
| `CONFIG_ERROR` on `agung-dev` or `agung-qa` | 3 | Agung has no paired MCR, so `qualify mcr`, `show` and `monetize status` cannot run there and no config change fixes it; do not switch a testnet user to mainnet for it. Use `machine status <decimal-id> --json` for chain state; MCR reads run on `peaq-mainnet`. |
| `SERVICE_UNAVAILABLE` | 2 | MCR or its operator index is unavailable or syncing. Retry later. `show machine` also reads MCR; use `machine status <decimal-id> --json` for independent chain state. |
| Machine not found | 2 | Confirm ID and deployment, then inspect chain state. An indexer delay is possible but is not proof of a successful activation. |
| Score is 0 or Provisioned | 0 | Normal for a new machine: a rating needs enough events over a sustained time. With `rating_unavailable` in the output the service could not rate the machine; report that reason. Do not promise a score or an exact delay. |

`FX Degraded: yes` means the rating used degraded FX data. It is not a transaction failure.

---

## Phase: Solana onboarding

A refusal before signing says so (`Nothing was signed`). For anything that stopped mid-run, the first move is the same: run the printed `resume_command` in the same directory, with the same inputs and `peaqos.log`. It has no `--yes`, pays no confirmed step twice and asks before the next step that pays. "Rerun" below means this.

| Observation | Action |
|-------------|--------|
| `SETTLEMENT_TERMS_CHANGED` (exit 1) | The bond or the terms changed after they were accepted. Nothing was signed in that step. Show the user the new terms, ask again, then rerun. |
| `SETTLEMENT_UNAVAILABLE` (exit 2) | The chosen pay-in token has no route right now, for example USDT. Use `PEAQ` or `USDC`. An open request keeps its token: cancel it first. |
| `REQUEST_CLOSED` (exit 2) | The request this stage needs is already closed. Rerun without `--phase`. |
| `REQUEST_NOT_CANCELLABLE` (exit 2) | The request is already settled and can no longer be cancelled. Rerun without `--phase` and wait for the bond, or for the refund in PEAQ if peaq refuses it. |
| `OPTION_NOT_FOR_CHAIN` (exit 1) | The option does not exist for Solana. Use the one the message names, such as `--pay-in` or `--max-in`. |
| `PENDING` (exit 2) naming `operator_binding`, `credit`, `bond` or `link_application` | The wait budget ran out. The wait sends nothing, but earlier stages of the same run may have escrowed or settled the bond: read `phases[]` before reporting spending. Rerun; it keeps waiting. Measured waits are minutes (credit up to about 2, bond up to about 5, link up to about 4). Nothing moving after 30 minutes: the node may be down, post the `machine_id` in the [peaq Discord](https://discord.gg/UKTFkPWsyH). |
| `PENDING` right after a send, or a write unconfirmed for minutes | The receipt is not visible yet, or the write was dropped (most likely at priority price `0`). Rerun once; it reconciles the journaled signature and never resends. |
| `CANCELLED` (exit 1) | Ctrl-C with no transaction outcome outstanding. Ctrl-C after a journaled write ends `PENDING` (exit 2) instead. Rerun to continue either way. |
| `REQUEST_EXPIRED` (exit 2) | The node did not commit the credit within the request's window. Nothing was settled. The node cancels an expired request itself once it is back. Otherwise run the cancel command the message prints (`--phase cancel_request`, owner wallet, with the user's yes) to reclaim the escrow. A rerun opens a new request and escrows again: preview, show the amounts and ask first. |
| `COMMIT_EXPIRED` (exit 2) | The commit expired before settlement. Nothing was settled. Cancel with the user's yes. A rerun opens a new request and escrows again: preview, show the amounts and ask first. |
| `ACTIVATION_REFUNDED` (exit 2) | peaq refused the bond after settlement; the Trust Validator returned it in PEAQ to the owner's PEAQ token account (reason and amount in the message). A rerun opens a new request and escrows again: preview, show the amounts and ask first. |
| `ESCROW_BELOW_BOND` (exit 1) | `--max-in` is below the bond on PEAQ. Show the user the preview's suggested `--max-in` and ask before you use it. |
| `INSUFFICIENT_BALANCE` (exit 2) | The owner's pay-in token account holds less than `--max-in`, or does not exist. Fund it on Solana. |
| `INSUFFICIENT_SOL` (exit 2) | The owner cannot pay the write's rent and fee and keep its 650,240-lamport rent-exempt minimum. Send SOL to the owner wallet. The first `--dry-run` needs it too. |
| `FEE_LIMIT_EXCEEDED` (exit 2) | A quoted fee is above its ceiling. Network fee: lower `--compute-unit-price-micro-lamports`. LayerZero fee (LayerZero route only): show the user the quoted fee and ask before you raise `--max-link-push-fee-lamports`. |
| `RENT_LIMIT_EXCEEDED` (exit 2) | A write's rent is above `--max-native-rent-lamports`. That ceiling is a fingerprinted input, so changing it mid-onboarding describes a different onboarding; set it before the first request (the guide's 6,000,000 covered the proven runs). |
| `FINALISE_TABLE_MISSING`, `FINALISE_TABLE_STALE` (exit 3) | USDC only: no usable lookup table for the swap. Before a request opens, pay in PEAQ. An open USDC request keeps its rail whatever `--pay-in` says: wait for the table, or cancel it (`--phase cancel_request`, owner wallet, the user's yes), then preview again with `--pay-in PEAQ` for a new `--max-in`. |
| `TECHNICALLY_PAUSED` (exit 2) | The suite is mid-upgrade. Either refused before signing or a landed, failed transaction: check `phases[]`. Rerun once the preview shows `upgrade lock released`. |
| `TV_OUTBOX_MISSING`, `TV_INBOUND_REFUSED` (exit 2) | The link push's route to the node is not set up. A deployment problem, not the user's; post the code and `machine_id` in the peaq Discord. |
| `EVM_OPERATOR_MISMATCH` (exit 1) | `--evm-operator` is not the operator wallet's address. Drop the flag. |
| `OPERATOR_BOUND_ELSEWHERE` (exit 2) | The owner wallet is registered to another peaq operator. Use that operator wallet, or a new owner wallet. |
| `STATE_MISMATCH` with `Select the accepted phase's wallet` | Wrong wallet for the stage; nothing was submitted. Registration takes the operator wallet, every Solana write the owner wallet. |
| `RPC_RATE_LIMITED`, `RPC_FAILED` naming `-32016` (exit 2) | An endpoint kept answering 429, or a lagging Solana server, after the SDK's retries. The failed read signs nothing, but earlier stages of the run may have: check `phases[]`. Rerun, or switch to a provider endpoint. |
| `ADDRESSES_UNSET` with `sdk_code` `DEPLOYMENT_UNAVAILABLE` (exit 3) | The installed SDK's deployment record does not match the deployed programs. Upgrade with `pip install -U 'peaq-os-cli[solana,ows]'`; keep `PEAQOS_DEPLOYMENT_ID=peaq-mainnet` (the generic message suggests unsetting it, which does not apply to Solana). |
| Changed input, signer or account conflict | Restore the original argument set and DID document. Never bypass conflicts by erasing the journal. |
| `machine history` names an unread source (exit 2) | The rows shown are exact; a read timed out. Rerun it. |
| `MACHINE_NOT_ONBOARDED`, `EVM_OPERATOR_UNSET` (exit 2) | The link needs a minted machine with a peaq operator. Finish the native onboarding; `peaqos machine set-evm-operator` sets a missing operator. |
| `MACHINE_HOMED_ELSEWHERE` | For a supported Solana home, configure both SVM settings for the ID-only status fallback. During a Verify read, configure nothing: treat the machine as Solana-homed per Phase 12. |
| Status says observed/present | `machine status <id> --json` is a wallet-free, journal-free current observation. Inspect `native_current_state`, or the `link` block with `--chain solana`; `present` alone does not prove the link is complete. |

Exit codes: `1` input or consent, `2` chain, read or transaction failure (and `PENDING`), `3` configuration or missing dependency. With `--json` read `error_code` and `phases[]`, not only the exit code.

---

## Phase: Verify

Verify is experimental. Read the exact message and exit code; the CLI prints fixed messages and never the API's own text.

| Message | Exit | Action |
|---------|------|--------|
| `Set PEAQOS_VERIFY_API_URL to a valid HTTPS origin.` | 3 | Set `PEAQOS_VERIFY_API_URL=https://mcr.peaq.xyz` in `.env` or the shell, or pass `--verify-api-url https://mcr.peaq.xyz` before the command name. An empty `--verify-api-url` wins over the variable and fails the same way. `http://` is rejected. |
| `Install a peaq-os-sdk package with public Verify read support.` | 3 | The SDK under the CLI is too old. After the user agrees, run `pip install -U peaq-os-cli`. |
| `MACHINE_ID must be a canonical decimal integer in 1..2^256-1 (no leading zeros).` | 1 | Pass the decimal machine ID, not a DID, address, hex or zero-padded value. |
| `Machine not found in the Verify service.` | 2 | API `404 MACHINE_NOT_FOUND`. It only means the Verify service has no machine with that ID and never means `unverified`. Ask the user to check the ID first. This release covers peaq mainnet Verify only: for an agung testnet machine this answer is expected, not a wrong ID. If the ID is right and the machine is not on agung, check it with `peaqos machine status <decimal-id> --json`. |
| `Verify state is temporarily unavailable; retry later.` | 2 | API `503 VERIFY_READ_UNAVAILABLE` or `INTERNAL_ERROR`. For a Solana-homed machine this is permanent on mainnet: Verify reads are EVM-only, do not retry. Count a machine as Solana-homed when `machine status --json` fails with `error_code` `MACHINE_HOMED_ELSEWHERE` and a message naming solana (the normal result with a peaq-only configuration, exit 2), when `native_current_state.status` is `present`, or when the user confirms it; `status: "observed"` alone does not prove it. If `machine status` cannot run, ask the user for the home chain. For a peaq-homed machine it can be transient; the CLI does not retry, so run the command once more after a short pause. |
| `Verify API rate limit reached; retry later.` | 2 | API `429 RATE_LIMITED`: the read route allows 60 requests per minute per IP address, and v1 sends no `Retry-After`, so wait about a minute before the next read. When the API sends a delay of 1 to 60 seconds the message adds `Retry after N seconds.` |
| `Verify status could not be read.` | 2 | Any other API error, for example `VERIFY_ROUTE_NOT_FOUND` when the origin has no Verify route. Check the origin is `https://mcr.peaq.xyz`. |
| `Verify API returned an invalid response; do not treat it as verification state.` | 2 | The response failed the SDK's checks. Report nothing about the machine's state from it. |
| `Verify status request timed out; retry later.` / `Verify API could not be reached; check your connection and retry.` | 2 | Network problem; check connectivity and the origin. |

**Status `lapsed` (chip only).** The chip record exists, but the registry cannot confirm that the machine is homed on peaq, not relocating, and in an Active or Grace subscription. Check `peaqos machine status`. If the subscription ended, offer a renewal, show the maximum price and ask first. It reads `verified` again once this is confirmed. A chip record without a stored machine ID needs a new attestation.

**Chip preflight (`peaqos verify chip`).** Rejections exit 1 and read `Chip <stage> failed because <reason>.`:

| Reason in the message | Action |
|-----------------------|--------|
| `the challenge is outside its freshness window. Request a new challenge and retry.` | The challenge expired, or the local clock is behind the server's so that `expiresAt` is more than 300 seconds ahead of it. Sync the clock (NTP), get a new `context.json` from peaq's onboarding service, and start again from `prepare` in a new directory (new prehash, new signatures). |
| `the supplied certificate is not a valid chip leaf` / `does not chain to a trusted chip root` / `is not a supported chip profile` | Only an Infineon OPTIGA Trust M Express leaf under the CA306 chain works. Re-read the raw DER from object `0xE0E0`; another chip cannot be used. |
| `the supplied chip signature is not well formed` | Pass the chip's native signature from `0xE0F0` as raw bytes: `r` and `s` as two DER integers with no `SEQUENCE` header, at most 80 bytes. `trustm_ecc_sign -o` adds a 2-byte header; strip it with `tail -c +3 chip-signature.der > chip-signature.bin`. |
| `the supplied chip signature does not match this attempt` | The chip signed something other than this `prehash.bin`, or the prehash was hashed again. Sign the exact file with ECDSA without hashing. |
| `the supplied controller signature does not match this attempt` | Check the last byte first: `xxd -s 64 -p controller-signature.bin` must print `1b` or `1c`. A signature ending in `00` or `01` (the 0/1 recovery convention) is rejected, not normalized: change that byte to `1b` or `1c` and rerun `finalize`. A high-s signature is rejected too; sign again with a standard EIP-191 signer. Otherwise: wrong signer, or extra prefix/hashing. The DID controller named in `context.json` signs `controller-message.bin` once as an EIP-191 personal message. If the controller changed since the challenge was issued, request a new challenge. |
| `the supplied certificate or signature could not be verified` / `the supplied preflight material is not valid` | Check that every file belongs to this attempt: the same `context.json`, the leaf from this chip, and signatures made over this run's `prehash.bin` and `controller-message.bin`. |
| `the evidence document does not match its schema` / `exceeds its size limit` / `a derived evidence value was zero` / `could not be canonicalized` / `the canonical evidence could not be produced` | Rerun `finalize` with the same files; if it repeats, report it to peaq with the stage name. |

File checks also exit 1 and name only the flag: `--context must be a readable regular file of at most 4096 bytes.` (same form for `--certificate` 1300, `--chip-signature` 80, `--controller-signature` exactly 65), `--context must be UTF-8 JSON without a byte-order mark.`, `--context must be one JSON object holding exactly chainId, didController, expiresAt, machineDid, machineId and nonce as strings.` (the raw challenge response has three more fields; strip it with `jq '{chainId, didController, expiresAt, machineDid, machineId, nonce}'`), `--context must name a machine whose DID, identifier, chain and controller the SDK accepts together.` (the context does not describe one consistent EVM machine), and `--out must be a path that does not exist yet and can be created as a new file.` (pick a new path; there is no overwrite). A controller signature saved as hex fails the 65-byte check: convert it to raw bytes first. `Chip <stage> could not be completed.` is exit 2: rerun once, then report it.

---

## General

**Symptom:** Command hangs indefinitely
**Cause:** RPC endpoint unreachable or very slow.
**Fix:** Check `PEAQOS_RPC_URL` is correct. Try `curl -s <rpc-url>` to verify connectivity.
Use `-v` / `--verbose` to see what the CLI is waiting on.

**Symptom:** `peaqos` command not found
**Cause:** CLI not installed, or virtual environment not activated.
**Fix:**
```bash
source .peaqos-env/bin/activate   # if using venv
pip install peaq-os-cli           # if not installed
```

**Symptom:** Activation was interrupted after submission.
**Fix:** Preserve `peaqos.log` and rerun the original command without `--yes` to check the recorded transaction. Never submit a replacement because the receipt is uncertain.

---

## Phase: Scale / Machine Market

Scale is paused: Machine Markets is not open to new partners yet.

| Code / message | Exit | Action |
|------|------|--------|
| `Missing required env var: PEAQOS_ORCHESTRATION_URL` | 3 | Add `PEAQOS_ORCHESTRATION_URL=https://orchestration.peaq.xyz` to `.env`. |
| `AUTH_REQUIRED` | 2 | The Market wants a platform API key: set `PEAQOS_ORCH_API_KEY`. The peaq team issues it. Set it only when you see this code. |
| `MACHINE_NOT_ACTIVATED` | 2 | The Market accepts only active, bonded machines homed on peaq or Solana. Check `peaqos machine status`. |
| `PEAQOS_IDENTITY_UNAVAILABLE` | 2 | The Market could not verify the peaqOS identity. Check that the machine is activated and the ID is right, then retry. |
| `Signer <address> is not a DID controller for this identity` | 1 | Sign with the DID controller key (`--identity-key-file` or the OWS wallet), not with the machine key. |
| `--identity-signature-file is no longer supported` | 1 | Every run gets a new challenge. Use `--identity-key-file`, an OWS wallet, or paste the signature at the prompt. |
| `MACHINE_IDENTITY_EXISTS` | 2 | This identity is already registered to a Market machine. Look for it with `peaqos scale machine list` and use that one. |
| `MACHINE_IDENTITY_PROOF_INVALID`, `PROOF_SIGNATURE_INVALID`, `PROOF_SIGNER_MISMATCH`, `PROOF_METHOD_MISMATCH` | 2 | The signature does not fit the challenge. Sign the exact message shown, with the right key and type: EIP-191 for an EVM address, base58 Ed25519 for a Solana key. On `agent refresh` pass the same `--agent-did` as in the pairing. |
| `PROOF_EXPIRED` | 2 | The challenge expired. Run the command again. |

---

## Phase: Scale: Agent Pairing (exit 1 or 2)

**Symptom:** Exit 1: `--agent-signature-file is no longer supported`, or `--agent-key-file or --agent-wallet is required in --json mode`
**Cause:** Every run gets a fresh challenge, so the agent must sign during the run.
**Fix:** Pass `--agent-key-file` or `--agent-wallet`, or drop `--json` and paste the signature at the prompt.

**Symptom:** Pairing token lost / not saved
**Cause:** The token was displayed once and the window was closed or cleared.
**Fix:** The token cannot be recovered. Get a new one for the same pairing, with the pairing ID from the `agent pair` output:
```bash
peaqos scale agent refresh <pairing-id> --machine-id <id> --agent-address <address> --agent-provider <provider> --agent-role <role>
```
Add `--agent-did <did>` if the pairing was made with one.

---

## Phase: Scale: Search (exit 1 or 2)

**Symptom:** Exit 1: `Could not read provider credentials file`
**Cause:** `--provider-credentials` path does not exist or is not readable.
**Fix:** Check the file path. Credentials file must be a valid JSON object.

**Symptom:** Exit 2: `AGENT_AUTH_EXPIRED` or `AGENT_AUTH_INVALID` (`AUTH_REQUIRED` means the platform API key is missing, not the pairing token)
**Cause:** The pairing token in `--pairing-token-file` is expired (one hour by default), revoked, or for a different machine.
**Fix:** Verify the token file contains the correct token for this machine. If expired, get a new token for the same pairing:
```bash
peaqos scale agent refresh <pairing-id> --machine-id <id> --agent-address <address> --agent-provider <provider> --agent-role <role>
```
Add `--agent-did <did>` if the pairing was made with one.
If the pairing was revoked, create a new one with `peaqos scale agent pair`.

**Symptom:** No quotes returned despite valid search
**Cause:** No providers match the service type, capabilities, or budget.
**Fix:** Broaden the search: remove `--native-only`, increase `--budget-max`, try a different `--service-type`, or remove `--capabilities` filters.

---

## Phase: Scale: Orders and Payment (exit 2)

**Symptom:** Exit 2: `QUOTE_EXPIRED`
**Cause:** Too much time elapsed between search and order placement. Quotes have a short TTL.
**Fix:** Run `peaqos scale search` again. Show the user the new price and ask again, then order with the new search ID and quote ID.

**Symptom:** Exit 2: `PAYMENT_RPC_ERROR`, `PAYMENT_TRANSFER_NOT_FOUND` or another payment code
**Cause:** The Market could not confirm a payment.
**Fix:** Do **not** pay again and do **not** run `scale order` again: every run creates a new order. Keep the order ID and any transaction hash, run `peaqos scale order status <order-id>`, and give both to the provider or the peaq team.

**Symptom:** Exit 2: `AGENT_SPEND_LIMIT_EXCEEDED` or `AGENT_DAILY_LIMIT_EXCEEDED`
**Cause:** The price is above `--budget-amount` or above the pairing's limits.
**Fix:** Nothing to work around. Show the user the price and ask before raising a limit.

**Symptom:** An order fails or stops before `delivered`
**Cause:** The execution step failed or is still running. Order states: `created`, `payment_pending`, `ready`, `executing`, `delivered`, `confirmed`; or `disputed`, `cancelled`, `failed`, `handoff`.
**Fix:** Read order and payment state with `peaqos scale order status <order-id>`. Do not place a second order while a payment is open. If it was paid and not delivered, dispute it.

**Symptom:** Exit 2: `ORDER_NOT_DELIVERED`
**Cause:** `order received` before the service was delivered.
**Fix:** Wait and check the status, or dispute the order.

**Symptom:** Exit 2: `ORDER_CLOSED`
**Cause:** The order is already confirmed, disputed, cancelled or failed.
**Fix:** `peaqos scale order status <order-id>` shows which one.

**Symptom:** `ONEM2M_SUBMISSION_UNKNOWN` or `ONEM2M_ACTION_TIMEOUT`
**Cause:** The device command was sent, but its result is unknown.
**Fix:** Do not send it again. Check the state of the device first.

---

## Phase: Stream (exit 1, 2, or 3)

**Symptom:** Key-commitment mismatch on `stream grant` (exit 2) or `stream distribute` (exit 1)
**Cause:** Wrong owner X25519 private key: it doesn't match the owner public key used at publish time. The most common Stream failure.
**Fix:** Use the exact owner key file from `stream publish`. There is no recovery with a different key.

**Symptom:** `stream consume`: `Decryption failed for chunk N: access not granted for this buyer private key`
**Cause:** The buyer's private key doesn't match the public key the seller granted to.
**Fix:** Confirm the buyer gave the seller the right public key, and is using the matching private key file.

**Symptom:** `stream consume`: `No buyer access for chunk N (<chunk-id>)`
**Cause:** `--buyer-id` doesn't match the `recipientId` in the access files.
**Fix:** Use the exact buyer ID string the seller passed to `stream grant --buyer-id` / that the confirmation endpoint reported.

**Symptom:** `stream consume`: `Data integrity check failed for chunk N: plaintext hash mismatch`
**Cause:** The encrypted data was tampered with or corrupted in transit/storage.
**Fix:** Do not trust the output. Re-download the chunks; if it persists, the source data is bad: contact the seller.

**Symptom:** Exit 1: `--download-url is mutually exclusive with --chunk-dir, --access-dir, and --data-dir.`
**Cause:** Mixed remote and local input modes.
**Fix:** Use either `--download-url` alone or all three directory flags.

**Symptom:** `consume --download-url` fails against the URL printed by `stream distribute`
**Cause:** Expected: the distribute pre-signed URL carries only the first buyer-access file, not the envelopes/ciphertext.
**Fix:** Point `--download-url` at a self-contained bundle (envelopes + `.bin` + access files via `manifest.json` or ZIP), or use local mode with separately downloaded files.

**Symptom:** Exit 3: `boto3 is required for S3 delivery but is not installed: install with: pip install boto3`
**Cause:** S3 extra missing.
**Fix:** `pip install "peaq-os-cli[s3]"` and set `PEAQOS_S3_ACCESS_KEY_ID` / `PEAQOS_S3_SECRET_ACCESS_KEY`.

**Symptom:** Exit 2: `Payment confirmation timed out after Ns for order <id>`
**Cause:** `stream distribute` never saw `status: confirmed` from the confirmation endpoint within `--timeout`.
**Fix:** Verify the endpoint URL returns JSON with `status` (`confirmed`), matching `order_id`, non-empty `tx_hash`, `buyer_id`, `buyer_public_key_hex`; check the buyer actually paid (`stream pay` / `payproof`); re-run with a longer `--timeout`.

**Symptom:** `stream pay --chain solana`: missing dependency error
**Cause:** Solana extra not installed.
**Fix:** `pip install 'peaq-os-cli[solana,ows]'`. Also pass `--rpc-url` (required for solana and base).

**Symptom:** `stream pay` fails with a connection error or without a transaction hash
**Cause:** The connection dropped. The money may have left although the message says the transfer failed.
**Fix:** Do not retry yet. Check the paying wallet on the chain's explorer. If a transfer is there, submit its hash with `peaqos stream payproof`. If none is there, it can still arrive. Do not pay again until it is certain that the first transfer can no longer go through, and only with a new yes.

**Symptom:** `stream pay` transfer succeeded but proof submission failed
**Cause:** Confirmation endpoint unreachable or rejected the proof.
**Fix:** Do NOT pay again: use the hash from the output. Resubmit with `peaqos stream payproof --tx-hash <hash> ...`.

**Symptom:** `scale order` with an x402 service fails after `[4/6] Recording payment proof`
**Cause:** Execution failed after the signed authorization was recorded.
**Fix:** Run `peaqos scale order status <order-id>`: the error message includes the payment status. Do **not** re-pay: if the authorization shows `held`, the payment is already committed; check with the platform/provider before any retry.
