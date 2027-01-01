---
title: Wind-down
pageHeader: Curation
outline: deep
---

<PageHeader/>

# Wind-down

API3 is winding down its curated vaults.
The API3 DAO voted to shut down all of API3's DeFi products by March 31, 2027 in the [From DeFi to AI](https://snapshot.box/#/s:api3.eth/proposal/0x954b58dc392b8c91e9c2dcd7d1f8976c3fd601bbe273c576c5032990f894a71e) proposal, and the decision is permanent.

This page explains what that means for vault depositors, and for borrowers and lenders in the markets the vaults supplied.
The [disclosure](/curation/disclosure) applies to everything on it.

::: warning ⚠️ What API3 asks of you

- **Depositors** - withdraw from the vault.
- **Borrowers** - repay the loan and withdraw the collateral.
- **Direct lenders** - withdraw from the market as liquidity frees up.

:::

## Timeline

The dates are the ones the proposal sets.

| Date                 | What happens                                                                                                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| January 1, 2027      | Public announcement on [X.](https://x.com/api3dao) The vaults' liquidity is moved out of the markets and held idle.                                                                    |
| By February 28, 2027 | API3 price feeds are switched off chain by chain, except the ones behind API3's own markets that still have open loans. Depositors withdraw, and API3 withdraws its treasury deposits. |
| March 2027           | The remaining feeds keep running while the last loans are repaid. Curation ends.                                                                                                       |
| March 31, 2027       | API3 has exited entirely, and its operational keys and roles are retired.                                                                                                              |

The vaults on Ethereum completed the first step ahead of schedule and hold all of their assets idle.

## What has changed in the vaults

- **Liquidity is moved to idle** - A vault withdraws what it supplied to the markets and holds it idle. Its supply caps are reduced to zero as the liquidity comes out.
- **No new deposits** - The vaults no longer accept deposits.
- **No fees** - The performance fee is set to 0%.
- **Yield trends to zero** - Idle assets earn nothing, so a vault's yield falls to zero as its liquidity leaves the markets.

## Depositors

Withdraw through the Morpho app, using the links under [accessing the vaults](/curation/#accessing-the-vaults), or directly from the vault contract.

- Assets that a vault holds idle can be withdrawn without any action from API3.
- A vault that still has assets in markets serves a withdrawal from its idle balance and from its [liquidity market](/curation/#liquidity-adapter). A market pays out only what is not borrowed, so a large withdrawal may have to wait for borrowers to repay.
- Assets in a vault's other markets become withdrawable as API3 moves them out. Anyone can also pull them out earlier with a [forced deallocation](/curation/roles-and-operations#allocation-and-rebalancing), subject to a small penalty.
- Under the proposal, external depositors are notified before API3 withdraws its own treasury deposits, which it does in steps.

The vault contracts stay on-chain after March 31, but API3 no longer monitors or operates them from then on.

## Borrowers

### Why the borrow rate is rising

A Morpho market sets its borrow rate from utilization, the share of the supplied assets that is borrowed.
When a vault withdraws its supply, the same loans stand against far less supply, and utilization jumps to around 100% in many markets.

Morpho's [adaptive interest rate model](https://docs.morpho.org/learn/concepts/irm/) targets 90% utilization.
At full utilization the borrow rate is four times the model's target rate, and the target rate itself keeps rising for as long as utilization stays above 90%, doubling about every five days at full utilization.

This is the protocol working as designed.
The rising rate is what pushes borrowers to repay, which frees the liquidity for lenders to withdraw.

### What this means for a loan

- **Repaying stays open** - A loan can be repaid in part or in full without depending on the market's liquidity or on API3, and the collateral can be withdrawn once the loan is repaid.
- **The debt grows faster** - Interest accrues to the debt, which raises the loan-to-value of the position and brings it closer to liquidation even if the collateral price does not move.
- **No new borrowing** - A fully utilized market has nothing left to borrow.
- **Liquidations continue** for as long as the price feeds run.

## Direct lenders

Morpho markets are permissionless.
Once created, a market stays on-chain and cannot be closed, so API3 can only wind down its own vaults.
Anyone who supplied to a market directly, without going through a vault, keeps that position.

In a fully utilized market there is nothing to withdraw until a borrower repays or is liquidated.
A withdrawable balance of zero is the expected state of such a market, and not by itself a sign of bad debt or of an oracle fault.

These markets are priced by API3 feeds that are being switched off, so they are not a place for new supply.
A lender or curator who wants to keep lending against the same collateral needs a market with an oracle that keeps running.

## Price feeds

The API3 price feeds behind these markets keep operating as usual during the wind-down, and under the proposal the ones behind a market with open loans keep running into March.
A feed updates when the price moves past its deviation threshold or when its heartbeat interval elapses, so a small gap between the oracle price and the spot price is expected.

Under the proposal, a market that still has open loans at the end of March has its API3 proxy pointed at another price source before the API3 feed is switched off.

Repaying a loan and withdrawing supplied assets do not read the oracle price, so neither depends on the feed.
Borrowing, withdrawing collateral while a loan is open, and liquidations do read it.
A market whose price has stopped updating can no longer be liquidated reliably, which exposes its lenders to bad debt.
This is why lenders and borrowers are asked to exit well before the end of March.

## Morpho app

With the vaults' liquidity withdrawn, the Morpho app no longer lists the markets the vaults have left, and it marks them with a warning.
A vault that is taken off the app's list is marked the same way.

This reflects the wind-down, and is not a fault in a vault or a market.
Existing positions stay visible to their holders in the app, where they can still be repaid and withdrawn.

## Questions

Ask in the API3 [Discord.](https://discord.gg/api3dao)
