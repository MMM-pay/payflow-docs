---
title: Economics
nav_order: 3
---

# Economics

## The fee

Payflow takes a protocol fee on each settled charge, expressed in **basis
points** (hundredths of a percent). There is no floating point arithmetic
anywhere in the contracts.

```
fee             = amount × fee_bps ÷ 10 000
tip             = (amount − fee) × keeper_bps ÷ 10 000
merchant_amount = amount − fee − tip
```

The tip goes to whoever settles the charge. The merchant sets `keeper_bps` when
publishing the plan, and it may be zero. A referral share, if the plan offers
one and the subscriber was referred, also comes out of the merchant's part. The
subscriber pays the same `amount` in every case.

The fee is capped in the contract at `MAX_FEE_BPS = 1000`, which is 10%. The
admin cannot exceed that ceiling even by mistake.

The testnet deployment runs at **100 bps (1%)**.

## A worked example

A merchant publishes a plan at **10 XLM per month**. Ten subscribers open
mandates. The fee is 100 bps.

Per charge, in stroops (1 XLM = 10 000 000 stroops):

| Line | Stroops | XLM |
|---|---:|---:|
| Charge amount | 100 000 000 | 10.0 |
| Protocol fee (1%) | 1 000 000 | 0.1 |
| Merchant receives | 99 000 000 | 9.9 |

Across ten subscribers for one month:

| Line | XLM |
|---:|---:|
| Gross billed | 100.0 |
| Protocol fee | 1.0 |
| Merchant receives | 99.0 |

Over twelve months, assuming no churn: the merchant receives **1 188 XLM** and
the protocol collects **12 XLM**.

## Real numbers from the testnet deployment

This charge was settled on 2026-12-31 by the Payflow keeper
([transaction](https://stellar.expert/explorer/testnet/tx/3231e066bee978de7663f9d4243f9314b9f11d09615601af8f226ab0e0d596ba)).
The plan offers a 1% keeper tip:

| Item | Stroops | XLM |
|---|---:|---:|
| Subscriber paid | 10 000 000 | 1.0 |
| Protocol fee (1%) | 100 000 | 0.01 |
| Keeper tip (1% of the rest) | 99 000 | 0.0099 |
| Merchant received | 9 801 000 | 0.9801 |

## Rounding

Integer division rounds the fee **down**, which favours the merchant.

The practical consequence is a floor: at 100 bps, any charge below 100 stroops
produces a fee of zero. For XLM that is 0.00001 XLM — far below any realistic
subscription price — but a token with fewer decimals could hit it. Merchants
pricing in unusual tokens should check.

## Transaction costs

Someone pays the Stellar transaction fee to settle each charge. Today that is
the keeper. At Stellar's base fee of 100 stroops (0.00001 XLM), settling a
mandate every month for a year costs the keeper roughly **0.00012 XLM**.

This is the economic reason Payflow is a Stellar product rather than a general
one. A protocol that skims 1% of a 10 XLM subscription earns 0.1 XLM per charge
against a settlement cost of 0.00001 XLM — four orders of magnitude of headroom.
On a chain where a transaction costs a dollar, recurring micro-billing simply
does not close.
