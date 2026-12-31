---
title: The mandate lifecycle
nav_order: 2
---

# The mandate lifecycle

A mandate is the core object in Payflow. Everything else exists to create,
settle, or terminate one.

## States

```
                    subscribe
                        │
                        ▼
    ┌──────────────► Active ──────────────┐
    │                 │  │                │
    │  set_paused     │  │  charge        │  cancel or
    │  (false)        │  │  (max reached) │  end_mandate
    │                 ▼  ▼                ▼
    └────────────── Paused            Completed / Cancelled
                        │                (terminal)
                        │ cancel or end_mandate
                        ▼
                    Cancelled
```

| State | Chargeable | How it is reached | Reversible |
|---|---|---|---|
| `Active` | yes, when due | `subscribe`, or resuming from `Paused` | — |
| `Paused` | no | subscriber calls `set_paused(true)` | yes |
| `Cancelled` | no | subscriber calls `cancel`, or merchant calls `end_mandate` | **no** |
| `PastDue` | yes | a due charge was reported as unfunded | a successful charge restores `Active`; after the plan's grace period it can no longer be charged |
| `Completed` | no | `charges_made` reaches `max_charges` | **no** |

Both terminal states are permanent. A subscriber who wants to start again opens
a new mandate.

Either side can end a mandate. The subscriber uses `cancel`; the merchant uses
`end_mandate`, for example when it stops offering the service. Both lead to the
same `Cancelled` state, and the events (`Cancelled` or `MandateEnded`) record
who did it. Neither can be used to take money: ending only stops future
charges.

A plan may set a minimum commitment. It is copied into the mandate at subscribe
time, and `cancel` is refused until that many charges have settled. Pausing and
withdrawing the vault balance still work in the meantime.

## Fields frozen at subscribe time

When `subscribe` runs, it reads the plan once and copies these into the mandate:

- `merchant`
- `token`
- `amount`
- `period`
- `fee_bps`, the protocol fee at that moment

They are never read from the registry again. This is the guarantee that a
merchant cannot edit a plan and silently reprice existing subscribers. If a
merchant wants new pricing, they publish a new plan, and existing subscribers
stay on the old terms until they choose otherwise.

## Scheduling

`subscribe` sets `next_charge` to the current ledger timestamp, so the first
charge is due immediately.

Each successful `charge` sets:

```
last_charge = now
next_charge = now + period
```

Note that it is `now + period`, **not** `next_charge + period`.

This matters when a keeper goes offline. With `next_charge + period`, five
missed periods would leave five chargeable backlogged charges that could be
collected in a single burst, draining a vault the subscriber thought was safe.
With `now + period`, a keeper outage simply delays billing: at most one charge
is ever collectable at a time.

The tradeoff is slow forward drift — a monthly plan settled a day late bills a
day later every month thereafter. That drift favours the subscriber, which is
the correct direction for an error to point.

## Why charging is permissionless

Anyone can call `charge` on any mandate. The caller signs only for itself, as
the `keeper` that receives the tip the merchant chose to offer.

That is safe because the mandate already encodes the entire authorization: who
pays, who is paid, how much, and how often. A caller cannot change any of it.
The caller supplies the transaction fee and earns the tip.

The benefit is that billing has no single point of failure. Payflow runs a
keeper as a convenience, but if it stops, merchants can settle their own
mandates from the dashboard, and so can subscribers. No user funds are stranded
by an operator going away.
