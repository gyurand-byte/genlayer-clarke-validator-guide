# Running a GenLayer Clarke Testnet Validator on Windows (WSL + Docker)

A practical guide from real experience — I run validator **gyurand** on Clarke
Epoch Zero from a Windows PC, with no VPS and no paid node-as-a-service.
Total cost so far: **$0** (test GEN only, no real money).

- Validator wallet: `0x3ac6896E15d2F4ecc04393F9200D14eE573156Ec`
- Owner: `0x69c4ff3383133a4c75ae68c143b043e3d252ceb1` (account name `gyurand`)
- Operator: `0xEb9DD460775F52646d0cD034bF4CEe6236c62C58` (account name `gyurand92`)
- Network: GenLayer Clarke Testnet, chain ID **4221**
- Node version: **v0.6.1**, GenLayer CLI **0.40.3**

## My machine (so you can compare)

- CPU: Intel Core i5-12400F, 6 cores / 12 threads — **below** the recommended
  8 cores / 16 threads. It works, but treat the recommendation as real:
  keep heavy apps closed while the node runs.
- RAM: ~16 GB. Just enough.
- Disk: ~130 GB free on C: (requirement is 128 GB+, excluding swap).
- WSL2 with Ubuntu 22.04, Docker Desktop 27.3.1 on Windows, Docker 27.5.1
  inside WSL, Python 3.12.3, Node v22.23.5 inside WSL.

## 1. Give WSL enough memory

WSL defaults to ~50% of host RAM. Create `.wslconfig` in your Windows user
folder (`%USERPROFILE%\.wslconfig`, edit it from **PowerShell**, not from
inside the Ubuntu terminal):

```ini
[wsl2]
memory=14GB
swap=128GB
processors=6
```

Then apply it:

```powershell
wsl --shutdown
```

Re-enter Ubuntu and check with `free -h` — you should see ~13 GiB RAM and
128 GiB swap. Note: the host only has 16 GB, so WSL takes 14 GB and leaves
2 GB for Windows.

## 2. Install the GenLayer CLI

Inside WSL Ubuntu:

```bash
sudo npm install -g genlayer
```

(`npm install -g genlayer` without sudo fails with EACCES. The CLI also
needs libsecret.)

```bash
sudo apt-get install libsecret-1-0
genlayer --version
```

I got **0.40.3**, which meets the v0.40.1+ requirement.

## 3. Create the validator with the wizard

```bash
genlayer staking wizard --network testnet-clarke
```

- Step 1: create the **owner** account (I named mine `gyurand`). Set a
  strong keystore password and remember it.
- Step 2: network **Genlayer Clarke Testnet**, funding source **Your wallet**.
- Step 3: balance check — you need **at least 0.01 GEN** for gas before the
  wizard lets you continue.

### The keystore is your backup — there is no recovery phrase

This account is keystore-based, not mnemonic-based, so there is **no phrase
to write down**. The backup is the keystore file **plus** the password.
Back it up to your C: drive immediately:

```bash
cp /home/wsl/.genlayer/keystores/gyurand.json /mnt/c/Users/USER/genlayer-gyurand-keystore.json
```

Never send the keystore file or its password to anyone. To view the account
in MetaMask later: Import account → JSON File → select the keystore file →
enter the password. Clarke network in MetaMask: chain ID 4221,
RPC `https://rpc.testnet-chain.genlayer.com`, symbol GEN.

### Getting test GEN (the hard part)

- The **official faucet** (testnet-faucet.genlayer.foundation, 100 GEN per
  claim, once a week) requires the recipient wallet to hold **at least
  0.01 ETH on Ethereum mainnet**. None of my wallets had that, so it
  rejected my claim.
- The **Caldera faucet** was dead (redirects to the Caldera homepage).
- What worked: the **Trivia Faucet**
  (genlayerlabs.github.io/trivia-faucet). Paste your wallet address, answer
  a GenLayer quiz question, an AI grades it 1–5 stars, **10 GEN per star**,
  max **5 answers per wallet per 24 hours**. One of my answers scored
  5 stars and paid **50 GEN**. Tips that mattered:
  - Check the faucet's displayed reserve **before** submitting — when the
    reserve is 0 the transaction reverts with
    `TriviaVault: insufficient reserve`, and the attempt is still consumed.
  - Write a thorough, accurate answer. Short or vague answers score low.
- My validator was created with a **10 GEN** self-stake. In Epoch Zero the
  42,000 GEN minimum is not enforced for registration, but a validator only
  gets active weight at 42,000 GEN — with 10 GEN mine has zero active weight
  for now. The realistic path to an active seat is the Foundation delegation
  after 30 counted days running on Clarke, not buying test GEN (there is no
  market for it).

The wizard then asks for the stake amount (I entered 10) and the operator
setup: choose **Create new operator account**, set an **operator password**
(different from the owner password — remember which is which), then identity:
moniker, email, GitHub. My validator was created at block 800319.

Back up the operator keystore too — the wizard exports it as a file:

```bash
cp /home/wsl/gyurand92 /mnt/c/Users/USER/genlayer-gyurand92-exported
cp /home/wsl/.genlayer/keystores/gyurand92.json /mnt/c/Users/USER/genlayer-gyurand92-keystore.json
```

Check your validator on-chain any time with:

```bash
genlayer staking validator-info 0x3ac6896E15d2F4ecc04393F9200D14eE573156Ec --network testnet-clarke
```

## 4. Download and verify the node (v0.6.1)

```bash
export version=v0.6.1
base=https://storage.googleapis.com/gh-af/genlayer-node/bin/amd64/${version}
curl -fI "${base}/genlayer-node-linux-amd64-${version}.tar.gz"
curl -fI "${base}/genlayer-node_${version}_SHA256SUMS"
curl -fI "${base}/genlayer-node_${version}_SHA256SUMS.sigstore.json"
wget "${base}/genlayer-node-linux-amd64-${version}.tar.gz"
wget "${base}/genlayer-node_${version}_SHA256SUMS"
wget "${base}/genlayer-node_${version}_SHA256SUMS.sigstore.json"
```

Verify the signature (needs `cosign` — I installed v3.1.6 from the Sigstore
GitHub releases) and the checksum. **If either fails, do not extract.**

```bash
cosign verify-blob --bundle "genlayer-node_${version}_SHA256SUMS.sigstore.json" --certificate-identity-regexp '^https://github\.com/genlayerlabs/genlayer-node/\.github/workflows/release-package\.yml@' --certificate-oidc-issuer https://token.actions.githubusercontent.com "genlayer-node_${version}_SHA256SUMS"
sha256sum -c "genlayer-node_${version}_SHA256SUMS" --ignore-missing
```

Download and check `install.sh` the same way, then install:

```bash
wget "${base}/install.sh"
chmod +x install.sh
./install.sh --install-dir /opt/genlayer-node/${version} --tarball genlayer-node-linux-amd64-${version}.tar.gz
```

**Two gotchas I hit:**

1. The install failed at the GenVM setup with `patchelf is not on PATH`.
   Fix: `sudo apt-get update && sudo apt-get install -y patchelf`, then
   re-run install.sh **with `--force`** (otherwise it refuses because the
   install dir is not empty).
2. Make the install editable without sudo afterwards:

```bash
sudo chown -R $USER:$USER /opt/genlayer-node/v0.6.1
cd /opt/genlayer-node/v0.6.1
```

## 5. Configure the node for Clarke

Download the Clarke protocol manifest:

```bash
mkdir -p configs/node
curl -fsSL https://docs.genlayer.com/validators/clarke.protocol-manifest.json -o configs/node/protocol-manifest.json
```

Set these 9 values in `configs/node/config.yaml` (the file ships with
`FILLME`/empty placeholders):

| Setting | Value |
|---|---|
| `rollup.genlayerchainrpcurl` | `https://rpc.testnet-chain.genlayer.com/` |
| `rollup.genlayerchainwebsocketurl` | `wss://rpc.testnet-chain.genlayer.com/` |
| `rollup.provider` | `conduit` |
| `consensus.consensusaddress` | `0xA79dA7c238905fD0F10298cD579B0733ad1B1d0E` |
| `consensus.chainid` | `4221` |
| `consensus.genesis` | `713692` |
| `node.network` | `clarke` |
| `node.validatorWalletAddress` | your validator wallet (mine: `0x3ac6896E15d2F4ecc04393F9200D14eE573156Ec`) |
| `node.operatorAddress` | your operator address (mine: `0xEb9DD460775F52646d0cD034bF4CEe6236c62C58`) |

`node.mode` is already `"validator"` in the shipped config.

**Two gotchas I hit:**

1. **YAML indentation.** The shipped file indents sub-keys with **2 spaces**.
   My first edit wrote them with 1 space and the config failed to load
   (`yaml.parser.ParserError ... expected <block end>`). Keep 2-space
   indentation everywhere.
2. **Operator address must be exactly 40 hex characters.** I once pasted a
   42-character value (a stray `0e` prefix) and doctor failed with
   `invalid operator address format`. Verify the address on-chain first
   (`genlayer staking validator-info ...` shows the real operator address).

## 6. Import the operator key and set up `.env`

```bash
read -rsp "Keystore password: " GENLAYERNODE_PASSWORD
export GENLAYERNODE_PASSWORD
install -d -m 700 ./data/node/keystore
install -m 600 /home/wsl/gyurand92 ./data/node/keystore/operator.json
```

(Use the **operator** keystore password here, not the owner one.)

Copy the example env file and fill in two keys — never put keys in
`config.yaml` or in a URL:

```bash
cp .env.example .env
chmod 600 .env
```

- `GENLAYERNODE_ROLLUP_GENLAYERCHAINRPCKEY` — a **Conduit** RPC key from
  app.conduit.xyz/rpc-keys. The free plan allows **1 key**; if you already
  have one, delete it before creating a new one. This key is what makes the
  WebSocket (`wss://rpc.testnet-chain.genlayer.com`) connect — without it,
  doctor fails with `401 Unauthorized` on the WebSocket check.
- `GEMINIKEY` — a **Google AI Studio** API key (aistudio.google.com/apikey).
  The node needs an LLM backend to vote on transactions; without one it
  votes Timeout on everything that needs an LLM.

Load the env file into your shell before running doctor or the node:

```bash
set -a; source .env; set +a
```

**LLM model gotcha:** the shipped config uses `gemini-2.5-flash`, which
Google has retired for new users (HTTP 404: "no longer available to new
users"). I changed the model name to `gemini-3.5-flash-lite` in
`./opt/genvm/v0.6.0-rc17/config/genvm-module-llm.yaml` and verified with a
direct API call that it responds.

## 7. Fund the operator wallet and run doctor

The operator pays gas for consensus duties. Doctor warns when it is empty,
and unpaid duties collect strikes that can eventually ban the validator.
I sent **5 GEN** from the owner wallet to the operator wallet via MetaMask
on Clarke (chain 4221) and verified the balance on-chain.

```bash
./bin/genlayernode doctor --config configs/node/config.yaml
```

What I saw: GenVM executors OK, consensus deployment OK (98 contracts match
the manifest), validator wallet and operator key OK, WebSocket connected,
LLM google reachable. Expected warnings you can live with:

- **Self-stake below minimum** (10 GEN vs 42,000 GEN) — expected in Epoch 0.
- **WebDriver** cannot reach `http://127.0.0.1:4444` or the test URL is
  blocked by the WebDriver's SSRF guard (`Blocked by SSRF guard: address not
  allowed` for `test-server.genlayer.com`). The healthcheck itself then
  restarts the container in a loop. This is a **warning, not a blocker** —
  doctor still ends with "All configuration checks passed!" WebDriver only
  matters for contracts that render web pages. I stopped the container and
  started the node first, and I am fixing WebDriver separately.
- **LLM: 1 of 4 backends usable** — no fallback if Gemini goes down. Fine
  for a testnet node.

## 8. Start the node

In a **new terminal tab** (a fresh shell, so reload the env and password):

```bash
cd /opt/genlayer-node/v0.6.1
set -a; source .env; set +a
read -rsp "Keystore password: " GENLAYERNODE_PASSWORD
export GENLAYERNODE_PASSWORD
./bin/genlayernode run -c $(pwd)/configs/node/config.yaml
```

The node runs in the foreground — **keep the tab open and the PC on**.
My node synced within minutes (2 blocks behind chain at first check) and
has stayed healthy since. The `Stale current epoch detected; reconciling
from chain` warnings that repeat in the log are normal in Epoch 0 (the
chain is at epoch 0 and nothing is finalised yet).

Verify health from another tab:

```bash
curl -s http://127.0.0.1:9153/health | head -c 500; echo
```

Healthy output shows `chain.rpc`, `chain.sync` and `chain.websocket` all
`"healthy"` with 0 failures.

## 9. Confirm on the Portal (and what "not confirmed" means)

My validator appears in the Portal's public Participants list
(portal.genlayer.foundation/validators/participants) with the correct
wallet, 10 GEN self-stake and operator name. But the dashboard step
"Verify a running testnet node" shows **RUNNING NODE NOT CONFIRMED** — and
that is **expected in Epoch Zero**: the Portal says "Monitoring paused
during Epoch Zero" and "Once the network begins, the Portal will monitor
your node's uptime and version to calculate your validator points."
Validator points are 0 until the network begins. Keep the node running so
you are ready when monitoring starts.

## Checklist

- [ ] WSL memory/swap configured, `wsl --shutdown` applied
- [ ] CLI installed, `genlayer --version` ≥ 0.40.1
- [ ] Wizard completed, owner + operator keystores backed up to C:
- [ ] Test GEN obtained (Trivia Faucet worked for me; official faucet needs 0.01 ETH on mainnet)
- [ ] Validator created, 10 GEN staked (Epoch Zero)
- [ ] Node v0.6.1 downloaded, cosign + checksum verified, installed
- [ ] Clarke manifest + 9 config values set, 2-space YAML indentation kept
- [ ] Operator keystore imported, operator wallet funded with 5 GEN
- [ ] `.env` with Conduit key + Gemini key, loaded into the shell
- [ ] LLM model switched to `gemini-3.5-flash-lite`
- [ ] Doctor passes ("All configuration checks passed!")
- [ ] Node running in the foreground, health endpoint all healthy
- [ ] PC stays on — uptime is what counts toward Foundation delegation

## Safety notes

- Never share a keystore file, a keystore password, an API key, or a seed
  phrase with anyone — including an AI assistant. Keys go in `.env`
  (mode 600), never in chat, screenshots, or `config.yaml`.
- This is a testnet. Never deposit real money for test GEN, and never sign
  a transaction outside a free test-token claim.

*Written from first-hand experience setting up validator "gyurand" on
Clarke, 1–3 December 2026. The official setup guide is at
docs.genlayer.com/validators/setup-guide — read it alongside this guide,
because versions and requirements change.*
