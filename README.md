# Warp Solana Bot — Technical Reference

## Component diagram

```
listeners/ (WS) → bot.ts (buy/sell) → transactions/ (executor)
                      ↓
              filters/ + cache/ (markets, pools, pumpfun, snipe-list)
```

## Entry points

| Path | Role |
|------|------|
| `index.ts` | Wire Connection, Listeners, Bot |
| `bot.ts` | Raydium + pump.fun buy/sell, filter matching |
| `listeners/listeners.ts` | OpenBook, Raydium, pump.fun logs, wallet |
| `transactions/*` | `default`, `warp`, `jito` executors |

## Wallet / connection

| Env | Notes |
|-----|-------|
| `PRIVATE_KEY` | base58 \| JSON array \| mnemonic |
| `RPC_ENDPOINT` / `RPC_WEBSOCKET_ENDPOINT` | HTTPS + WSS |
| `COMMITMENT_LEVEL` | processed \| confirmed \| finalized |

## Buy / sell

| Env | Notes |
|-----|-------|
| `QUOTE_MINT` | WSOL \| USDC (Raydium only) |
| `QUOTE_AMOUNT` | Per buy |
| `BUY_SLIPPAGE` / `SELL_SLIPPAGE` | Percent |
| `AUTO_SELL`, `TAKE_PROFIT`, `STOP_LOSS` | Wallet listener TP/SL |
| `PUMP_FUN_BUY_AMOUNT_SOL` | Native SOL on curve |
| `PUMP_FUN_MAX_CURVE_PROGRESS` | Skip if curve % filled |

## Filters (Raydium)

`CHECK_IF_BURNED`, `CHECK_IF_MINT_IS_RENOUNCED`, `CHECK_IF_SOCIALS`, `MIN_POOL_SIZE`, `MAX_POOL_SIZE`, `CONSECUTIVE_FILTER_MATCHES`, `USE_SNIPE_LIST` + `snipe-list.txt`.

Pump.fun: filters bypassed except curve progress + snipe list.

## Executors

- **default:** `COMPUTE_UNIT_LIMIT`, `COMPUTE_UNIT_PRICE`
- **warp:** `CUSTOM_FEE` tip to warp relay
- **jito:** bundle to 5 regions, random tip account

## Dependencies

`@solana/web3.js`, `@raydium-io/raydium-sdk`, `@metaplex-foundation/mpl-token-metadata`, pump.fun helpers in `helpers/pumpfun.ts`.
