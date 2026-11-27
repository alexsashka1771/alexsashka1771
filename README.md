# Software engineering portfolio

**English** · [Русский](README.ru.md)

Windows and web applications in C#, TypeScript, Python and PHP, covering commerce, financial workflows, interactive editors and developer tools.

## Replay Board

**Video demo · 33 seconds · no audio.** Watch a diagram take shape in the editor, then rewind the recording and inspect a block while playback is paused.

https://github.com/user-attachments/assets/00e96ca7-c86f-42ee-b5ba-213429257a54

## Public projects

| Project | Stack | What it does |
| --- | --- | --- |
| [Desktop Inventory](https://github.com/alexsashka1771/desktop-inventory) | C# · .NET 10 · WPF · MVVM · SQLite | A Windows application for inspecting installed wallet software and browser extensions through non-sensitive metadata. The scan produces software names, versions, browser/profile labels and source-supplied installation dates, with inspectable evidence for each finding. |
| [Atelier](https://github.com/alexsashka1771/commerce-atelier) | Next.js 16 · React 19 · TypeScript · SQLite · Stripe test adapter | A clothing store with an editorial desktop storefront and a working operations admin. Products, variants, galleries, stock and orders are backed by SQLite; checkout recalculates prices on the server and reserves stock transactionally. |
| [Stake Pilot](https://github.com/alexsashka1771/stake-pilot) | TypeScript · Node.js 24 · grammY · ethers · SQLite | A Telegram bot and desktop workspace sharing an exact-unit staking intent engine. The runnable demo separates preparation, review and confirmation, persists the ledger and delivers durable notifications. EVM wallet ownership verification and unsigned testnet payload preparation form a separate optional path. |
| [Consent Ledger](https://github.com/alexsashka1771/consent-ledger) | Python 3.11 · FastAPI · SQLite · Fernet · HMAC | An account-history integration sandbox with a complete consent lifecycle. A synthetic provider demonstrates OTP login, scoped balance/UPI/history reads, encrypted session tokens, pagination, revocation and signed event delivery without accessing a real financial account. |
| [Escrow Workbench](https://github.com/alexsashka1771/escrow-workbench) | PHP 8.2+ · PDO SQLite · BTC/XMR exact units · State machine | A Bitcoin/Monero escrow workflow engine with a desktop settlement desk. The local sandbox makes funding, confirmation thresholds, buyer release, disputes, freezes and payout reconciliation executable and inspectable. |
| [Chain Desk](https://github.com/alexsashka1771/chain-desk) | React · TypeScript · Vite · ethers · Solana web3.js | A multi-chain portfolio terminal with precise asset units and a separate live read-only mode. The deterministic sandbox has two independent accounts, persisted activity and reviewable staking intents; optional injected EVM/Phantom connections read public native balances. |

## Private projects

| Project | Stack | What it does |
| --- | --- | --- |
| CodeHead | Python · FastAPI · PostgreSQL · React · Three.js | A local 3D workspace for software delivery workflows. Its demo saves queued tasks, author approvals, QA results and repair history. |
| VK Content Studio | TypeScript · React · Express · SQLite · VK API | A web editor and VK bot for generating posts, creating branded covers and saving drafts. Publishing requires confirmation. |
| [Replay Board](#replay-board) | React · TypeScript · Vite · SVG · IndexedDB | A whiteboard studio for recording edits and playing them back on a timeline. Viewers can pause, seek and explore the diagram. Drafts autosave in the browser. |

## Engineering work

- Money and assets: exact base units, transactions, idempotency and concurrency guards.
- Access: session ownership, consent, signatures, data minimization and revocation.
- Reliability: business-invariant tests, isolated HTTP scenarios, browser checks and CI.
- Interfaces: distinct visual systems for the storefront, desktop inspector and financial tools.

## Reviewing the portfolio

Public project READMEs include setup instructions, demo scenarios and requirements audits with verification results and integration status.
