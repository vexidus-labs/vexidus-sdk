# Vexidus Validator Guide

> 🛡️ **PUBLIC BETA TESTNET — OPEN TO ANY OPERATOR (updated 2026-12).** Install a node, fund your staking account from the
> faucet, and stake: no application needed. If you want help, a faster start, or to tell us about your setup, use the
> [form](https://docs.google.com/forms/d/e/1FAIpQLSczUhY4F_eNL_buvMphFMPFwGkth3lxtMwB7ynirgBXX6-kCA/viewform) or **validators@vexidus.com**.
>
> The installer below sets your node up with the network's **current** configuration (the flag set generated from the
> running validators, the current binary, and a snapshot restore), so a node installed today follows the live chain.
>
> **Beta terms, stated plainly:** there is **no slashing during the beta** — no economic penalty, and double-signing does not jail. These are testnet tokens with no market value.

Run a validator node on the Vexidus network and earn VXS rewards for securing the chain.

---

## Overview

Vexidus is a high-performance L1 blockchain secured by a production BFT consensus core (2f+1 quorum, instant finality). Validators produce blocks, earn block rewards and transaction fees, and participate in on-chain upgrade governance via VexVisor.

| Parameter | Value |
|-----------|-------|
| Minimum stake | 1,000 VXS |
| Unbonding period | 21 days |
| Max active validators | 100 |
| Block time | Consensus-paced (sub-second to low-seconds) |
| Epoch duration | 1,800 blocks (roughly 10–15 minutes at current block times) |
| Slashing | **None during the beta** — no economic penalty, and double-signing does not jail |
| Jailing | A validator that stops participating can be jailed (removed from the active set) until it unjails |

### Rewards

- **Block rewards** — Time-weighted from a 10-year emission schedule. 85% to validators (density-weighted 0.5x–2.0x), 15% to Foundation Treasury
- **Transaction fees** — 80% to block proposer, 20% to Foundation Treasury (no burn)
- **Delegation commission** — Configurable (0–50%), earned from delegated stake rewards

---

## System Requirements

### Minimum

| Resource | Spec |
|----------|------|
| CPU | 6 cores, dedicated |
| RAM | 16 GB |
| Storage | 200 GB NVMe SSD -- at first start the node **refuses to begin the snapshot restore unless 2.2× the snapshot archive is free** (archive + extracted state; the archive is deleted afterwards). The archive was **38.5 GB in December 2026 ⇒ ~85 GB free**, and it grows with the chain: check it with `curl -sI https://vextaris.io/releases/vexidus-snapshot-latest.tar.zst \| grep -i content-length` |
| Network | 100 Mbps, static IP |
| OS | **Ubuntu 24.04 LTS or newer** (x86_64) — the published binaries need glibc 2.38+; Ubuntu 22.04 (2.35) and Debian 12 (2.36) cannot run them. Check: `ldd --version` |

> One dedicated machine per validator — do **not** co-host other heavy workloads (build servers, other chains, AI/inference); resource contention causes missed blocks.

### Recommended

| Resource | Spec |
|----------|------|
| CPU | 8+ cores / 16 threads |
| RAM | 16 GB+ |
| Storage | 500 GB NVMe SSD |
| Network | 1 Gbps, static IP, low latency |

### Required Ports

| Port | Protocol | Purpose | Access |
|------|----------|---------|--------|
| 9946 | UDP (QUIC) | P2P consensus and block sync | Open to all |
| 9933 | TCP | JSON-RPC API | **Localhost only** (restrict via firewall) |

---

## Quick Install

```bash
curl -sSf https://vextaris.io/releases/install-validator.sh | bash
```

This downloads the pre-built binary (checksum-verified), sets up VexVisor (upgrade manager), genesis files, system user, directories, and a systemd service. No Rust toolchain required.

It also fetches the **current network flag set** ([`validator-flags.txt`](https://vextaris.io/releases/validator-flags.txt)) -- generated from the validators actually running -- and writes your `ExecStart` from it, so your node carries every consensus activation height the network is enforcing. You set only the identity flags (`--data-dir`, `--rpc-port`, `--p2p-port`, `--validator-key`, `--external-addr`).

It **refuses to write a unit** if that flag set is missing or was generated for a different binary than the one just installed. A node missing a consensus flag either sits at height 0 forever or diverges and stops, so refusing to install is the safe outcome -- report it rather than hand-editing the flags.

> Inspect before running: `curl -sSf https://vextaris.io/releases/install-validator.sh | less`

### What it creates

```
/opt/vexidus/
├── data/                      Chain state (RocksDB)
├── genesis_vxs.json           VXS token allocations (must be identical across all validators)
├── genesis_tokens.json        Bridged token registry
├── validator.key              Your Ed25519 signing key (you create this)
├── tools/
│   └── vexvisor.sh            Upgrade manager (handles binary swaps)
└── vexvisor/
    ├── current/
    │   └── vexidus-node       Active binary
    └── upgrades/              Downloaded upgrade binaries
```

---

## Step-by-Step Setup

### 1. Generate your validator key

Your validator key is an Ed25519 keypair used to sign blocks and votes. **If you lose this key, your staked VXS cannot be recovered.**

```bash
# Generate a random 32-byte key
openssl rand -hex 32 > validator.key

# Secure it
sudo mv validator.key /opt/vexidus/validator.key
sudo chown vexidus:vexidus /opt/vexidus/validator.key
sudo chmod 600 /opt/vexidus/validator.key
```

**Back up your key** to an encrypted USB drive, password manager, or HSM. Never share it.

### 2. Get your public key

```bash
/opt/vexidus/vexvisor/current/vexidus-node \
  --validator-key /opt/vexidus/validator.key \
  --data-dir /tmp/vex-keytest 2>&1 | grep "public key"

rm -rf /tmp/vex-keytest
```

This prints your public key in `0x...` format (64 hex characters = 32 bytes). You'll need this for staking.

### 3. Configure the systemd service

The installer creates `/etc/systemd/system/vexidus-validator.service`. You need to update it with your public IP:

```bash
# Replace the placeholder with your public IPv4 address. Force IPv4 (-4): on a dual-stack box a plain
# request can return an IPv6 address, which is not valid inside the /ip4/ address the unit uses.
PUBLIC_IP=$(curl -4 -sf https://ifconfig.me)
sudo sed -i "s|/ip4/REPLACE_WITH_YOUR_PUBLIC_IP|/ip4/${PUBLIC_IP}|g" /etc/systemd/system/vexidus-validator.service
sudo systemctl daemon-reload
```

### 4. Configure your firewall

```bash
# Keep SSH open FIRST — ufw denies all incoming by default, so enabling it without
# this rule locks you out of your own server at the next login.
# (Moved SSH off port 22? Allow that port instead.)
sudo ufw allow OpenSSH

# Allow P2P traffic (required for consensus)
sudo ufw allow 9946/udp

# Block public RPC access (keep localhost only)
sudo ufw deny 9933/tcp

# If you need RPC from a specific trusted IP:
# sudo ufw allow from YOUR_TRUSTED_IP to any port 9933 proto tcp

sudo ufw enable
```

### 5. Fund your staking account

Your staking account is derived from your validator key. Find it (local, no network — install the CLI first, see step 9):

```bash
sudo vexidus wallet address --key-file /opt/vexidus/validator.key
```

Registration needs **1,001 VXS** in that account: the 1,000 VXS minimum stake plus 1 VXS for fees.

- **Faucet:** [vexswap.xyz](https://vexswap.xyz) — paste the `Address (hex, for --from)` line. It pays **100 VXS per
  request**, at most once per hour per address and per network, and there is a network-wide daily limit. Eleven
  requests (about 11 hours) fund one validator.
- **Faster, or if the faucet's daily limit is reached:** email **validators@vexidus.com** with your validator
  **public key** (never the key file) and your server location, or join the
  [Discord](https://discord.com/invite/F4QcnKZHf2).

Check the balance:

```bash
curl -s https://testnet.vextaris.io -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"vex_getBalance","params":["YOUR_STAKING_ADDRESS","VXS"],"id":1}' | jq -r .result
```

The result is in raw units (1 VXS = 1,000,000,000).

### 6. Start your node

```bash
sudo systemctl enable vexidus-validator
sudo systemctl start vexidus-validator
```

Watch the logs:

```bash
sudo journalctl -u vexidus-validator -f
```

On first start the node downloads the network snapshot (progress is logged as `📥 … GB`), verifies its
checksum, restores it, and then catches up the remaining blocks from peers. Look for your key being loaded
(`Validator public key: 0x…`) and, after the restore, steadily increasing
`⏬ Malachite catch-up: committed #… via engine` lines until the node reaches the tip.

### 7. Wait for sync

Before staking, make sure your node has reached the network tip:

```bash
curl -s http://localhost:9933 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq -r .result
```

Compare with the network height on [vexscan.io](https://vexscan.io). Both should climb together with a gap of
a few blocks at most. If the gap stays large for more than an hour, contact us with your logs.

### 8. Stake and register

Every transaction on the network must be **signed**. Your node signs its own registration with your
validator key: once your staking account holds at least 1,001 VXS (step 5), add `--auto-stake` to the `ExecStart` in
`/etc/systemd/system/vexidus-validator.service` (any line before the last one, ending in ` \`), then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart vexidus-validator
sudo journalctl -u vexidus-validator | grep 'auto-stake'
```

You should see `auto-stake: submitted Stake …`.

**Auto-stake runs once, about 30 seconds after the node starts, and does not retry.** It reads your balance from
your own node, so the funds must have arrived *and* the node must have reached the tip (step 7). If you added
`--auto-stake` before the account was funded, or while the node was still restoring the snapshot or catching up,
the log says:

```
auto-stake: staker 0x… balance … < needed 1001000000000 (stake+fee). Fund it, then restart.
```

and nothing is registered. Once the balance shows at least 1,001 VXS (step 5) and the node is at the tip (step 7),
restart the node so auto-stake runs again:

```bash
sudo systemctl restart vexidus-validator
```

`submitted` means your node sent the transaction, not that you are registered. Confirm it with your staking address
(the `Address (hex, for --from)` line from step 5):

```bash
curl -s http://localhost:9933 -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"vex_getValidator","params":["YOUR_STAKING_ADDRESS"],"id":1}' | jq '.result | {state, total_stake}'
```

`"state": "PendingActive"` means you are registered. Your validator becomes `"Active"` at the next epoch boundary
(every 1,800 blocks, roughly 10 minutes).
The default stake is the minimum (1,000 VXS); `--auto-stake-amount <raw nanoVXS>` sets another amount.
Auto-stake does nothing once you are registered, so it is safe to leave in place.

> ⚠️ Older versions of this guide used `vex_stake` and similar RPC calls. Those build **unsigned**
> transactions, which the network rejects. Do not use them.

### 9. Profile, commission, unjail, unstake — the operator CLI

These are signed transactions from your staking account, made with the `vexidus` CLI and your validator
key. The key never leaves your machine: the CLI signs locally.

```bash
# Install the CLI and check it against its published checksum
curl -fsSL https://vextaris.io/releases/vexidus -o vexidus
curl -fsSL https://vextaris.io/releases/vexidus.sha256 | sha256sum -c -
sudo install -m 755 vexidus /usr/local/bin/vexidus

# Your staking account (local, no network) — the same account you funded in step 5
sudo vexidus wallet address --key-file /opt/vexidus/validator.key
```

Use the `Address (hex, for --from)` line as `$ME`. Every command below signs with your validator key:

```bash
ME=0x...                                   # from `wallet address`
K="--key /opt/vexidus/validator.key"       # run with sudo: the key is readable by root/vexidus only

sudo vexidus $K stake set-commission --from $ME --rate 500            # 5% (basis points, max 5000)
sudo vexidus $K stake set-metadata   --from $ME --name "My Validator" \
     --description "Reliable node operator" --website https://example.com
sudo vexidus $K stake unjail         --from $ME
sudo vexidus $K stake unstake        --from $ME --amount 1000000000000  # raw nanoVXS (1,000 VXS)
sudo vexidus stake validator $ME                                        # read your record
```

Each command waits until the network has included the transaction and prints `✓ included in block
#… — succeeded`, or exits with the reason it failed. Website and avatar links must be `https://`.

> The unsigned `vex_setValidatorMetadata`, `vex_setCommission`, `vex_unjail` and `vex_unstake` RPC calls
> in older versions of this guide are rejected by the network.

---

## VexVisor — Upgrade Manager

VexVisor is a Cosmovisor-style wrapper that manages binary upgrades without manual intervention. It runs your node binary and handles lifecycle events based on exit codes.

### How upgrades work

1. **Schedule** — The upgrade authority (or validator governance) proposes an upgrade at a target block height, specifying a binary download URL and SHA256 checksum
2. **Halt** — When your node reaches the target height, it writes `data/upgrade-info.json` and exits with code 42
3. **Download** — VexVisor downloads the new binary, verifies the SHA256 checksum, and validates it
4. **Swap** — The old binary is backed up and the new one takes its place
5. **Restart** — VexVisor restarts with the new binary
6. **Auto-rollback** — If the new binary crashes within 60 seconds, VexVisor automatically restores the previous binary

### Upgrade modes

#### Auto mode (default)

VexVisor handles everything. When an upgrade is scheduled on-chain:

```
Node reaches target block → halts → VexVisor downloads → verifies → swaps → restarts
```

No action needed from you. This is the recommended mode.

#### Manual mode

For validators who prefer to review binaries before applying them:

1. **Monitor** — Watch for upgrade announcements on Discord or check:
   ```bash
   curl -s http://localhost:9933 \
     -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","method":"vex_getUpgradePlan","params":[],"id":1}' | jq .
   ```

2. **Pre-stage** — Download and verify the binary before the target height:
   ```bash
   # Get upgrade details
   UPGRADE_NAME="v0.2.0"  # from the upgrade plan
   BINARY_URL="https://vextaris.io/releases/vexidus-node"
   EXPECTED_SHA="abc123..."

   # Download and verify
   mkdir -p /opt/vexidus/vexvisor/upgrades/${UPGRADE_NAME}
   curl -fSL -o /opt/vexidus/vexvisor/upgrades/${UPGRADE_NAME}/vexidus-node "${BINARY_URL}"
   sha256sum /opt/vexidus/vexvisor/upgrades/${UPGRADE_NAME}/vexidus-node
   # Verify the hash matches EXPECTED_SHA
   chmod +x /opt/vexidus/vexvisor/upgrades/${UPGRADE_NAME}/vexidus-node
   ```

3. **Wait** — At the target height, VexVisor detects the pre-staged binary, verifies its checksum, and swaps without downloading

### Vote on upgrades (full governance mode)

When the network moves to full governance mode, validators vote on proposed upgrades with a **signed**
transaction (the unsigned `vex_voteUpgrade` RPC call is rejected; the CLI's `upgrade` commands take `--key`).
You can always inspect the active plan:

```bash
curl -s http://localhost:9933 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"vex_getUpgradePlan","params":[],"id":1}' | jq .
```

### VexVisor safety features

| Feature | Description |
|---------|-------------|
| **SHA256 verification** | Downloaded binary must match the on-chain checksum exactly |
| **Binary validation** | Checks ELF format and `--version` response before swapping |
| **Auto-rollback** | Crashes within 60s of swap restore the previous binary |
| **Exponential backoff** | Crash retries: 2s, 4s, 8s, 16s, 32s (max 5 retries) |
| **Loop breaker** | 10 cumulative failures across systemd restarts = full stop |
| **Pre-staging** | Download binaries ahead of time to avoid upgrade-time network issues |
| **Backup pruning** | Keeps the 3 most recent backups, cleans older ones |

---

## Monitoring

### Quick health check

```bash
curl -s http://localhost:9933 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"vex_getNetworkStats","params":[],"id":1}' | jq .result
```

### Check your validator status

```bash
curl -s http://localhost:9933 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"vex_getValidator","params":["YOUR_ADDRESS"],"id":1}' | jq .
```

### Monitoring script

Save as `/opt/vexidus/monitor.sh`:

```bash
#!/bin/bash
RPC="http://localhost:9933"

rpc_call() {
  curl -sf "$RPC" \
    -H "Content-Type: application/json" \
    -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}" 2>/dev/null
}

stats=$(rpc_call "vex_getNetworkStats" "[]")
block=$(echo "$stats" | jq -r '.result.blockHeight // "unreachable"')
peers=$(echo "$stats" | jq -r '.result.peerCount // 0')
validators=$(echo "$stats" | jq -r '.result.validatorCount // 0')
status=$(systemctl is-active vexidus-validator)
uptime=$(systemctl show vexidus-validator --property=ActiveEnterTimestamp --value)

echo "=============================="
echo "  Vexidus Validator Status"
echo "=============================="
echo "  Service:       $status"
echo "  Block height:  $block"
echo "  Peers:         $peers"
echo "  Validators:    $validators"
echo "  Up since:      $uptime"
echo "=============================="
```

---

## Security Best Practices

- **Key file**: Permissions `600`, owned by `vexidus` user only. Back up offline.
- **RPC port**: Never expose 9933 to the internet. Use `ufw deny 9933/tcp`.
- **P2P port**: 9946/udp must be open for consensus participation.
- **System updates**: `sudo apt update && sudo apt upgrade -y` regularly.
- **Unattended security updates**: `sudo apt install -y unattended-upgrades`
- **SSH**: Key-based authentication only, disable password login.
- **Dedicated user**: Run the node as `vexidus`, never as root.

---

## Maintenance

### Manually updating the binary

If you need to update outside the VexVisor upgrade cycle:

```bash
# Download new binary
curl -fSL -o /tmp/vexidus-node https://vextaris.io/releases/vexidus-node

# Verify checksum (get expected hash from Discord or release notes)
sha256sum /tmp/vexidus-node

# Stop, swap, start
sudo systemctl stop vexidus-validator
sudo cp /tmp/vexidus-node /opt/vexidus/vexvisor/current/vexidus-node
sudo chmod +x /opt/vexidus/vexvisor/current/vexidus-node
sudo chown vexidus:vexidus /opt/vexidus/vexvisor/current/vexidus-node
sudo systemctl start vexidus-validator
```

### Unstaking

Unstaking is a signed transaction from your staking account: `vexidus --key … stake unstake` — see step 9.

### Full resync

If your node state is corrupted:

```bash
sudo systemctl stop vexidus-validator
sudo cp -p /opt/vexidus/data/node_key /opt/vexidus/node_key.bak   # your P2P identity lives in data/
sudo rm -rf /opt/vexidus/data && sudo mkdir -p /opt/vexidus/data
sudo cp -p /opt/vexidus/node_key.bak /opt/vexidus/data/node_key
sudo chown -R vexidus:vexidus /opt/vexidus/data
sudo systemctl start vexidus-validator
```

With an empty data directory the node restores from the network snapshot again (same disk requirement
as the first start). Your `validator.key` lives outside `data/` and is untouched.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Permission denied on key file | `sudo chown vexidus:vexidus /opt/vexidus/validator.key && sudo chmod 600 /opt/vexidus/validator.key` |
| Port already in use | `sudo lsof -i :9946` to find conflicts |
| No peers connecting | Verify 9946/udp is open: `nc -zuv YOUR_IP 9946` from another machine |
| Not producing blocks | Ensure synced, staked >= 1,000 VXS, not jailed |
| "Not enough disk for the snapshot restore" | Free space until 2.2× the snapshot archive is available (see System Requirements) |
| Installer refuses to write the unit | The published flag set does not match the binary (usually mid-upgrade). Wait a few minutes and re-run; do not hand-edit flags |
| Validator jailed | `sudo vexidus --key /opt/vexidus/validator.key stake unjail --from $ME` (step 9) |
| RPC not responding | `systemctl is-active vexidus-validator` and `ss -tlnp \| grep 9933` |
| VexVisor loop breaker | `rm /tmp/vexvisor-failures-*` to reset failure counter |

---

## Testnet Rewards

Testnet validators who maintain high performance earn **mainnet VXS airdrops** at launch. Your on-chain reputation score (VSC-REP) tracks:

- Uptime and block production consistency
- Vote participation rate
- Stake amount and duration
- Commission fairness
- Transaction processing volume
- Peer connectivity
- Governance participation

New validators start with a performance score of 0.8 (out of 1.0). Block-proposer selection is weighted by stake.

---

## Network Bootstrap Nodes

The current bootstrap peers are part of the published flag set ([`validator-flags.txt`](https://vextaris.io/releases/validator-flags.txt)),
and the installer writes them into your service unit. Do not copy bootnode lists from older guides or releases — they rot.

---

## Flags

Your service unit has two kinds of flags:

- **Identity flags** (yours): `--data-dir`, `--rpc-port`, `--p2p-port`, `--validator-key`, `--external-addr`, and optionally `--auto-stake`.
- **Network flags** (everyone's): the rest, from [`validator-flags.txt`](https://vextaris.io/releases/validator-flags.txt). They include consensus
  activation heights; **a node missing one of them forks off the network.** Never hand-edit them — when the network
  changes them, re-fetch the file.

`vexidus-node --help` lists every option.

---

## Links

- **Explorer**: [vexscan.io](https://vexscan.io)
- **Docs**: [docs.vextaris.io](https://docs.vextaris.io)
- **SDK**: [github.com/vexidus-labs/vexidus-sdk](https://github.com/vexidus-labs/vexidus-sdk)
- **Discord**: https://discord.com/invite/F4QcnKZHf2
- **Contact**: validators@vexidus.com

---

*Vexidus is its own L1 blockchain. Native addresses use the `Vx` prefix. The `0x` format exists only for EVM compatibility.*
