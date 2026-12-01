# Venues

> Status: live soon. Perps is not open yet. This page describes how it works once it opens.

A venue is the exchange that runs a market and holds the positions. Perps shows three. AIWRLD runs none of them.

| | Hyperliquid | Jupiter | Aster |
| --- | --- | --- | --- |
| Chain | HyperCore, Hyperliquid's own chain | Solana | BNB Chain |
| Markets | Every listed perp, and spot pairs with trading in the last 24 hours | SOL, ETH and BTC perps | USDT perps, including some stocks and commodities |
| Trading from the page | Yes | Yes | Later. Markets and charts first |
| Wallet | EVM | Solana | — |
| Money | USDC in your Hyperliquid account | SOL from your wallet, each trade | — |
| Order types | Market and limit | Market | — |
| Max leverage | What Hyperliquid allows for that market | 100x | Up to 50x shown |
| Funding | Every hour | None. Jupiter charges borrow fees instead | Every 8 hours |
| Prices on the page | Live, over Hyperliquid's price stream | Refreshed about every 20 seconds | Refreshed about every 20 seconds |
| Positions on the page | Yes | Yes | — |

## Hyperliquid

Hyperliquid is an order book exchange on its own chain. Your account there is tied to your EVM address. You fund it with USDC, and every perp and spot order uses that balance.

On the page you trade Hyperliquid from an EVM wallet you connect. The wallet approves a trading key once, and that key signs your orders from then on. See [Wallets and approvals](wallets.md).

Hyperliquid is the first venue for every coin it lists.

## Jupiter

Jupiter perps run on Solana. There's no account to fund. Each trade is paid in SOL from your wallet, and Jupiter swaps it into the collateral:

| Side | Collateral |
| --- | --- |
| Long | The coin itself: SOL, ETH or BTC |
| Short | USDC |

Each Jupiter position stands alone with its own collateral. Closing pays back in SOL.

Jupiter has no price candles of its own, so its Live chart is the same coin's Hyperliquid chart. The chart says so. See [Charts](charts.md).

## Aster

Aster's markets, prices, funding and charts show on the page. Trading Aster from the page comes later. Until then the ticket's button is off and says "Aster trading opens soon. Its markets and prices are live."

Aster lists some stocks and commodities as perps. They show in the market list by their ticker.

## Fees

The ticket shows one **Fees** line before you place an order. It is an estimate of two parts added together:

| Part | Rate |
| --- | --- |
| The venue's own trading fee | Set by the venue. It changes and can depend on your volume. Check the venue's own fee page |
| The AIWRLD fee | 0.1% of the position size on perps, 0.5% of the order size on spot |

How the AIWRLD fee is paid depends on the venue:

| Venue | How |
| --- | --- |
| Hyperliquid | A builder fee on each order. You approve it once, as part of **Enable trading** |
| Jupiter | A small SOL payment in the same wallet prompt as the trade |
| Aster | A builder fee, once Aster trading opens |

On top of trading fees, an open position pays funding (Hyperliquid, Aster) or borrow fees (Jupiter) at the venue's own rates. Deposits through Relay show their own cost in the quote. See [Deposits](deposits-and-withdrawals.md).

You also need a little SOL for Solana network fees when you trade Jupiter.

Next: [Wallets and approvals](wallets.md)
