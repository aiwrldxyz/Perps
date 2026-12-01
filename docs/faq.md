# FAQ

> Status: live soon. Perps is not open yet. This page describes how it works once it opens.

## Basics

**Is Perps open?**
Not yet. It is a page on the AIWRLD website that opens soon. These docs show how it works so you know what to expect.

**Does AIWRLD hold my money?**
No. Your positions are on Hyperliquid or Jupiter, under your own wallet's address. Orders are signed in your browser. See [Safety and risk](safety-and-risk.md).

**Which venues can I trade?**
Hyperliquid, from an EVM wallet, and Jupiter, from a Solana wallet. Aster's markets and charts show on the page, and Aster trading opens later.

**Can I trade stocks or commodities?**
Aster lists some as perps, and they show in the market list. Trading them from the page comes with Aster trading.

**Is spot trading on the page?**
Yes, Hyperliquid's spot pairs. Switch the market list to **Spot**.

**What does it cost?**
The venue's own trading fee, plus the AIWRLD fee: 0.1% on perps, 0.5% on spot. The ticket shows both together as one **Fees** estimate before you trade. Funding or borrow fees apply while a position is open. Deposits show the bridge cost in the quote. See [Fees](venues.md#fees).

## Wallets

**I only have a Solana wallet. Can I trade?**
Yes, on Jupiter: SOL, ETH and BTC. For Hyperliquid, connect an EVM wallet too and fund it with SOL from your Solana wallet. See [Solana users on Hyperliquid](wallets.md#solana-users-on-hyperliquid).

**Will I always need an EVM wallet for Hyperliquid?**
No. Perps accounts for Solana wallets come later.

**What am I signing when I press Enable trading?**
Two signed messages: a trading key for this browser, and the approval for the AIWRLD fee on Hyperliquid orders. Neither moves funds, and the key can't withdraw. See [Approvals](wallets.md#one-time-approvals-on-hyperliquid).

**Why don't I get a wallet prompt for each Hyperliquid order?**
The trading key you approved signs them. That's how Hyperliquid's own app works too.

**Why is it asking me to Enable trading again?**
The trading key lives in one browser. A new browser, a new device or cleared site data needs a new one.

**Why can't I Enable trading?**
Hyperliquid accepts nothing from an account that's never deposited. Deposit first.

## Orders

**Why does the Jupiter button stay off?**
Jupiter needs at least $10 of collateral. Pay a bit more SOL.

**Why is there no Limit on Jupiter?**
Jupiter trades from the page are market orders only.

**Why was my order refused?**
The message shows the venue's own reason. Common ones: not enough balance, a size under the market's minimum step, or the price moved past the slippage limit.

**Is the liquidation price exact?**
On Jupiter it's Jupiter's own quote. On Hyperliquid the ticket shows an estimate, since cross margin depends on your whole account. Positions shows Hyperliquid's real figure once you're in.

**Can I set take profit or stop loss?**
Not on the page.

**Can I close part of a position?**
Not on the page. **Close** closes all of it. Hyperliquid's and Jupiter's own apps can close part.

## Money

**How do I withdraw?**
There's no withdraw button on the page. Your Hyperliquid account is yours, so you can withdraw on Hyperliquid's own app with the same wallet. Jupiter pays back in SOL when you close.

**My deposit is taking a while.**
Relay usually credits within the time the quote shows. The sheet follows it until it's credited or refunded. A refund goes back to the wallet that paid.

**Can I deposit USDC directly?**
The sheet takes SOL, or your EVM wallet's native coin. Relay turns it into USDC on Hyperliquid.

## Charts and data

**Why does the Jupiter chart say Hyperliquid?**
Jupiter has no candles of its own, so the chart shows the same coin on Hyperliquid, labelled.

**Why does TradingView show a slightly different price?**
TradingView may not carry the venue, so it shows the same instrument from another source. The header and ticket show the venue's own price.

**A coin has letters instead of a logo.**
No icon was found for it. It's the same market.

## Other

**Is this part of Hyperliquid, Jupiter or Aster?**
No. AIWRLD is independent and shows those venues' markets. It isn't an official product of any of them.

**Is any of this financial advice?**
No. Perps use leverage and can lose more than you expect.
