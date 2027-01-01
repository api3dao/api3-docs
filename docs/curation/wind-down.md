---
title: Wind-down
pageHeader: Curation
outline: deep
---

<PageHeader/>

# Wind-down

API3 is winding down its curated vaults and the lending markets they supplied.
The API3 DAO decided this in the [From DeFi to AI](https://snapshot.box/#/s:api3.eth/proposal/0x954b58dc392b8c91e9c2dcd7d1f8976c3fd601bbe273c576c5032990f894a71e) proposal, and the decision is permanent.

<!-- TODO: link the public announcement once it is out -->

This page is for depositors in the vaults, and for borrowers and lenders in the markets.
The [disclosure](/curation/disclosure) applies to everything on it.

## What to do

- **Depositors** withdraw from the vault.
- **Borrowers** repay the loan and withdraw the collateral.
- **Lenders** who supplied a market directly withdraw as liquidity frees up.

Positions need to be closed before the price feeds go off, see the timeline.

## Timeline

| When                    | What                                                                                                                                        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| January 2027            | The vaults move their liquidity out of the markets and hold it idle. Deposits are closed and the performance fee is 0%.                     |
| By end of February 2027 | The API3 price feeds that price these markets are switched off. A market without a working price feed can no longer be liquidated reliably. |
| March 31, 2027          | API3 stops curating the vaults.                                                                                                             |

## Vaults

The vaults accept no new deposits and charge no fees.
Their liquidity is withdrawn from the markets and held idle, where it earns nothing, so the vault yield falls to zero.

Withdraw through the Morpho app, using the links under [accessing the vaults](/curation/#accessing-the-vaults), or directly from the vault contract.

- Assets the vault holds idle can be withdrawn at any time.
- Assets still in a market come back as borrowers repay. A withdrawal draws on the idle balance and on the vault's [liquidity market](/curation/#liquidity-adapter), so a large one may have to wait for repayments.
- Anyone can pull a vault's assets out of a market early with a [forced deallocation](/curation/roles-and-operations#allocation-and-rebalancing), subject to a small penalty.

## Markets

### Why the borrow rate is rising

A Morpho market sets its borrow rate from utilization, the share of the supplied assets that is borrowed.
When a vault withdraws its supply, the same loans stand against far less supply, and utilization jumps to around 100%.

Morpho's [adaptive interest rate model](https://docs.morpho.org/learn/concepts/irm/) targets 90% utilization.
At full utilization the borrow rate is four times the model's target rate, and the target rate itself keeps rising for as long as utilization stays above 90%, doubling about every five days at full utilization.

This is the protocol working as designed.
The rising rate pushes borrowers to repay, which frees the liquidity for lenders to withdraw.

### Loans

- A loan can be repaid at any time, in part or in full, and the collateral withdrawn once it is repaid. Neither depends on the market's liquidity.
- Interest accrues to the debt and raises the loan-to-value of the position, which brings it closer to liquidation even if the collateral price does not move.
- A fully utilized market has nothing left to borrow.
- Liquidations continue for as long as the price feed runs.

### Lenders

Morpho markets are permissionless.
Once created, a market stays on-chain and cannot be closed, so API3 can only wind down its own vaults.
Anyone who supplied a market directly keeps that position.

In a fully utilized market there is nothing to withdraw until a borrower repays or is liquidated.
A withdrawable balance of zero is the expected state of such a market, not a sign of bad debt or of an oracle fault.

These markets are priced by API3 feeds that are being switched off, so they are no place for new supply.
Lending against the same collateral needs a new market with an oracle that keeps running.

## Price feeds

The API3 price feeds behind these markets operate as usual until they are switched off.
A feed updates when the price moves past its deviation threshold or when its heartbeat elapses, so a small gap to the spot price is expected.

Repaying a loan and withdrawing supplied assets do not read the price, so both work with or without the feed.
Borrowing, withdrawing collateral while a loan is open, and liquidations do read it.
Once the feed is off, a market can no longer be liquidated reliably, which exposes any lender still in it to bad debt.
This is why positions need to be closed before the end of February.

## Morpho app

With the vaults' liquidity withdrawn, the Morpho app no longer lists these markets, and it marks them with a warning.
A vault that is taken off the app's list is marked the same way.

This reflects the wind-down, not a fault in a vault or a market.
Existing positions stay visible to their holders in the app, where they can be repaid and withdrawn.

## Questions

Ask in the API3 [Discord.](https://discord.gg/api3dao)
