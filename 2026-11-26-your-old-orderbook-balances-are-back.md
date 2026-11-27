# Your old orderbook balances are back

On Medium: https://polkadex.medium.com/your-old-orderbook-balances-are-back-0f3512330854

*823 addresses, one block, there is no need to claim.*

![Paid: your old orderbook balances are back](images/2026-11-26-balances-back.png)

On Monday 23 November, block 13,518,985 sent the December 2024 orderbook balances back to the addresses that held them. 823 addresses got their tokens in one block. Nobody had to claim or sign anything. Referendum 39 approved it with 100% aye.

Our post of 26 Nov 2024 promised that anyone who missed the withdrawal deadline would not lose their tokens. Here is how the balances got back, what was paid, and how to check your own line.

## Two years, in short

- **December 2024.** The orderbook went offline as we left our Polkadot parachain slot. Balances that were still on it stayed inside it.
- **May 2026.** Someone tried to sweep the pooled balances. The sweep failed at the dead bridge, so the funds never left Polkadex.
- **August and October 2026.** Council motions froze the account that received the sweep, so nothing could move until token holders decided.
- **5 October 2026.** We published the full orderbook ledger of 14 Dec 2024 on GitHub, masked, after checking it against the hash stored on chain. Every holder could find their line.
- **20 to 23 November 2026.** Referendum 39 put the return to a vote. It passed, and the chain ran the payout on its own.

## One call, one block

The return is a single on-chain call with 1,825 transfers, built from the published ledger and the chain’s own state. Before the vote we ran it on a copy of mainnet with runtime 394, through a referendum, exactly as it would run for real. Every transfer landed with the exact amount.

Two safety steps came first. Council motion 144 moved the freezer role of the eleven returned assets to keyless admin accounts, so no single key can freeze them. And the call was stored on chain before the vote opened, so anyone could read every payment in it.

After block 13,518,985 we checked the result against the rehearsal. Every payment matched to the smallest unit, all 823 addresses were credited, and no transfer failed.

## What was paid

- **PDEX:** 191,416.80 in 477 payments
- **USDT:** 21,753.20 in 613 payments
- **DOT:** 3,355.02 in 367 payments
- **DED, PINK, ASTR, PHA, GLMR, BNC, vDOT, IBTC and CUSDT:** the rest, asset by asset, in the release notes

Five assets came back slightly under 100%: DOT at 99.40%, ASTR 99.98%, PHA 99.90%, GLMR 99.48% and BNC 99.02%. The missing part is a few small test transfers burned at the bridge. Every holder of those assets shares it in proportion to their line.

Two things were not paid. 22 PDEX lines under 1 PDEX, 2.62 PDEX in all, at addresses that hold no PDEX, because they are below the chain’s 1 PDEX minimum balance. And the four test tokens, tDEX, tBRI, ABC and XYZ.

The five old swap pools were settled in the same call. Four go back to the treasury that funded them, and the PDEX/DOT pool goes to its two liquidity providers. What was left after all payments, together with the old orderbook’s fee account, now sits in a 3-of-5 multisig of five Council members. Governance decides what happens to it.

## Check your line

1. Open explorer.polkadex.ee/account/<your address>. The tokens are in your balance.
2. Find your row in distribution.masked.csv in the release. Your address shows as its first 4 and last 4 characters, and the amount is exactly what the call paid.
3. Want to verify it yourself? verify_distribution.py in the same release reads the call from the chain and compares every transfer with that list.

Release: [github.com/Polkadex-Substrate/polkadex-node/releases/tag/orderbook-balance-return-2026-11](https://github.com/Polkadex-Substrate/polkadex-node/releases/tag/orderbook-balance-return-2026-11)

## About the bridged tokens

USDT, DOT, DED, PINK and the other returned assets are Polkadex assets of the retired bridge, under their old ids. There is no bridge for them today. The real USDT, DOT, DED and PINK behind them still sit in the old parachain’s account on Polkadot Asset Hub, and the plan is to ask Polkadot governance, through a referendum, to return them to their holders.

So keep these tokens in the address that received them. They move on Polkadex like any other asset, and a transfer needs a little PDEX for the fee.

## Stay safe

There was nothing to claim and nothing to sign, and there still isn’t. Anyone who asks you to connect a wallet or share a seed phrase for this is a scammer.

## What’s next

- PDEX goes cross-chain to Ethereum.
- Then a PDEX/USDT pool opens, so PDEX trades again on chain.
- Then the new orderbook.
- A proposal on PDEX supply, discussed in the open before any vote.

Dates get posted in our channels first, with notice.

Thanks to everyone who voted on Referendum 39. We post a weekly update every Friday on X @polkadex, [Discord](https://discord.gg/4h6PWShUdy) and [Telegram](https://t.me/Polkadex). Every vote lives at [explorer.polkadex.ee/democracy](https://explorer.polkadex.ee/democracy) and the code at [github.com/Polkadex-Substrate](https://github.com/Polkadex-Substrate).
