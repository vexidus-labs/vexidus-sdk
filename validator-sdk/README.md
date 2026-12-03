# Vexidus Validator SDK

> 🛡️ **PUBLIC BETA TESTNET — OPEN TO ANY OPERATOR.** The step-by-step guide is **[docs/VALIDATOR_GUIDE.md](../docs/VALIDATOR_GUIDE.md)**: one-command install, snapshot restore, faucet funding, `--auto-stake`, and the signed operator CLI. Questions: [form](https://docs.google.com/forms/d/e/1FAIpQLSczUhY4F_eNL_buvMphFMPFwGkth3lxtMwB7ynirgBXX6-kCA/viewform) or **validators@vexidus.com**.

Everything you need to run a validator node and manage staking on Vexidus.

## Contents

- [Setup Guide](#setup-guide) — Run a validator node
- [Staking SDK](#staking-sdk) — Delegation, rewards, commission
- [Genesis Files](./genesis/) — Network genesis configuration

## Setup Guide

Follow **[docs/VALIDATOR_GUIDE.md](../docs/VALIDATOR_GUIDE.md)** — it is kept in step with the live network. In short:

- **OS:** Ubuntu 24.04 LTS or newer (the published binaries need glibc 2.38+).
- **Hardware:** 6 dedicated cores, 16 GB RAM, 200 GB NVMe; at first start ~85 GB must be free for the snapshot restore.
- **Install:** `curl -sSf https://vextaris.io/releases/install-validator.sh | bash` — writes the service unit from the
  network's published flag set (bootstrap peers included). Do not assemble a unit by hand.
- **Key:** `openssl rand -hex 32 > validator.key && chmod 600 validator.key` (there is no `keygen` subcommand).
- **Register:** fund the staking account derived from your key (≥ 1,001 VXS, faucet at vexswap.xyz), then add
  `--auto-stake` to the unit and restart. Every operator action after that is a signed `vexidus --key … stake …` command.

## Staking SDK

```rust
use vexidus_sdk::{ValidatorClient, ValidatorKeypair, ValidatorConfig};

// Load validator keypair
let keypair = ValidatorKeypair::from_file("validator-key.json")?;

// Connect
let client = ValidatorClient::new("https://testnet.vextaris.io");

// Check validator status
let status = client.get_validator(&keypair.public_key()).await?;
println!("Stake: {} VXS", status.self_stake);
println!("Delegated: {} VXS", status.delegated_stake);
println!("Reputation: {} ({})", status.reputation, status.reputation_grade);
println!("Blocks produced: {}", status.blocks_produced);

// Claim rewards
let bundle = BundleBuilder::new()
    .claim_rewards()
    .sign(&keypair)?
    .build();
client.submit_bundle(&bundle).await?;
```

## Staking Operations (CLI)

All are signed transactions: `vexidus --key <key-file> stake <command> --from <your staking address> …`.
Unsigned RPC calls such as `vex_stake` are refused by the network.

| Operation | Command | Notes |
|-----------|---------|-------|
| Register | node `--auto-stake` | Minimum 1,000 VXS (+1 VXS fees) |
| Delegate | `stake delegate` | Stake to a validator's pool |
| Undelegate | `stake undelegate` | Starts 21-day unbonding |
| Unstake | `stake unstake` | Starts 21-day unbonding; funds return automatically |
| Set commission | `stake set-commission` | Basis points, max 5000; 50,400-block cooldown |
| Set metadata | `stake set-metadata` | Name, description, `https://` website |
| Unjail | `stake unjail` | |

## Network Parameters

| Parameter | Value |
|-----------|-------|
| Minimum stake | 1,000 VXS |
| Unbonding period | 21 days |
| Commission range | 0–50% |
| Commission cooldown | 50,400 blocks |
| Epoch | 1,800 blocks |
| Reward split | 85% validators / 15% Foundation |
| Fee split | 80% proposer / 20% Foundation |
| Slashing / jailing | No slashing during the beta; double-signing does not jail |

## Seed Nodes

The current bootstrap peers ship in the published flag set,
[`validator-flags.txt`](https://vextaris.io/releases/validator-flags.txt), and the installer writes them into your unit.
Do not copy peer lists from older examples — they rot.
