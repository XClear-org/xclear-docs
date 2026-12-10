# XClear

**USDT-settled multi-asset perpetual futures, deployed on BNB Chain (BNB Smart Chain mainnet, chain ID 56).**

One wallet for global markets: forex, gold, silver, crude oil, indices, US and Hong Kong stocks, and crypto.

- Website: https://xcleardex.com
- Markets: https://xcleardex.com/markets/
- Public API: https://api.xcleardex.com

> This repository contains public documentation only: product overview, contract addresses and API reference. XClear's source code is not published here.

## Overview

- **Network**: BNB Smart Chain (BSC) mainnet, chain ID 56
- **Collateral and settlement**: USDT (BEP-20)
- **Instruments**: 65 perpetual contracts at launch
- **Trading model**: dealer-quoted (MT5-style). The platform quotes bid and ask prices, and the XCLP liquidity vault is the counterparty to traders. There is no matching order book. Each order is its own position, and hedging is allowed.
- **Custody**: user deposits are held in an on-chain custody contract on BNB Chain.
- **Settlement**: orders, margin and liquidations run in an off-chain engine. State roots are posted to BNB Chain.
- **Forced withdrawal and escape**: if the platform stops processing withdrawals, users can request a forced withdrawal on-chain. If such requests are not processed in time, the platform can be frozen and users reclaim funds on-chain with a proof. See the [self-service guide](https://xcleardex.com/help/self-service/).

## Smart contracts (BNB Smart Chain mainnet, chain ID 56)

| Contract | Purpose | Address |
| --- | --- | --- |
| CustodyVault | Holds user deposits | [`0xaEc03A13FFC9DA60b2fD986A62E989d24cD3beDC`](https://bscscan.com/address/0xaEc03A13FFC9DA60b2fD986A62E989d24cD3beDC) |
| DepositRouter | Deposit entry point | [`0xDD328171946C3B03729E54F4B43ef899664b2274`](https://bscscan.com/address/0xDD328171946C3B03729E54F4B43ef899664b2274) |
| StateRootRegistry | Records state roots | [`0xc1bf70CE2c26F300fe3e835C5706e70Ebf8631a2`](https://bscscan.com/address/0xc1bf70CE2c26F300fe3e835C5706e70Ebf8631a2) |
| EscapeHatch | On-chain recovery after a freeze | [`0xe5d0aA4499cC1937F1D8D33ce070cCeb0e3A2752`](https://bscscan.com/address/0xe5d0aA4499cC1937F1D8D33ce070cCeb0e3A2752) |
| USDT (BEP-20) | Collateral token | [`0x55d398326f99059fF775485246999027B3197955`](https://bscscan.com/address/0x55d398326f99059fF775485246999027B3197955) |

## Public API

Base URL: `https://api.xcleardex.com`. No login or API key is needed for the endpoints below.

| Endpoint | Description |
| --- | --- |
| [`GET /v1/instruments`](https://api.xcleardex.com/v1/instruments) | All instruments and contract specs |
| [`GET /v1/markets`](https://api.xcleardex.com/v1/markets) | 24h market summary |
| [`GET /v1/stats`](https://api.xcleardex.com/v1/stats) | Platform totals |
| [`GET /v1/candles?symbol=BTCUSD&interval=1h`](https://api.xcleardex.com/v1/candles?symbol=BTCUSD&interval=1h) | OHLC candles |
| [`GET /v1/swap-rates`](https://api.xcleardex.com/v1/swap-rates) | Overnight swap rates |
| [`GET /v1/listing/contracts`](https://api.xcleardex.com/v1/listing/contracts) | Contracts in market-data format: price, 24h volume, open interest, funding rate |
| [`GET /v1/listing/contract_specs`](https://api.xcleardex.com/v1/listing/contract_specs) | Contract type and size |
| [`GET /v1/listing/orderbook?ticker_id=BTCUSD&depth=100`](https://api.xcleardex.com/v1/listing/orderbook?ticker_id=BTCUSD&depth=100) | Indicative depth generated from the dealer quote |
| [`GET /v1/listing/reserves`](https://api.xcleardex.com/v1/listing/reserves) | On-chain USDT of the custody contract and platform reserve addresses |

Full reference: https://xcleardex.com/ecosystem/api/

## Documentation

- [Trading rules and fees](https://xcleardex.com/help/rules/)
- [Contract specs and margin calculator](https://xcleardex.com/help/specs/)
- [Transparency: parameters, price sources, timelocks](https://xcleardex.com/help/transparency/)
- [On-chain fund recovery guide](https://xcleardex.com/help/recovery/)
- [Risk disclosure](https://xcleardex.com/help/risk/)
- [User agreement](https://xcleardex.com/help/agreement/)

## Official channels

- X: https://x.com/XClearDex
- Discord: https://discord.gg/NdJYVN2dWe
- Telegram announcements: https://t.me/xcleardex
- Telegram community: https://t.me/xcleardex_en (English), https://t.me/xcleardex_cn (中文)

XClear will never ask for your private key or recovery phrase.

## Risk notice

Perpetual futures are leveraged products and you can lose all of your margin. Nothing in this repository is investment advice. Read the [risk disclosure](https://xcleardex.com/help/risk/) before trading.
