# Picking up where we left off

On Medium: https://polkadex.medium.com/picking-up-where-we-left-off-fca450afb0eb

![Polkadex, two years on: picking up where we left off. In November 2024 we promised the move to Hyperbridge and the return of the December 2024 balances. Today the Hyperbridge runtime is up for an on-chain vote, and the balance return vote is next.](https://cdn-images-1.medium.com/max/1024/1*TLDG47l6BqnD7ToF52VdnA@2x.png)

Our [last post here](https://polkadex.medium.com/introducing-polkadex-2-0-a-new-era-with-hyperbridge-integration-30b547f8dba0), on 26 Nov 2024, made two promises. Polkadex would not renew its Polkadot parachain slot and would move to Hyperbridge instead. And anyone who missed the 15 Dec withdrawal deadline would not lose their tokens.

We said Q1 2025. It took much longer, and we went quiet while it did. That’s on us. Here is where both stand today, and what we rebuilt on the way.

## The move to Hyperbridge: up for vote

**What we promised:** to leave our parachain slot when it ended on 19 Dec 2024, and move Polkadex to Hyperbridge.  
**Where it stands:** the Hyperbridge runtime is built, tested and in front of token holders.

Runtime 394 adds Hyperbridge to Polkadex. PDEX and other tokens will move to and from Ethereum, and both sides check every transfer with finality proofs. We tested it end to end on our public testnet, including a 96-hour soak in which every test transfer arrived.

It is now up for an on-chain vote. Passing it enacts the runtime. Bridging then opens step by step, with fees set by governance. Validators need no new node, and staked PDEX can vote.

**Vote by Wed 18 Nov, 10:00 UTC:** [explorer.polkadex.ee/democracy](https://explorer.polkadex.ee/democracy). [What 394 does, in plain words.](https://github.com/Polkadex-Substrate/polkadex-node/blob/docs/runtime-394/docs/runtime-394.md)

## The December 2024 balances: coming back next

**What we promised:** if you missed the 15 Dec 2024 withdrawal deadline, you would not lose your tokens.  
**Where it stands:** the ledger is recovered and published, and the return vote comes right after 394.

When the orderbook paused in December 2024, user balances stayed inside it. We recovered its full ledger from 14 Dec 2024, checked it against the hash stored on chain, and [published it on GitHub](https://github.com/Polkadex-Substrate/polkadex-node/releases/tag/orderbook-ledger-2024-12-14), masked, so every holder can find their line.

Right after the 394 vote, those balances go back to their owners through their own on-chain vote. Before that vote opens, we will publish how to check your payment.

## What we rebuilt on the way

- **Security first.** A full audit of the runtime, with every finding fixed. Runtime 392 removed the retired orderbook and rewards modules, so their code no longer runs on the chain.
- **A modern node.** v7.0.0 shipped on 14 Oct as packaged builds with published checksums. Later releases cut database logs from tens of GB a day to about 1 GB, added a second bootnode, and in v7.1.0 added what the bridge relayer needs.
- **Two upgrades, both by referendum.** Runtime 392, live since 29 Oct, moved Polkadex to polkadot-sdk stable2512 and moved staking to holds. Runtime 393, live since 5 Nov, lets staked PDEX vote again. Lego, a long-time validator, found the voting issue that 393 fixed.
- **One explorer for everything.** On [explorer.polkadex.ee](https://explorer.polkadex.ee) you vote from a referendum’s own page and discuss it there, stake from your phone with Nova Wallet, pick validators with filters, see why any PDEX is locked and unlock it, and run a multisig.

## What comes next

- The runtime 394 vote, open now.
- The balance return vote, right after it.
- The PDEX/USDT swap, once cross-chain is live.
- The new orderbook: its design paper and open code, then an external audit before any mainnet funds.
- A proposal on PDEX supply, discussed in the open before any vote.

## Follow along

We post a weekly update every Friday on X [@polkadex](https://x.com/polkadex), [Discord](https://discord.gg/cYzBHUF6U) and in [Telegram](http://t.me/Polkadex). Every vote lives at [explorer.polkadex.ee/democracy](https://explorer.polkadex.ee/democracy), the code at [github.com/Polkadex-Substrate](https://github.com/Polkadex-Substrate), and the roadmap at [polkadex.ee/roadmap](https://polkadex.ee/roadmap).

**We ship. You vote.**
