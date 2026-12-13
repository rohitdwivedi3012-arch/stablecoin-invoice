# Stablecoin invoice: prototype spec

Draft v0.1 · 13 December 2026 · This is a copy of the shared [Claude Doc version](https://claude.ai/artifact/CGMh2qmScpBLBV12vf2gqq)

## Summary

A one-weekend Python prototype in which a freelancer invoice is paid in test USDC and marked Paid by reading the public blockchain. It runs only on Base Sepolia, a test network, so no real money is ever involved.

1. A freelancer creates an **invoice** for an amount in USDC.
2. A client **pays** it by sending test USDC on Base Sepolia.
3. The app **watches the blockchain**. When a transfer of the exact invoice amount reaches the freelancer's address, it marks the invoice **Paid** and links to the public record.

The point it makes: the payment itself is the proof of settlement. No bank, card network or payment processor confirms it, and anyone can check it.

Status: draft v0.1, planning only. Code lives in [stablecoin-invoice on GitHub](https://github.com/rohitdwivedi3012-arch/stablecoin-invoice) (public).

## Goals and non-goals

The prototype exists to learn, to show and to have fun, and it must fit in one weekend.

**Goals**

- Learn how stablecoins move and settle by building something real.
- Finish with a GitHub repo, a README written to teach, and a 2-minute demo video.
- Keep it small enough to finish in one weekend.

**Left out on purpose**

- Real money or mainnet: testnet only.
- User logins or accounts.
- A real database: a JSON file is enough.
- Writing our own smart contract: we only use the existing USDC contract.
- Refunds, other currencies, or converting to and from real dollars.
- Browser wallets such as MetaMask, which need JavaScript (see Future ideas).
- A polished landing page, a possible follow-up.

## Stablecoins in one page

A stablecoin is a crypto token designed to stay worth $1, and paying with one is a transfer on a public blockchain.

- **USDC** is issued by Circle, which holds roughly $1 in cash or short-term US government bonds for each token.
- A USDC payment is an entry in a public, shared ledger. It settles in seconds, 24/7, across borders, and on networks like Base the fee is very low.
- Each transfer pays a small network fee called **gas**, in the network's own coin (ETH on Base). On a testnet, gas is free test ETH.
- A **testnet** is a practice copy of a blockchain where tokens have no value. Base Sepolia is Base's testnet.

|  | Bank transfer | USDC on Base |
| --- | --- | --- |
| Settlement time | Hours to days, business days only | Seconds, 24/7 |
| Who confirms it | The banks and the clearing system | The blockchain itself, visible to everyone |
| Reference or memo field | Yes | No: only from, to and amount |
| Can be reversed | Sometimes (chargebacks, recalls) | No |
| Proof of payment | A bank statement | A public transaction anyone can look up |

The trade-offs: payments cannot be reversed, there is no help desk, users must look after their own keys, and the rules depend on the country.

## User story

> As a freelancer, I create an invoice for $25. My client pays it in USDC. The invoice turns to **Paid** within seconds, and I can click through to a public record proving the money arrived.

## Decision log

All sixteen decisions are confirmed; the payment rules that follow from them are under Payment behaviour.

| Topic | Choice | Status |
| --- | --- | --- |
| Purpose | Learning, portfolio and fun | Confirmed |
| Money | Testnet only, no real funds | Confirmed |
| Payment story | Freelancer invoice, unpaid to paid | Confirmed |
| Time box | One weekend | Confirmed |
| Builder's background | COBOL, a little Python and C, no JavaScript | Confirmed |
| Language and screens | Python with Streamlit | Confirmed |
| Blockchain | Base Sepolia (testnet) | Confirmed |
| Wallets | Two test wallets. The client's private key sits in a local .env file and the app signs for the client; a real app would have the client sign in their own wallet. | Confirmed |
| Scope | Create invoice, pay it, detect Paid with an explorer link, show balances before and after | Confirmed |
| Deliverables | Repo, teaching README, 2-minute demo video | Confirmed |
| Landing page | Not this weekend | Confirmed |
| Matching payments to invoices | Unique amount per invoice plus scanning the blockchain | Confirmed |
| Blockchain connection | Base's free public endpoint, sepolia.base.org | Confirmed |
| Python version | Python 3.14 in a project virtual environment; 3.15 cannot install web3 because its dependency ckzg has no Windows build for 3.15 yet | Confirmed |
| Repo | GitHub repo is the project home; public only after a check that no keys were ever saved in it | Confirmed |
| How we work | Claude writes the code in small explained steps; the builder runs each step and does the faucet steps | Confirmed |

## Architecture

A small Python app on the laptop talks to the Base Sepolia testnet through a public RPC endpoint; the USDC contract on that chain is the source of truth.

![Architecture: browser, the Python app on your laptop, the Base Sepolia testnet with the USDC contract and public RPC, and the BaseScan explorer](docs/architecture.png)

The app sends the client's payment and reads USDC Transfer events from the same chain to mark invoices Paid; BaseScan shows that record to anyone.

| File | What it does |
| --- | --- |
| app.py | The Streamlit screens |
| chain.py | Everything that touches the blockchain: connect, read balances, send USDC, scan for incoming transfers |
| invoices.py | Create, load and save invoices in invoices.json, and pick unique amounts |
| make_wallets.py | One-time helper that creates the two test wallets and prints what goes in .env |
| .env | Secrets and settings, never committed |
| .env.example | The same keys with blank values, safe to commit |
| requirements.txt | web3>=8, streamlit, python-dotenv |

| Fixed value | Setting |
| --- | --- |
| Chain ID | 84532 (Base Sepolia) |
| USDC contract | `0x036CbD53842c5426634e7929541eC2318f3dCF7e`, from Circle; check against Circle's docs before use |
| USDC decimals | 6, so 1 USDC = 1,000,000 units |
| Explorer | `sepolia.basescan.org/tx/<hash>` |

The app never needs the freelancer's private key, because receiving money requires no signature.

## Matching payments to invoices

Each invoice asks for a unique amount, and the app marks it Paid when a transfer of exactly that amount reaches the freelancer. A USDC transfer has no reference field, only from, to and value, so the amount itself carries the reference.

**Unique amount**

- The freelancer enters a base amount, for example 25.00.
- The app adds 1 to 999 micro-units (each 0.000001 USDC), chosen so no other open invoice for that address has the same amount. Example: **25.000137 USDC**.
- The client pays exactly that amount; the extra costs less than a tenth of a cent.

**Detection**

1. When an invoice is created, save the current block number as its start block.
2. To check it, ask the blockchain for USDC Transfer events sent to the freelancer's address since that block. Ask in chunks, because the public endpoint limits how much one request returns.
3. A transfer whose value equals the invoice amount exactly marks it Paid, saving the transaction hash, sender, block and time.

The invoice is paid because the blockchain says so, whichever wallet sent the money. The app's Pay button is only a convenience: any wallet paying the exact amount turns the invoice Paid.

Money is never a float. Amounts are stored as whole units (25000137) and shown as fixed decimals (25.000137), like a COBOL PIC 9(n)V9(6) field.

## Data model

Invoices live as a list in a local invoices.json file, one record per invoice.

| Field | Type | Example |
| --- | --- | --- |
| id | string | INV-0001 |
| created_at | ISO time | 2026-12-13T10:15:00Z |
| description | string | Logo design |
| base_amount | decimal string | "25.00" |
| amount_units | integer | 25000137 |
| amount_display | decimal string | "25.000137" |
| payee | address | 0xFreelancer… |
| start_block | integer | 19876543 |
| status | unpaid or paid | paid |
| paid_tx_hash | string or null | 0xabc… |
| paid_from | address or null | 0xClient… |
| paid_block | integer or null | 19876560 |

## Screens

One Streamlit page holds three sections.

1. **Wallets:** client and freelancer addresses, each linked to the explorer, with their ETH (for gas) and USDC balances and a refresh button.
2. **New invoice:** description and amount fields; Create shows the unique amount to pay.
3. **Invoices:** a table of ID, description, amount, status and payment link. Each unpaid invoice has two buttons:
   - **Pay as client** sends the exact amount from the client wallet, waits until it is in a block, then shows the explorer link.
   - **Check payment** scans the blockchain as described above and updates the status.

## Setup

Setup takes four steps, and only the client wallet needs funding; the freelancer can receive while empty.

1. Create the project virtual environment with Python 3.14 (`py -3.14 -m venv .venv`), activate it, and install `web3>=8`, `streamlit` and `python-dotenv`.
2. Run `make_wallets.py` once and copy its output into `.env`.
3. Fund the client wallet:
   - **Test ETH** for gas from [QuickNode's Base faucet](https://faucet.quicknode.com/base), which works for brand-new wallets. Backup: the Coinbase Developer Platform faucet. [Alchemy's faucet](https://alchemy.com/faucets/base-sepolia) needs the wallet to hold real ETH, so it will not work.
   - **Test USDC** from Circle's faucet at faucet.circle.com, choosing Base Sepolia. Sources disagree on 10 or 20 USDC per request; either is enough.
4. Run `streamlit run app.py`.

The `.env` file holds three values:

```
RPC_URL=https://sepolia.base.org
CLIENT_PRIVATE_KEY=0x...        # test wallet only, never reuse on a real network
FREELANCER_ADDRESS=0x...        # the app only needs the address to watch for payments
```

## Security rules

Test keys stay out of Git and never touch real money.

- Testnet only. The test keys must never hold real funds or be reused anywhere else.
- `.env` is in `.gitignore` from the very first commit.
- Before the repo goes public, the whole commit history is checked for anything that looks like a private key.
- The README says plainly that a private key inside the app is a demo shortcut, and why real apps avoid it.

## Weekend plan

Saturday builds the blockchain pieces; Sunday joins them into the app and produces the write-up.

1. **Saturday morning:** set up the virtual environment, create the wallets and fund the client. Done when both balances show on BaseScan.
2. **Saturday morning:** `chain.py` connects and reads balances. Done when a script prints ETH and USDC balances.
3. **Saturday afternoon:** `chain.py` sends USDC from client to freelancer. Done when the transfer shows on BaseScan.
4. **Saturday afternoon:** `invoices.py` creates and saves invoices with unique amounts. Done when `invoices.json` holds a valid invoice.
5. **Sunday morning:** `chain.py` scans Transfer events and matches invoices. Done when a paid invoice is detected automatically.
6. **Sunday morning:** `app.py` builds the Streamlit screens. Done when the whole flow works in the browser.
7. **Sunday afternoon:** the teaching README with a diagram, and the 2-minute video. Done when both are ready.

## Acceptance criteria

The prototype is done when all eight checks pass.

- [ ] Creating an invoice for 25.00 gives a unique amount such as 25.000137, saved in `invoices.json`.
- [ ] Two open invoices never share the same amount.
- [ ] Pay as client sends exactly that amount, and its explorer link opens the transfer on BaseScan.
- [ ] Check payment turns the invoice Paid and saves the transaction hash, sender and block.
- [ ] A transfer of a different amount does not mark the invoice Paid.
- [ ] Balances before and after match the amount paid; only the client's ETH drops, by the gas fee.
- [ ] `.env` is not in the repo or its history.
- [ ] The README explains stablecoins, settlement versus a bank transfer, the matching approach, the trade-offs and what was learned.

## Payment behaviour

Four rules decide what the app shows once money moves; one fact is still to be looked up during the build.

| Rule | Decision |
| --- | --- |
| Finality | An invoice is Paid as soon as its transfer is in a block (about 2 seconds on Base). The README notes that real systems often wait for more blocks. |
| Wrong amounts | Only an exact match marks an invoice Paid. Any other incoming transfer is listed under Unmatched transfers. No partial payments, no automatic refunds. |
| Expiry | Unpaid invoices never expire this weekend. |
| Checking | The page checks every 5 seconds while it is open, and each unpaid invoice also has a Check payment button. |

- [ ] **Endpoint limits:** the largest block range one log request may cover on sepolia.base.org, to be looked up during the build.

## Future ideas

These come after the weekend, if the prototype works.

- Let the client pay from their own browser wallet such as MetaMask, which is real self-custody; needs a small JavaScript front end.
- A new receiving address per invoice, the way payment companies match payments.
- Gasless payments with USDC's transferWithAuthorization (EIP-3009): the client signs a message and someone else pays the gas.
- A polished landing page for the portfolio.
- A write-up of what would change before real money: compliance, key management and monitoring.

## Sources

- [Circle: USDC on test networks](https://developers.circle.com/docs/usdc-on-testnet)
- [Circle: USDC contract addresses](https://developers.circle.com/stablecoins/usdc-contract-addresses)
- [BaseScan: USDC on Base Sepolia](https://sepolia.basescan.org/token/0x036cbd53842c5426634e7929541ec2318f3dcf7e)
- [Base docs: network faucets](https://docs.base.org/chain/network-faucets)
- [QuickNode Base faucet](https://faucet.quicknode.com/base)
- [web3 on PyPI](https://pypi.org/project/web3/)
