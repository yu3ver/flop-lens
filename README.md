![FLOP Lens cover](assets/flop-lens-cover.png)

# FLOP Lens

**A FLOP wallet explorer with an optional local Testnet Studio.**

[Open the live MVP](https://flop-lens.vercel.app) · [About the project](https://flop-lens.vercel.app/about)

FLOP Lens makes public FLOP accounts and compute channels easier to inspect. Enter an SS58 address to see finalized balances and indexed history, inspect channel evidence, and check miner terms. In an explicitly enabled local mode, the same interface can run signed-offer Testnet sessions and recover eligible escrow while wallet files stay on your computer.

## Why this exists

The project takes inspiration from the clarity of wallet dashboards such as DeBank, but focuses specifically on FLOP. It is an independent community experiment built for fun and to learn what a useful FLOP wallet interface could look like.

This is not an official FLOP Labs product.

## What works today

- **Public wallet lookup** with no wallet connection required.
- **Finalized on-chain data** for free and reserved balances, nonce, block and genesis.
- **Indexed activity** from FLOPScan with links to transaction proofs.
- **Browser-specific watchlists and groups** stored in Supabase without user accounts.
- **Funding signals** based only on loaded transactions, not automatic accusations of common ownership.
- **Compute-channel inspection** for escrow, expiry, participants, transcript status and FLOPScan proofs.
- **Channel deep links, refresh and recovery status** for saving a channel and checking ack deadlines and refund eligibility.
- **Read-only miner preflight** with public offers, current quotes, fee-gated terms status, runtime-aware fee-limit warnings, capacity, free slots and a fresh readiness challenge.
- **Local Testnet Studio** with chain-verified signed offers, exact escrow selection, explicit paid confirmation and no automatic force-open or retry.
- **Durable session journals** for prepared channel IDs, verified replies, settlement references and escrow recovery.
- **Persistent navigation** with the last wallet address and channel ID stored locally in the browser.
- **Responsive interface** with reduced-motion support and a custom FLOP favicon.

## How to use

- **Inspect a wallet:** open Portfolio, enter a public SS58 address and select View wallet. Balances come from finalized Testnet state; indexed history appears separately.
- **Inspect a channel:** open Channels, enter a 32-byte channel ID starting with 0x and select View channel. The app saves the last channel and adds a shareable ?channel= link.
- **Refresh a channel:** select Refresh channel to read its latest finalized escrow, state, expiry, transcript evidence, ack deadline and recovery eligibility without entering the ID again.
- **Check session terms:** select Check current terms to read the miner’s public offer, current escrow quote, fee multiplier, capacity, free slots and readiness. Terms fit only when the fee is within the runtime default limit. This never opens a channel or spends FLOP.
- **Organize wallets:** create a group under Groups, then use Add wallet. Watchlists are separated by a random browser workspace, with no user account required.
- **Use Testnet Studio locally:** in a local app checkout run `npm run build` and `npm run studio`, open `http://localhost:3000`, then select Studio. Load candidates, verify offers, choose exact escrow and confirm one paid session. The selected offer is pinned by nonce and signature.

## Performance and reliability

- HTTP RPC instead of a new WebSocket connection for every lookup.
- Reused Polkadot API initialization in warm server instances.
- Short-lived server caching and deduplication of identical requests.
- Balance and history load separately, so a slow indexer does not block the account balance.
- Stale responses remain available while fresh data is being fetched.

## Stack

- Next.js
- React
- TypeScript
- Polkadot API
- FLOP SDK and a local Node.js session runner
- Supabase
- Vercel
- FLOPScan

## Project status

FLOP Lens is an MVP under active development and currently targets **FLOP Testnet only**. The hosted app is read-only. Paid operations are available only in the explicitly enabled loopback Studio and require user confirmation. Interfaces, data availability and behavior may change as the network evolves.

The ownership-signature flow is implemented, but still needs end-to-end validation with Polkadot.js, Talisman and SubWallet. Groups are browser-specific watchlists; there are no individual user accounts yet.

## Privacy and safety

- The hosted app requests no seed phrases or private keys and broadcasts no transactions.
- Local Studio reads the configured wallet only on the user's computer; secrets are never returned to the browser or written to journals.
- Only the last public wallet address, channel ID and a random browser workspace ID are stored in `localStorage`.
- Local paid actions require explicit confirmation and use exact signed offers without automatic retries.
- Group signals support review and do not prove common ownership.

## Source code

This repository is a public project page for the live application, screenshots and release notes. The application source code is not currently published.

## Official FLOP resources

- [FLOP Network](https://flop.network)
- [FLOPScan Testnet](https://testnet.flopscan.io)
- [FLOP Labs on GitHub](https://github.com/flop-labs)
- [FLOP Network repository](https://github.com/flop-labs/network)

## Author

Built by [yu3ver](https://github.com/yu3ver) as a small experiment for the FLOP community.

## License

All rights reserved. No open-source license is granted at this time.
