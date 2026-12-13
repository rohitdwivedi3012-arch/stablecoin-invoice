# Stablecoin Invoice: prototype spec

**Status:** Draft v0.1, 13 December 2026. Nothing is built yet.
**Type:** A passion project for learning, for a portfolio and for fun.
**Network:** Base Sepolia, a **test network**. No real money is used, ever.

---

## 1. Summary

A small Python app that shows how a stablecoin payment works from start to finish:

1. A freelancer creates an **invoice** for an amount in USDC.
2. A client **pays** it by sending test USDC on the Base Sepolia blockchain.
3. The app **watches the blockchain**. When a transfer of the exact invoice amount arrives at the freelancer's address, it marks the invoice **Paid** and links to the transfer on the public block explorer.

The point it makes: **the payment itself is the proof of settlement.** No bank, card network or payment processor confirms it. Anyone can check it on the public blockchain.

## 2. Goals and non-goals

### Goals
- Learn how stablecoins move and settle by building something real.
- Finish with something to show: a GitHub repo, a README written to teach, and a 2-minute demo video.
- Have fun. Keep it small enough to finish in **one weekend**.

### Non-goals (left out on purpose)
- Real money or mainnet. Testnet only.
- User logins or accounts.
- A real database. A JSON file is enough.
- Writing our own smart contract. We only use the existing USDC contract.
- Refunds, other currencies, or converting to and from real dollars.
- Browser wallets such as MetaMask. They need JavaScript and are listed in Future ideas.
- A polished landing page. It's a possible follow-up, see Future ideas.

## 3. Background: stablecoins in one page

- A **stablecoin** is a crypto token designed to stay worth $1. **USDC** is issued by Circle, which holds roughly $1 in cash or short-term US government bonds for each token in circulation.
- A USDC payment is a **transfer on a blockchain**: an entry in a public, shared ledger that everyone can read. It settles in seconds, 24/7, across borders, and on networks like Base the fee is very low.
- Each transfer pays a small network fee called **gas**, in the network's own coin (ETH on Base). On a testnet, gas is free test ETH.
- **Trade-offs compared with a bank transfer:** payments can't be reversed, there's no help desk, users must look after their own keys, and the rules depend on the country.
- A **testnet** is a practice copy of a blockchain where the tokens have no value. Base Sepolia is Base's testnet.

### How it compares with a bank transfer

| | Bank transfer | USDC on Base |
|---|---|---|
| Settlement time | Hours to days, business days only | Seconds, 24/7 |
| Who confirms it | The banks and the clearing system | The blockchain itself, visible to everyone |
| Reference / memo field | Yes | **No.** A transfer only records *from, to and amount* (see §7) |
| Can be reversed | Sometimes (chargebacks, recalls) | No |
| Proof of payment | A bank statement | A public transaction anyone can look up |

## 4. User story

> As a freelancer, I create an invoice for $25. My client pays it in USDC. The invoice turns to **Paid** within seconds, and I can click through to a public record proving the money arrived.

## 5. Decision log

From the "grill me" planning session.

### Confirmed

| # | Decision | Choice |
|---|---|---|
| 1 | Purpose | Learning + portfolio + fun |
| 2 | Money | Testnet only, no real funds |
| 3 | Payment story | Freelancer invoice (unpaid → paid) |
| 4 | Who holds funds | Self-custody in spirit, adapted in #9 |
| 5 | Time box | One weekend |
| 6 | Builder's background | COBOL, a little Python and C. No JavaScript. |
| 7 | Language and UI | Python + Streamlit |
| 8 | Blockchain | Base Sepolia (testnet) |
| 9 | Wallets | Two test wallets (client and freelancer). The client's private key sits in a local `.env` file and the app signs for the client. The README states that a real app would have the client sign in their own wallet. |
| 10 | Scope | Create invoice, pay it, detect Paid with an explorer link, show balances before and after. Everything else is out (see §2). |
| 11 | Deliverables | A repo, a README written to teach, and a 2-minute demo video |
| 12 | Landing page | Not this weekend. Maybe later. |

### Proposed, waiting for the builder's OK

| # | Decision | Proposed choice |
|---|---|---|
| 13 | Matching payments to invoices | Unique amount per invoice + watching the blockchain (see §7) |
| 14 | Blockchain connection | Base's free public endpoint `https://sepolia.base.org` |
| 15 | Python version | Python 3.14 in a project virtual environment. 3.15 can't install `web3`: its dependency `ckzg` has no Windows build for 3.15 yet. |
| 16 | Repo | This repo is the project home. It becomes public only after a check that no keys were ever saved in it. |
| 17 | How we work | Claude writes the code in small steps and explains each one. The builder runs each step and does the faucet steps. |

## 6. Architecture

```mermaid
flowchart LR
    U[Freelancer / client<br/>in the browser] --> S[Streamlit app<br/>app.py]
    S --> I[(invoices.json)]
    S --> C[chain.py<br/>web3.py]
    C -- "send USDC transfer<br/>(signed with client key)" --> R[Base Sepolia RPC<br/>sepolia.base.org]
    C -- "read balances and<br/>Transfer events" --> R
    R --> B[(Base Sepolia blockchain<br/>USDC contract)]
    S -. "link" .-> E[BaseScan explorer]
```

### Files (planned)

| File | What it does |
|---|---|
| `app.py` | The Streamlit screens (see §9) |
| `chain.py` | Everything that touches the blockchain: connect, read balances, send USDC, scan for incoming transfers |
| `invoices.py` | Create, load and save invoices in `invoices.json`, and pick unique amounts |
| `make_wallets.py` | One-time helper that creates the two test wallets and prints what to put in `.env` |
| `.env` | Secrets and settings. **Never committed** (listed in `.gitignore`). |
| `.env.example` | The same keys with blank values, safe to commit |
| `requirements.txt` | `web3>=8`, `streamlit`, `python-dotenv` |

### Fixed values

| Name | Value |
|---|---|
| Chain ID | `84532` (Base Sepolia) |
| USDC contract | `0x036CbD53842c5426634e7929541eC2318f3dCF7e` (from Circle; check against Circle's docs before use) |
| USDC decimals | `6`, so 1 USDC = 1,000,000 units |
| Explorer | `https://sepolia.basescan.org/tx/<hash>` |

### `.env` contents

```
RPC_URL=https://sepolia.base.org
CLIENT_PRIVATE_KEY=0x...        # test wallet only, never reuse on a real network
FREELANCER_ADDRESS=0x...        # the app only needs the address to watch for payments
```

The app never needs the freelancer's private key, because receiving money doesn't require signing anything. `make_wallets.py` still prints it once so it can be stored safely, outside the repo.

## 7. Matching payments to invoices (proposed)

**The problem:** a USDC transfer has no reference field. It only records `from`, `to` and `value`.

**The approach:** every invoice gets a **unique amount**.

- The freelancer enters a base amount, for example `25.00`.
- The app adds a random number of **micro-units** between 1 and 999 (each worth 0.000001 USDC), picked so that no other open invoice for that address has the same amount. Example: **25.000137 USDC**.
- The client is asked to pay exactly that amount. It costs them less than a tenth of a cent extra.

**Detection:**
1. When an invoice is created, save the current block number as `start_block`.
2. To check an invoice, ask the blockchain for USDC `Transfer` events where `to = FREELANCER_ADDRESS`, starting at `start_block`. Ask in chunks of blocks, because the public endpoint limits how much one request can return. Exact limit to be checked.
3. If a transfer's `value` equals the invoice's amount in units **exactly**, mark the invoice **Paid** and save the transaction hash, sender, block number and time.

**Why this matters:** the invoice is paid because the blockchain says so, whichever wallet sent the money. The "Pay" button in the app is only a convenience: paying from any other wallet with the exact amount would also turn the invoice Paid.

**Money is never a float.** Amounts are stored as whole numbers of units (`25000137`) and shown as fixed decimals (`25.000137`), like a COBOL `PIC 9(n)V9(6)` field. Python's `Decimal` handles the conversion.

## 8. Data model

`invoices.json` holds a list of invoices:

| Field | Type | Example |
|---|---|---|
| `id` | string | `INV-0001` |
| `created_at` | ISO time | `2026-12-13T10:15:00Z` |
| `description` | string | `Logo design` |
| `base_amount` | decimal string | `"25.00"` |
| `amount_units` | integer | `25000137` |
| `amount_display` | decimal string | `"25.000137"` |
| `payee` | address | `0xFreelancer...` |
| `start_block` | integer | `19876543` |
| `status` | `unpaid` / `paid` | `paid` |
| `paid_tx_hash` | string or null | `0xabc...` |
| `paid_from` | address or null | `0xClient...` |
| `paid_block` | integer or null | `19876560` |

## 9. Screens

One Streamlit page with three sections:

1. **Wallets:** client and freelancer addresses (each linked to the explorer), with their **ETH** (for gas) and **USDC** balances and a refresh button.
2. **New invoice:** fields for description and amount. Pressing *Create* shows the unique amount to pay.
3. **Invoices:** a table with ID, description, amount, status and a payment link. Each unpaid invoice has:
   - **Pay as client:** sends the exact USDC amount from the client wallet, waits until the blockchain includes the transfer, then shows the explorer link.
   - **Check payment:** scans the blockchain as described in §7 and updates the status.

## 10. Setup (planned)

1. Create the project virtual environment: `py -3.14 -m venv .venv`, then `.venv\Scripts\activate`, then `pip install -r requirements.txt`.
2. Run `python make_wallets.py` and copy the output into `.env`.
3. Fund the **client** wallet only:
   - **Test ETH** for gas from QuickNode's Base faucet, which works for brand-new wallets. Backup: the Coinbase Developer Platform faucet. Alchemy's faucet won't work because it requires the wallet to hold real ETH.
   - **Test USDC** from Circle's faucet at `faucet.circle.com`, choosing Base Sepolia. Sources disagree on 10 or 20 USDC per request; either is enough.
4. Run `streamlit run app.py`.

## 11. Security rules

- Testnet only. The test keys must never hold real funds or be reused anywhere else.
- `.env` is in `.gitignore` from the very first commit.
- Before the repo is made public, check the whole commit history for anything that looks like a private key.
- The README explains plainly that keeping a private key in the app is a demo shortcut, and why real apps don't do it.

## 12. Weekend plan

| When | Step | Done when |
|---|---|---|
| Sat AM | Set up the virtual environment, create the wallets, fund the client from faucets | Both balances visible on BaseScan |
| Sat AM | `chain.py`: connect and read balances | A script prints ETH and USDC balances |
| Sat PM | `chain.py`: send USDC from client to freelancer | A transfer shows up on BaseScan |
| Sat PM | `invoices.py`: create and save invoices with unique amounts | `invoices.json` gets a valid invoice |
| Sun AM | `chain.py`: scan Transfer events and match invoices | A paid invoice is detected automatically |
| Sun AM | `app.py`: the Streamlit screens | The whole flow works in the browser |
| Sun PM | README (teaching write-up + diagram) and the 2-minute video | Deliverables ready |

## 13. Acceptance criteria

- [ ] Creating an invoice for `25.00` gives a unique amount such as `25.000137`, saved in `invoices.json`.
- [ ] Two open invoices never share the same amount.
- [ ] Pressing **Pay as client** sends exactly that amount, and the explorer link opens the transfer on BaseScan.
- [ ] Pressing **Check payment** turns the invoice **Paid** and saves the transaction hash, sender and block.
- [ ] A transfer of a different amount does **not** mark the invoice paid.
- [ ] Balances before and after match the amount paid. Only the client's ETH goes down, by the gas fee.
- [ ] `.env` is not in the repo or its history.
- [ ] The README explains stablecoins, settlement vs. bank transfer, the matching trick, the trade-offs and what was learned.

## 14. Open questions (next planning round)

1. **When is a payment final?** Mark Paid as soon as the transfer appears in a block, or wait a few more blocks first?
2. **Wrong amounts:** what should happen with underpayment, overpayment, or a second payment of the same invoice? Proposed: ignore any transfer that isn't an exact match and show "unmatched transfers" separately.
3. **Expiry:** should unpaid invoices expire, so their unique amounts can be reused?
4. **Checking for payments:** a manual *Check payment* button, or automatic checks every few seconds?
5. **Public endpoint limits:** the largest block range one `get_logs` request can cover on `sepolia.base.org`. This is a fact to look up during the build.

## 15. Future ideas (after the weekend)

- Let the client pay from their **own browser wallet** (MetaMask and similar), which is real self-custody. Needs a small JavaScript front end.
- A **new receiving address per invoice**, which is how real payment companies match payments.
- **Gasless payments** using USDC's `transferWithAuthorization` (EIP-3009): the client signs a message and someone else pays the gas.
- A polished **landing page** for the portfolio.
- A write-up on what would change before using real money: compliance, key management and monitoring.
