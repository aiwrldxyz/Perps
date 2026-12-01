# AIWRLD Perps

**Status: live soon.** Perps is a page on the AIWRLD website. It is built and will open soon. It is not open yet.

These docs describe how the page works on the front end, so you know what to expect when it opens. Details can still change before launch. This repository holds docs only. There is no code here.

## What Perps is

Perps is the trading page of AIWRLD for perpetuals and spot. It shows markets from three venues on one page, with one chart and one order ticket. You trade on the venue itself, from your own wallet.

| Venue | Chain | Markets | Trading from the page |
| --- | --- | --- | --- |
| **Hyperliquid** | HyperCore | Every listed perp, and spot pairs | Yes, from an EVM wallet |
| **Jupiter** | Solana | SOL, ETH and BTC perps | Yes, from a Solana wallet |
| **Aster** | BNB Chain | USDT perps, including some stocks and commodities | Markets and charts first. Trading opens later |

Your positions are held by the venue, not by AIWRLD. Orders are signed by your wallet, or by a trading key your wallet approved in your own browser. See [Safety and risk](docs/safety-and-risk.md).

## How it flows

![Order flow: your wallet, the AIWRLD Perps page, then the venue](assets/order-flow.svg)

1. Open **Perps** from the side rail on a computer, or from the dock on a phone.
2. Pick a market. One row per coin, with every venue that lists it.
3. Pick a venue in the venue switch, if more than one lists the coin.
4. Fill in the ticket: side, order type, amount, leverage.
5. Press the button. It always shows the next missing step: **Connect**, **Deposit**, **Enable trading**, then your order.
6. The order goes from your browser to the venue. The venue fills it and holds the position.

![Venue picker: one row per coin, then a switch between venues](assets/venue-picker.svg)

## Docs

### Start here

| Page | What it covers |
| --- | --- |
| [Getting started](docs/getting-started.md) | Your first trade, for each kind of wallet |
| [Venues](docs/venues.md) | Hyperliquid, Jupiter and Aster compared, and fees |
| [Wallets and approvals](docs/wallets.md) | Which wallet trades which venue, and the one-time approvals |

### Using Perps

| Page | What it covers |
| --- | --- |
| [Markets](docs/markets.md) | The market list, venues per coin, spot pairs, stocks and commodities |
| [Charts](docs/charts.md) | The Live chart, the TradingView chart and the switch between them |
| [The order ticket](docs/order-ticket.md) | Long and short, market and limit, amount, leverage, size, liquidation price, routing |
| [Positions and orders](docs/positions.md) | Open positions, resting orders, history, closing and cancelling |
| [Deposits and withdrawals](docs/deposits-and-withdrawals.md) | Funding a Hyperliquid account through Relay, and getting money out |
| [Portfolio](docs/portfolio.md) | The Perps card on the Wallet page |
| [Phones](docs/mobile.md) | The layout on a phone |

### Trust

| Page | What it covers |
| --- | --- |
| [Safety and risk](docs/safety-and-risk.md) | Who holds what, what the page can and can't do, the risks of leverage |
| [FAQ](docs/faq.md) | Short answers |
| [Glossary](docs/glossary.md) | Funding, mark price, liquidation, leverage, margin, cross and isolated |

## What the page will have when it opens

| Feature | At launch |
| --- | --- |
| Market list across all three venues | Yes |
| Live chart and TradingView chart | Yes |
| Hyperliquid perps and spot trading, from an EVM wallet | Yes |
| Jupiter perps trading, from a Solana wallet | Yes |
| Deposits into Hyperliquid through Relay, paid in SOL or an EVM wallet's coin | Yes |
| Positions, open orders and history | Yes |
| Perps card on the Wallet page | Yes |
| Aster trading | Later. Markets and charts first |
| Hyperliquid for Solana-only wallets, without an EVM wallet | Later |
| Withdrawals from the page | Not on the page. Use Hyperliquid's own app with the same wallet |
| Take profit, stop loss, partial close | Not on the page |

## Fine print

Perpetuals use leverage and can lose more than you expect. A position can be liquidated and the margin in it lost. Perps are not available in every country. Nothing here is financial advice or a promise of any return.

AIWRLD is not affiliated with Hyperliquid, Jupiter, Aster, Relay or TradingView.

## License

[MIT](LICENSE)
