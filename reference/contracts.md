---
title: Contract reference
nav_order: 7
---

# Contract reference

Three contracts. `subscription` calls `plan-registry` and `vault` to settle
charges; `plan-registry` calls back only to cancel mandates when a merchant
deletes a plan. This page lists every function and event of the v0.3.x
interface, which is what runs on testnet. The descriptions come from the
[contract source](https://github.com/MMM-pay/payflow-contract), where each
function also documents its authorization, events and errors.

## The calls most integrations need

| Goal | Call |
|---|---|
| Publish a plan | `plan-registry.create_plan` |
| Fund a vault | `vault.deposit` |
| Open a mandate | `subscription.subscribe` |
| Settle a due mandate and earn the tip | `subscription.charge` |
| Refund a subscriber | `subscription.refund` |
| Stop paying | `subscription.cancel`, `subscription.set_paused`, `vault.withdraw` |

`subscribe` takes the token to pay with (one of the plan's accepted tokens),
`max_charges` (most charges ever, `0` for open-ended) and `max_total` (most the
mandate may spend in total, in the token's smallest unit, `0` for no limit).

`charge` works for any caller. `keeper` signs, because the plan's keeper tip is
paid to it; it gains no other power over the mandate.

`refund` moves tokens from the merchant's wallet to the subscriber. All refunds
on a mandate together cannot exceed what the merchant received from it, after
the fee, tip and referral share.

## Construction

Every contract is configured by its constructor, which runs in the same
transaction that deploys it. There is no `initialize` function, so there is no
window between deploy and setup in which someone else could claim a contract.

| Contract | Constructor arguments |
|---|---|
| `plan-registry` | `admin: Address` |
| `vault` | `admin: Address`, `reserve_cap_bps: u32`, `cooldown_ledgers: u32`, `recovery_addresses: Vec<Address>`, `recovery_threshold: u32`, `recovery_delay_secs: u64` |
| `subscription` | `admin`, `plan_registry`, `vault`: `Address`, `fee_bps: u32`, `fee_to: Address`, `min_fee_delay: u32` |

The subscription constructor fails if `fee_bps > MAX_FEE_BPS` (1000 = 10%).
Once all three exist, the vault admin calls `set_subscription` to name the one
contract allowed to debit the vault. `scripts/deploy.sh` does all of this.

## Paged lists

Lists that grow without bound are stored one ledger entry per position plus a
count, never as a single growing vector. That keeps `subscribe` and
`create_plan` at a constant cost, and stops anyone from blocking a merchant by
opening throwaway mandates until a list outgrows the ledger's entry size limit.

Each list has a `*_count` function and a getter that takes `start` and `limit`
and returns ids oldest first. A page holds at most **50** ids (`MAX_PAGE`),
because one transaction may touch at most 100 ledger entries. To read the
newest entries, read the count and then the last page:

```
count = merchant_mandate_count(merchant)          // e.g. 130
merchant_mandates(merchant, count - 50, 50)       // positions 80..129
```

## plan-registry

Owns the catalogue of merchant plans.

| Function | Parameters | Returns | What it does |
|---|---|---|---|
| `admin` | — | `Address` | Address of the contract administrator. |
| `health` | — | `ContractHealth` | Read-only deployment identity and wiring information. |
| `profile` | `merchant: Address` | `Profile` | `merchant`'s self-declared profile, if one has been set. |
| `version` | — | `String` | This contract's name and version, as `name@semver`, for example `payflow-plan-registry@1.0.0`. |
| `get_plan` | `plan_id: u64` | `Plan` | Look up a published plan by its unique ID. |
| `plan_tags` | `plan_id: u64` | `Vec<String>` | The discovery tags a merchant attached to a plan. |
| `list_plans` | `start_id: u64`, `limit: u32`, `category: Option<String>` | `Vec<PlanListing>` | Listing rows for every plan, oldest first, optionally filtered by category tag. |
| `create_plan` | `merchant: Address`, `accepted_tokens: Vec<Address>`, `amount: i128`, `period: u64`, `name: String`, `description: String`, `keeper_bps: u32`, `category: Symbol`, `terms_uri: String`, `available_until: u64`, `referral_bps: u32`, `payout: Option<Address>`, `max_subscribers: u32`, `retry_window_ledgers: Option<u32>` | `u64` | Publish a new plan. |
| `delete_plan` | `merchant: Address`, `plan_id: u64` | `u32` | Permanently delete a plan and cancel the mandates open against it. |
| `plan_paused` | `plan_id: u64` | `bool` | Alias for `plan_charges_paused`. |
| `set_profile` | `merchant: Address`, `name: String`, `url: String` | `()` | Set or replace `merchant`'s self-declared profile: a display name and a URL (website or terms). |
| `token_plans` | `token: Address`, `start: u32`, `limit: u32` | `Vec<u64>` | Ids of the plans accepting `token`, oldest first, starting at position `start`. |
| `accept_admin` | `new_admin: Address` | `()` | Accept a pending admin handover. |
| `create_plans` | `merchant: Address`, `plans: Vec<PlanParams>` | `Vec<u64>` | Publish several plans in one transaction. |
| `next_plan_id` | — | `u64` | The id the next published plan will get. |
| `plan_expired` | `plan_id: u64` | `bool` | Whether `plan_id`'s expiry ledger has been reached: the plan accepts no new subscribers, though mandates opened before the expiry keep charging. |
| `plan_fee_bps` | `plan_id: u64` | `Option<u32>` | A plan's protocol fee override in basis points, or `None` when the plan uses the subscription contract's global fee. |
| `upgrade_wasm` | `new_wasm_hash: BytesN<32>` | `()` | Replace this contract's wasm with code at `new_wasm_hash`. |
| `plan_metadata` | `plan_id: u64` | `Option<PlanMetadata>` | The metadata hashes `plan_id`'s merchant published, or `None` when none have been set. |
| `propose_admin` | `new_admin: Address` | `()` | Propose handing the admin role to `new_admin`. |
| `set_plan_name` | `merchant: Address`, `plan_id: u64`, `name: String` | `()` | Rename a plan. |
| `set_plan_tags` | `merchant: Address`, `plan_id: u64`, `tags: Vec<String>` | `()` | Replace a plan's discovery tags, for example `saas`, `media` or `services`. |
| `set_successor` | `merchant: Address`, `plan_id: u64`, `successor_id: u64` | `()` | Point a plan at the plan that replaces it, if any. |
| `merchant_plans` | `merchant: Address`, `start: u32`, `limit: u32` | `Vec<u64>` | Ids of the plans `merchant` published, oldest first, starting at position `start`. |
| `plan_activated` | `plan_id: u64` | `bool` | Whether `plan_id` has reached its activation ledger. |
| `plan_setup_fee` | `plan_id: u64` | `i128` | The plan's one-time setup fee, in the token's smallest unit; `0` means none. |
| `plan_tombstone` | `plan_id: u64` | `Option<PlanTombstone>` | The tombstone recorded when `plan_id` was soft-deleted, or `None` when the plan was not soft-deleted. |
| `deactivate_page` | `merchant: Address`, `start: u32`, `limit: u32` | `u32` | Deactivate up to `limit` of `merchant`'s plans, starting at position `start` of its plan index. |
| `set_plan_active` | `merchant: Address`, `plan_id: u64`, `active: bool` | `()` | Activate or deactivate a plan. |
| `set_plan_expiry` | `merchant: Address`, `plan_id: u64`, `expiry_ledger: Option<u32>` | `()` | Set, move or clear the ledger at which a plan stops accepting new subscribers. |
| `set_plan_paused` | `merchant: Address`, `plan_id: u64`, `paused: bool` | `()` | Alias for `set_plan_charges_paused`. |
| `upgrade_history` | — | `Vec<UpgradeRecord>` | Get the contract's upgrade history. |
| `set_plan_fee_bps` | `merchant: Address`, `plan_id: u64`, `fee_bps: Option<u32>` | `()` | Set, change or clear a plan's protocol fee override. |
| `soft_delete_plan` | `merchant: Address`, `plan_id: u64`, `reason: String` | `()` | Retire a plan with a tombstone reason while keeping it readable. |
| `token_plan_count` | `token: Address` | `u32` | How many plans accept `token`, active or not. |
| `accept_plan_owner` | `new_owner: Address`, `plan_id: u64` | `()` | Accept a proposed ownership transfer. |
| `get_plan_template` | `template_id: u64` | `PlanTemplate` | A plan template by ID. |
| `list_plans_by_tag` | `tag: String`, `start_id: u64`, `limit: u32` | `Vec<PlanListing>` | Listing rows for plans that carry `tag`, in the same order and paging as `list_plans`. |
| `plan_charge_terms` | `plan_id: u64` | `PlanChargeTerms` | The plan fields that settling a charge needs (merchant, token, period and the charges-paused flag), in one call. |
| `plan_grace_period` | `plan_id: u64` | `u64` | Grace window in seconds for new mandates against `plan_id`. |
| `plan_trial_period` | `plan_id: u64` | `u64` | The plan's free trial length in seconds; `0` means none. |
| `set_plan_metadata` | `merchant: Address`, `plan_id: u64`, `metadata: PlanMetadata` | `()` | Publish or replace a plan's metadata hashes: SHA-256 digests of the display name, description and image a frontend shows for the plan, each optional. |
| `plan_expiry_ledger` | `plan_id: u64` | `Option<u32>` | The ledger at which `plan_id` stops accepting new subscribers, or `None` when the plan never expires. |
| `propose_plan_owner` | `merchant: Address`, `plan_id: u64`, `new_owner: Address` | `()` | Propose transferring a plan to `new_owner`. |
| `set_plan_setup_fee` | `merchant: Address`, `plan_id: u64`, `setup_fee: i128` | `()` | Set a plan's one-time setup fee, in the token's smallest unit. |
| `list_plans_by_token` | `token: Address`, `start: u32`, `limit: u32` | `Vec<u64>` | Search the catalogue for every plan that accepts `token`, active or not, oldest first. |
| `merchant_plan_count` | `merchant: Address` | `u32` | How many plans `merchant` has published, active or not. |
| `plan_charges_paused` | `plan_id: u64` | `bool` | Whether charging is paused for `plan_id`. |
| `set_plan_categories` | `merchant: Address`, `plan_id: u64`, `categories: Vec<String>` | `()` | Replace a plan's category tags, for example `saas`, `media` or `services`. |
| `token_plan_listings` | `token: Address`, `start: u32`, `limit: u32` | `Vec<PlanListing>` | Listing rows for the plans accepting `token`, in the same order and paging as `token_plans`. |
| `create_plan_template` | `name: String`, `description: String`, `period: u64`, `keeper_bps: u32` | `u64` | Create a plan template that any merchant can publish plans from. |
| `accept_merchant_owner` | `merchant: Address`, `new_owner: Address`, `start: u32`, `limit: u32` | `u32` | Accept a proposed catalogue ownership transfer. |
| `estimate_storage_cost` | `operation: StorageOperation` | `i128` | Estimate the XLM rent, in stroops, of the storage a Payflow operation creates: publishing a plan, opening a vault balance or opening a mandate. |
| `next_plan_template_id` | — | `u64` | The ID the next plan template will get. |
| `set_plan_grace_period` | `merchant: Address`, `plan_id: u64`, `grace_period_secs: u64` | `()` | Set a plan's grace window in seconds. |
| `set_plan_trial_period` | `merchant: Address`, `plan_id: u64`, `trial_period_secs: u64` | `()` | Set a plan's free trial length in seconds. |
| `merchant_plan_listings` | `merchant: Address`, `start: u32`, `limit: u32` | `Vec<PlanListing>` | Listing rows for the plans `merchant` published, in the same order and paging as `merchant_plans`. |
| `plan_activation_ledger` | `plan_id: u64` | `Option<u32>` | The ledger from which `plan_id` accepts new subscribers, or `None` when it has no activation schedule. |
| `propose_merchant_owner` | `merchant: Address`, `new_owner: Address` | `()` | Propose transferring all of `merchant`'s plans to `new_owner`. |
| `plan_minimum_commitment` | `plan_id: u64` | `u32` | Minimum billing periods required before cancellation. |
| `set_plan_charges_paused` | `merchant: Address`, `plan_id: u64`, `paused: bool` | `()` | Pause or resume charging for every mandate against one plan. |
| `set_plan_partial_charge` | `merchant: Address`, `plan_id: u64`, `allow_partial_charge: bool` | `()` | Allow or forbid partial charges on a plan. |
| `set_plan_max_subscribers` | `merchant: Address`, `plan_id: u64`, `max_subscribers: u32` | `()` | Set, change or remove the most mandates that may be open on a plan at once. |
| `create_plan_from_template` | `merchant: Address`, `template_id: u64`, `token: Address`, `amount: i128` | `u64` | Publish a plan from a template, supplying only the token it is priced in and the price. |
| `pre_charge_notice_ledgers` | `plan_id: u64` | `u32` | The plan's pre-charge notice window in ledgers; `0` means notices are off. |
| `set_subscription_contract` | `subscription: Address` | `()` | Configure the subscription contract whose address cannot be used as a plan token. |
| `set_plan_activation_ledger` | `merchant: Address`, `plan_id: u64`, `activation_ledger: Option<u32>` | `()` | Schedule, move or clear the ledger at which a plan becomes subscribable, for coordinated launches. |
| `set_plan_pre_charge_notice` | `merchant: Address`, `plan_id: u64`, `pre_charge_notice_ledgers: u32` | `()` | Set how many ledgers before a charge falls due a `ChargeUpcoming` notice may be emitted for mandates on this plan, so the backend can warn subscribers ahead of the debit. |
| `set_plan_minimum_commitment` | `merchant: Address`, `plan_id: u64`, `minimum_periods: u32` | `()` | Set the minimum number of billing periods a mandate must complete before its subscriber may cancel it. |

## vault

Holds subscriber funds. Custody is deliberately separate from billing, so the
two can be audited independently.

| Function | Parameters | Returns | What it does |
|---|---|---|---|
| `admin` | — | `Address` | Admin address configured for this vault. |
| `debit` | `user: Address`, `token: Address`, `to: Address`, `amount: i128` | `()` | Debit a subscriber and pay `to`. |
| `pause` | `admin: Address` | `()` | Activate the emergency pause. |
| `health` | — | `ContractHealth` | Read-only deployment identity and wiring information. |
| `paused` | — | `bool` | Whether the vault is in emergency pause. |
| `balance` | `user: Address`, `token: Address` | `i128` | Total balance of `user` in `token` held in the vault, reserved or not. |
| `deposit` | `user: Address`, `token: Address`, `amount: i128` | `()` | Move `amount` of `token` from the subscriber's wallet into the vault. |
| `unpause` | `admin: Address` | `()` | Deactivate the emergency pause, re-enabling debit operations. |
| `version` | — | `String` | This contract's name and version, as `name@semver`, for example `payflow-vault@1.0.0`. |
| `balances` | `user: Address`, `tokens: Vec<Address>` | `Vec<i128>` | Balances of `user` for each token in `tokens`, in the same order as `tokens`. |
| `operator` | `subscriber: Address` | `Option<Address>` | The operator `subscriber` designated for `deposit_for`, if any. |
| `reserved` | `user: Address`, `token: Address`, `mandate_id: u64` | `i128` | The reserve `user` earmarked for `mandate_id` in `token`. 0 when none is set. |
| `withdraw` | `user: Address`, `token: Address`, `amount: i128` | `()` | Return uncommitted funds to the subscriber. |
| `can_debit` | `user: Address`, `token: Address`, `mandate_id: u64`, `amount: i128` | `bool` | Whether `debit_mandate(user, token, mandate_id, _, amount)` would succeed right now on balance and spend-limit grounds: the unreserved balance plus the mandate's reserve covers `amount`, and the subscriber's spend limit has room for it. |
| `debitable` | `user: Address`, `token: Address`, `mandate_id: u64` | `i128` | The most `debit_mandate` could take for `mandate_id` right now: the unreserved balance plus the mandate's own reserve, limited by what is left of the subscriber's spend limit. |
| `sweep_dust` | `user: Address`, `token: Address`, `threshold: i128` | `i128` | Sweep a sub-threshold leftover balance back to the subscriber. |
| `can_deposit` | `user: Address`, `token: Address` | `bool` | Whether `user` may deposit `token` into the vault. |
| `debit_split` | `user: Address`, `token: Address`, `to_a: Address`, `amount_a: i128`, `to_b: Address`, `amount_b: i128` | `()` | Debit a subscriber once and pay two recipients from that debit. |
| `deposit_cap` | `user: Address`, `token: Address` | `i128` | The deposit cap for (user, token). |
| `deposit_for` | `operator: Address`, `subscriber: Address`, `token: Address`, `amount: i128` | `()` | Deposit `amount` of `token` from `operator`'s wallet into `subscriber`'s vault balance. |
| `min_balance` | — | `i128` | The minimum balance a `withdraw` or `withdraw_to` must leave behind. 0 means no minimum. |
| `set_reserve` | `user: Address`, `token: Address`, `mandate_id: u64`, `amount: i128` | `()` | Earmark `amount` of the subscriber's `token` balance for one mandate, replacing any reserve it already had. |
| `spend_limit` | `user: Address`, `token: Address` | `SpendLimit` | The user's stored spending limit. |
| `withdraw_to` | `user: Address`, `token: Address`, `to: Address`, `amount: i128` | `()` | Return uncommitted funds to a destination chosen by the subscriber. |
| `accept_admin` | `new_admin: Address` | `()` | Accept a pending admin handover. |
| `set_operator` | `subscriber: Address`, `operator: Option<Address>` | `()` | Designate the account allowed to deposit into `subscriber`'s vault balance on their behalf with `deposit_for`, for example a custody wallet that tops the subscriber up. |
| `set_reserves` | `user: Address`, `token: Address`, `updates: Vec<ReserveUpdate>` | `()` | Replace several mandate reserves while writing the aggregate reserved total only once. |
| `subscription` | — | `Address` | Address of the subscription contract currently allowed to debit funds. |
| `upgrade_wasm` | `new_wasm_hash: BytesN<32>` | `()` | Replace this contract's wasm with code at `new_wasm_hash`. |
| `withdraw_all` | `user: Address`, `token: Address` | `i128` | Withdraw the entire balance in one call. |
| `debit_mandate` | `user: Address`, `token: Address`, `mandate_id: u64`, `to: Address`, `amount: i128` | `()` | Debit a subscriber on behalf of one mandate. |
| `propose_admin` | `new_admin: Address` | `()` | Propose handing the admin role to `new_admin`. |
| `token_allowed` | `token: Address` | `bool` | Whether `token` is on the allowlist. |
| `top_up_target` | `user: Address`, `token: Address`, `mandate_id: u64`, `charge_amount: i128`, `periods: u32` | `i128` | Amount the subscriber would need to deposit for `periods` charges of `charge_amount` each under `mandate_id`. |
| `trusted_vault` | `vault: Address` | `bool` | Whether `vault` is trusted to credit balances in this vault. |
| `allowed_tokens` | — | `Vec<Address>` | The current token allowlist. |
| `get_balance_at` | `user: Address`, `token: Address`, `ledger: u32` | `Option<i128>` | The balance `user` held in `token` at `ledger`, from the newest snapshot taken at or before it, or `None` when no snapshot reaches that far back: snapshots were disabled, the pair had not changed balance yet, or the snapshot has expired or been pruned. |
| `reserved_total` | `user: Address`, `token: Address` | `i128` | Total reserved by `user` in `token` across every mandate. |
| `cancel_recovery` | — | `()` | Cancel a pending social recovery during its delay. |
| `recovery_config` | — | `Option<RecoveryConfig>` | The social-recovery configuration fixed at deployment, or `None` when recovery is disabled. |
| `reserve_cap_bps` | — | `u32` | The largest share of a subscriber's balance that may be reserved, in basis points, as fixed when this vault was deployed. |
| `set_deposit_cap` | `user: Address`, `token: Address`, `amount: i128` | `()` | Cap how much a subscriber may hold for one token. |
| `set_min_balance` | `admin: Address`, `min: i128` | `()` | Set the minimum balance a subscriber must keep, per token, after a `withdraw` or `withdraw_to`, in the token's smallest unit. |
| `set_spend_limit` | `user: Address`, `token: Address`, `amount: i128`, `window_secs: u64` | `()` | Set or replace a per-period ceiling on total debits for `(user, token)`, across all of the user's mandates in that token. |
| `upgrade_history` | — | `Vec<UpgradeRecord>` | Get the contract's upgrade history. |
| `cooldown_ends_at` | `user: Address`, `token: Address` | `u32` | Ledger sequence at which `user`'s current exit window for `token` closes, or 0 when none is open. |
| `cooldown_ledgers` | — | `u32` | Length of the fee-free exit window after a deposit, in ledgers. 0 means there is none. |
| `pending_recovery` | — | `Option<PendingRecovery>` | The recovery request waiting for its delay, if any. |
| `set_subscription` | `subscription: Address` | `()` | Point the vault at the subscription contract allowed to debit it. |
| `allowlist_enabled` | — | `bool` | Whether the token allowlist is enforced. |
| `complete_recovery` | — | `()` | Complete a pending social recovery after its delay has elapsed. |
| `credit_from_vault` | `from_vault: Address`, `user: Address`, `token: Address`, `amount: i128` | `i128` | Credit `user`'s balance in this vault for tokens sent by a trusted peer vault. |
| `initiate_recovery` | `signers: Vec<Address>`, `new_owner: Address` | `()` | Start a social recovery of the vault owner role. |
| `set_token_allowed` | `token: Address`, `allowed: bool` | `()` | Add or remove one token from the allowlist. |
| `set_trusted_vault` | `vault: Address`, `trusted: bool` | `()` | Register or unregister a peer vault contract that may call `credit_from_vault` on this vault. |
| `snapshot_interval` | — | `u32` | Minimum ledgers between balance snapshots of one (user, token) pair. 0 means snapshots are disabled. |
| `emergency_withdraw` | `subscriber: Address`, `token: Address` | `i128` | Release all per-mandate reserves held for `subscriber` in `token`, making their full vault balance withdrawable when a merchant becomes unresponsive. |
| `set_allowed_tokens` | `admin: Address`, `tokens: Vec<Address>` | `()` | Replace the complete list of approved SEP-41 token addresses. |
| `unreserved_balance` | `user: Address`, `token: Address` | `i128` | The part of `user`'s `token` balance not reserved for any mandate: what `withdraw` and non-mandate debits can reach. |
| `balance_snapshot_at` | `user: Address`, `token: Address`, `ledger: u32` | `Option<BalanceSnapshot>` | The newest balance snapshot of (user, token) taken at or before `ledger`, with the ledger it was taken at, or `None` when there is none. |
| `debit_multi_mandate` | `user: Address`, `token: Address`, `mandate_id: u64`, `legs: Vec<(Address, i128)>` | `()` | Debit a subscriber once and pay multiple recipients from that debit. |
| `debit_split_mandate` | `user: Address`, `token: Address`, `mandate_id: u64`, `to_a: Address`, `amount_a: i128`, `to_b: Address`, `amount_b: i128` | `()` | `debit_split` on behalf of one mandate: the mandate's own reserve is spendable too and is drawn down first. |
| `withdrawal_cosigner` | `subscriber: Address` | `Option<Address>` | The co-signer `subscriber` designated for large withdrawals, if any. |
| `estimate_storage_cost` | `operation: StorageOperation` | `i128` | Estimate the XLM rent, in stroops, of the storage a Payflow operation creates: publishing a plan, opening a vault balance or opening a mandate. |
| `low_balance_threshold` | `user: Address`, `token: Address` | `i128` | The balance below which a charge raises a `LowBalance` alert for `(user, token)`. 0 means no alert is set. |
| `set_allowlist_enabled` | `enabled: bool` | `()` | Turn the token allowlist on or off. |
| `set_snapshot_interval` | `admin: Address`, `interval_ledgers: u32` | `()` | Set how often balance snapshots are taken: the minimum ledgers between two snapshots of one (user, token) balance. |
| `set_withdrawal_cosigner` | `subscriber: Address`, `cosigner: Address` | `()` | Designate `cosigner` as the second signer `subscriber`'s large withdrawals need. |
| `transfer_between_vaults` | `user: Address`, `token: Address`, `to_vault: Address`, `amount: i128` | `()` | Move `user`'s funds from this vault contract to another vault contract owned by the same admin, in one atomic call. |
| `committed_vs_free_balance` | `user: Address`, `token: Address` | `CommittedVsFreeBalance` | A subscriber's total committed balance (locked for active mandates) versus the part that is freely withdrawable. |
| `set_low_balance_threshold` | `user: Address`, `token: Address`, `threshold: i128` | `()` | Set the balance of `token` below which a charge raises a `LowBalance` alert for `user`. |
| `large_withdrawal_threshold` | — | `i128` | The amount above which a withdrawal needs the subscriber's co-signer. 0 means no threshold. |
| `remove_withdrawal_cosigner` | `subscriber: Address` | `()` | Remove `subscriber`'s withdrawal co-signer, after which every withdrawal needs only the subscriber's signature again. |
| `set_large_withdrawal_threshold` | `admin: Address`, `threshold: i128` | `()` | Set the amount above which a withdrawal needs the subscriber's co-signer. |

## subscription

The billing engine.

| Function | Parameters | Returns | What it does |
|---|---|---|---|
| `admin` | — | `Address` | Address of the contract administrator. |
| `vault` | — | `Address` | Address of the configured vault contract. |
| `cancel` | `subscriber: Address`, `mandate_id: u64` | `()` | Terminate a mandate permanently. |
| `charge` | `keeper: Address`, `mandate_id: u64` | `ChargeResult` | Execute a due charge. |
| `health` | — | `ContractHealth` | Read-only deployment identity and linked contract addresses. |
| `is_due` | `mandate_id: u64` | `bool` | True when `charge` would succeed on timing, status and activation ledger grounds. |
| `refund` | `merchant: Address`, `mandate_id: u64`, `amount: i128` | `()` | Refund part of what this mandate paid the merchant. |
| `fee_bps` | — | `u32` | Protocol fee in basis points a mandate opened now would get. |
| `upgrade` | `subscriber: Address`, `mandate_id: u64`, `new_plan_id: u64` | `()` | Move a mandate onto a different plan. |
| `version` | — | `String` | This contract's name and version, as `name@semver`, for example `payflow-subscription@1.0.0`. |
| `operator` | — | `Option<Address>` | The address holding the operator role, if any. |
| `set_seats` | `subscriber: Address`, `mandate_id: u64`, `seats: u32` | `()` | Change the seat count on an active mandate. |
| `subscribe` | `subscriber: Address`, `plan_id: u64`, `token: Address`, `max_charges: u32`, `max_total: i128`, `referrer: Option<Address>` | `u64` | Open a mandate against a published plan. |
| `set_paused` | `subscriber: Address`, `mandate_id: u64`, `paused: bool` | `()` | Pause or resume billing without losing the mandate's history. |
| `cancel_page` | `subscriber: Address`, `start: u32`, `limit: u32` | `u32` | Permanently cancel every cancellable mandate in one page of the subscriber's index. |
| `end_mandate` | `merchant: Address`, `mandate_id: u64` | `()` | End a mandate from the merchant's side, for example when the service is discontinued. |
| `get_mandate` | `mandate_id: u64` | `Mandate` | Look up a mandate by its unique ID. |
| `pause_until` | `subscriber: Address`, `mandate_id: u64`, `until: u64` | `()` | Pause billing until a given date, without needing a transaction from the subscriber afterwards. |
| `pending_fee` | — | `Option<PendingFee>` | The scheduled fee change that has not been activated, if any. |
| `set_fee_bps` | `admin: Address`, `new_bps: u32`, `effective_at: u64` | `()` | Schedule a protocol fee change. |
| `accept_admin` | `new_admin: Address` | `()` | Accept a pending admin handover. |
| `activate_fee` | — | `u32` | Write a scheduled fee that has reached its ledger as the current fee and return it. |
| `charge_batch` | `operator: Address`, `mandate_ids: Vec<u64>` | `Vec<BatchChargeResult>` | Charge several mandates in one transaction. |
| `charge_extra` | `keeper: Address`, `mandate_id: u64`, `amount: i128` | `ChargeResult` | Settle the subscriber's single pre-authorized additional charge. |
| `due_mandates` | `merchant: Address`, `start: u32`, `limit: u32` | `Vec<u64>` | Ids of due mandates opened against `merchant`'s plans, in index order. |
| `mandate_info` | `mandate_id: u64` | `MandateTerms` | The mandate view: everything `mandate_terms` returns, including the estimated `next_charge_ledger` at which `charge` would accept the next charge as due. |
| `quote_charge` | `mandate_id: u64` | `ChargeQuote` | Read-only preview of what `charge` would pay right now. |
| `report_usage` | `merchant: Address`, `mandate_id: u64`, `amount: i128` | `()` | Enable metered billing for a mandate by setting its per-period ceiling and report actual usage for the current billing period. |
| `set_operator` | `admin: Address`, `operator: Address` | `()` | Give `operator` the operator role, replacing any current one. |
| `subscribe_at` | `subscriber: Address`, `plan_id: u64`, `token: Address`, `max_charges: u32`, `max_total: i128`, `start: u64`, `start_ledger: Option<u32>`, `referrer: Option<Address>` | `u64` | Open a mandate whose first charge falls due at `start` rather than now, so a subscriber can set up billing ahead of time. |
| `upgrade_wasm` | `new_wasm_hash: BytesN<32>` | `()` | Replace this contract's wasm with code at `new_wasm_hash`. |
| `estimated_end` | `mandate_id: u64` | `Option<u64>` | Estimate when the mandate's final capped charge is scheduled. |
| `mandate_terms` | `mandate_id: u64` | `MandateTerms` | Read the mandate's price, billing period, fees, caps, pause state and next scheduled charge in one call. |
| `mark_past_due` | `mandate_id: u64` | `()` | Mark a due mandate as past due when the subscriber's vault balance is too low to settle it. |
| `min_fee_delay` | — | `u32` | Fewest ledgers between scheduling a fee change and it taking effect. |
| `pending_usage` | `mandate_id: u64` | `i128` | Pending metered usage for `mandate_id` for the current billing period, as reported by the merchant. |
| `plan_mandates` | `plan_id: u64`, `start: u32`, `limit: u32` | `Vec<u64>` | Ids of the mandates opened against plan `plan_id`, oldest first, starting at position `start`. |
| `plan_registry` | — | `Address` | Address of the configured plan registry contract. |
| `propose_admin` | `new_admin: Address` | `()` | Propose handing the admin role to `new_admin`. |
| `quote_upgrade` | `mandate_id: u64`, `new_plan_id: u64` | `ProrationQuote` | Read-only preview of what `upgrade` to `new_plan_id` would charge right now. |
| `delete_mandate` | `subscriber: Address`, `mandate_id: u64` | `()` | Permanently delete a cancelled or completed mandate and record its ID in the tombstone set so it can never be recycled. |
| `dispute_charge` | `subscriber: Address`, `mandate_id: u64` | `()` | Flag a settled charge under a mandate as disputed. |
| `pause_protocol` | `admin: Address` | `()` | Stop new mandates from being created. |
| `attach_discount` | `merchant: Address`, `mandate_id: u64`, `discount_bps: u32`, `discount_charges: u32` | `()` | Attach a discount to an open mandate. |
| `dispute_timeout` | — | `u32` | The ledger count a dispute waits for the merchant. |
| `expire_past_due` | `mandate_id: u64` | `()` | Cancel a past-due mandate after the merchant-set grace period has elapsed. |
| `mandate_dispute` | `mandate_id: u64` | `Option<Dispute>` | The mandate's open dispute, or `None` when none is open. |
| `next_mandate_id` | — | `u64` | The id the next opened mandate will get (skipping any tombstoned or already-occupied ids). |
| `protocol_paused` | — | `bool` | Whether the admin has paused the protocol. |
| `remove_operator` | `admin: Address` | `()` | Remove the operator. |
| `resolve_dispute` | `merchant: Address`, `mandate_id: u64`, `refund_amount: i128` | `()` | Answer a dispute: close it and optionally refund the subscriber. |
| `set_max_charges` | `subscriber: Address`, `mandate_id: u64`, `max_charges: u32` | `()` | Raise or lower a mandate's `max_charges` (0 = unlimited). |
| `set_spend_limit` | `subscriber: Address`, `mandate_id: u64`, `amount: i128`, `window_ledgers: u32` | `()` | Set, change or clear the rolling-window spending limit of a mandate. |
| `simulate_charge` | `keeper: Address`, `mandate_id: u64` | `ChargeSimulation` | Preview the exact recipients and amounts the next `charge` would transfer, without requiring authorization or changing state. |
| `subscribe_batch` | `subscribers: Vec<Address>`, `plan_id: u64`, `token: Address`, `max_charges: u32`, `max_total: i128`, `referrer: Option<Address>` | `Vec<u64>` | Open one mandate per subscriber against the same plan in a single transaction, for onboarding many accounts at once. |
| `upgrade_history` | — | `Vec<UpgradeRecord>` | Get the contract's upgrade history. |
| `upgrade_mandate` | `subscriber: Address`, `mandate_id: u64`, `new_plan_id: u64` | `i128` | Move a mandate onto another plan and return the prorated credit. |
| `finalize_dispute` | `mandate_id: u64` | `()` | Close a dispute the merchant never answered, once its resolution timeout has passed. |
| `transfer_mandate` | `subscriber: Address`, `new_subscriber: Address`, `mandate_id: u64`, `subscriber_position: u32` | `()` | Move a mandate to `new_subscriber` in one call that both parties sign, for example when a company changes accounts. |
| `unpause_protocol` | `admin: Address` | `()` | Allow new mandates again after `pause_protocol`. |
| `mandate_setup_fee` | `mandate_id: u64` | `i128` | One-time setup fee still owed by this mandate; `0` means none is configured or it has already been paid. |
| `merchant_mandates` | `merchant: Address`, `start: u32`, `limit: u32` | `Vec<u64>` | Ids of the mandates opened against `merchant`'s plans, oldest first, starting at position `start`. |
| `subscribe_with_id` | `subscriber: Address`, `plan_id: u64`, `token: Address`, `mandate_id: u64`, `max_charges: u32`, `max_total: i128`, `referrer: Option<Address>` | `u64` | Open a mandate against a published plan with an explicitly requested `mandate_id`. |
| `cancel_with_reason` | `subscriber: Address`, `mandate_id: u64`, `reason: u32` | `()` | Terminate a mandate permanently and record why. |
| `charge_batch_limit` | — | `u32` | Most mandates one `charge_batch` may take. |
| `flag_failed_charge` | `mandate_id: u64` | `bool` | Record that a due charge fails, and notify the merchant the first time it does. |
| `is_in_grace_period` | `mandate_id: u64` | `bool` | Whether `mandate_id` is inside the grace window it was opened with, so a wallet can warn the subscriber before the mandate lapses. |
| `plan_mandate_count` | `plan_id: u64` | `u32` | Number of mandates ever opened against plan `plan_id` (from #134). |
| `calculate_proration` | `old_amount: i128`, `new_amount: i128`, `old_period: u64`, `next_charge: u64`, `now: u64` | `i128` | Pure view function for the prorated upgrade credit. |
| `first_failed_charge` | `mandate_id: u64` | `Option<u64>` | When the mandate's current run of failed charges was first flagged by `flag_failed_charge`, or `None` if its last charge attempt has not been flagged as failed. |
| `mandate_spend_limit` | `mandate_id: u64` | `SpendLimit` | The mandate's rolling-window spending limit. |
| `set_dispute_timeout` | `admin: Address`, `ledger_count: u32` | `()` | Change how long a dispute waits for the merchant before it can be finalized. |
| `set_protocol_paused` | `paused: bool` | `()` | Pause or resume the whole protocol during an incident. |
| `subscriber_mandates` | `subscriber: Address`, `start: u32`, `limit: u32` | `Vec<u64>` | Ids of the mandates `subscriber` opened, oldest first, starting at position `start`. |
| `accept_mandate_owner` | `new_subscriber: Address`, `mandate_id: u64` | `()` | Accept a pending mandate ownership transfer. |
| `cancel_plan_mandates` | `plan_id: u64`, `merchant: Address`, `tokens: Vec<Address>`, `period: u64` | `u32` | Cancel the mandates of a plan the registry is deleting. |
| `committed_per_period` | `subscriber: Address`, `token: Address`, `period_secs: u64` | `i128` | Total committed spend of `subscriber` in `token` per `period_secs`, normalising mandates with different billing periods to the period the caller asks about. |
| `estimated_end_detail` | `mandate_id: u64` | `Option<EstimatedEnd>` | `estimated_end` expressed as a timestamp, an expected ledger sequence and a period count, so UIs need no extra math. |
| `mandate_grace_period` | `mandate_id: u64` | `u64` | Grace window in seconds frozen into `mandate_id` when it was opened. |
| `mandate_trial_period` | `mandate_id: u64` | `u64` | Free trial length in seconds frozen into this mandate at sign-up; `0` means no trial. |
| `set_extra_charge_cap` | `subscriber: Address`, `mandate_id: u64`, `cap: i128` | `()` | Set or revoke a one-time authorization for an additional charge. |
| `estimate_storage_cost` | `operation: StorageOperation` | `i128` | Estimate the XLM rent, in stroops, of the storage a Payflow operation creates: publishing a plan, opening a vault balance or opening a mandate. |
| `is_mandate_tombstoned` | `mandate_id: u64` | `bool` | Whether `mandate_id` has been deleted and permanently tombstoned. |
| `plan_subscriber_count` | `plan_id: u64` | `u32` | Number of currently-open mandates against `plan_id`; the count the plan's `max_subscribers` cap is checked against (from #158). |
| `propose_mandate_owner` | `subscriber: Address`, `mandate_id: u64`, `new_subscriber: Address`, `subscriber_position: u32` | `()` | Propose moving a mandate to `new_subscriber`. |
| `merchant_mandate_count` | `merchant: Address` | `u32` | How many mandates have been opened against `merchant`'s plans. |
| `notify_upcoming_charge` | `mandate_id: u64` | `u64` | Announce a mandate's next charge before it falls due. |
| `plan_committed_revenue` | `plan_id: u64`, `token: Address` | `i128` | Committed revenue per period for `plan_id` and `token`, normalized to the plan's billing period. |
| `set_charge_batch_limit` | `operator: Address`, `limit: u32` | `()` | Set how many mandates one `charge_batch` may take. |
| `subscribe_with_deposit` | `subscriber: Address`, `plan_id: u64`, `token: Address`, `max_charges: u32`, `max_total: i128`, `deposit: i128`, `referrer: Option<Address>` | `u64` | Fund the vault and open a mandate in one transaction, so a new subscriber signs once instead of signing a deposit and then a subscribe — the gap between the two is where sign-ups were lost. |
| `mandate_creation_paused` | — | `bool` | Whether `pause_protocol` is in force. |
| `cancel_deleted_plan_page` | `plan_id: u64` | `u32` | Cancel the next page of mandates on an already deleted plan and return how many are still to be scanned. |
| `subscriber_mandate_count` | `subscriber: Address` | `u32` | How many mandates `subscriber` has opened, in any state. |
| `plan_committed_per_period` | `plan_id: u64`, `token: Address` | `i128` | Committed amount per period for `plan_id` in `token`, normalized to that plan's billing period. |
| `can_notify_upcoming_charge` | `mandate_id: u64` | `bool` | Whether `notify_upcoming_charge` would emit a notice for `mandate_id` right now. |
| `mandate_minimum_commitment` | `mandate_id: u64` | `u32` | Minimum committed billing periods frozen into `mandate_id` when it was opened. |
| `extend_merchant_mandates_ttl` | `merchant: Address`, `start: u32`, `limit: u32` | `u32` | Extend the storage TTL of a page of `merchant`'s open mandates in one call, instead of one transaction per mandate. |
| `subscriber_mandate_summaries` | `subscriber: Address`, `start: u32`, `limit: u32` | `Vec<MandateSummary>` | Summaries of the mandates `subscriber` opened, oldest first, starting at position `start`. |

## Main types

```rust
pub struct Plan {
    pub accepted_tokens: Vec<Address>,
    pub active: bool,
    pub allow_partial_charge: bool,
    pub amount: i128,
    pub available_until: u64,
    pub categories: Vec<String>,
    pub category: Symbol,
    pub description: String,
    pub id: u64,
    pub keeper_bps: u32,
    pub max_subscribers: u32,
    pub merchant: Address,
    pub name: String,
    pub payout: Address,
    pub period: u64,
    pub referral_bps: u32,
    pub retry_window_ledgers: Option<u32>,
    pub successor_id: u64,
    pub terms_uri: String,
}

pub struct Mandate {
    pub amount: i128,
    pub charges_made: u32,
    pub created_at: u64,
    pub discount_bps: u32,
    pub discount_charges: u32,
    pub extra_charge_cap: i128,
    pub extra_charge_merchant_received: i128,
    pub extra_charge_used: bool,
    pub fee_bps: u32,
    pub id: u64,
    pub keeper_bps: u32,
    pub last_charge: u64,
    pub max_amount: i128,
    pub max_charges: u32,
    pub max_pause_secs: u64,
    pub max_total: i128,
    pub merchant: Address,
    pub minimum_commitment: u32,
    pub next_charge: u64,
    pub paused_until: u64,
    pub payout: Address,
    pub period: u64,
    pub plan_id: u64,
    pub plan_snapshot: PlanSnapshot,
    pub referral_bps: u32,
    pub referrer: Option<Address>,
    pub refunded: i128,
    pub seats: u32,
    pub start_ledger: Option<u32>,
    pub status: MandateStatus,
    pub subscriber: Address,
    pub token: Address,
    pub total_spent: i128,
}

pub struct ChargeResult {
    pub charges_made: u32,
    pub completed: bool,
    pub fee: i128,
    pub merchant_amount: i128,
    pub next_charge: u64,
}

pub enum MandateStatus { Active, Paused, Cancelled, Completed, PastDue }
```

A `MandateStatus` read from contract state decodes as a one-element vector,
for example `["Active"]` from `scValToNative`, not as a bare string.

## Events

Topic 0 is the event name shown here. The **Topics** column follows it in
order; the **Data** fields are a map in the data section.

`charged.amount` is the **merchant's** share. The subscriber paid
`amount + fee + tip + referral`.

### plan-registry

| Event | Topics | Data |
|---|---|---|
| `plan_created` | `merchant`, `plan_id` | `accepted_tokens`, `amount`, `period`, `name`, `description`, `keeper_bps`, `category`, `terms_uri`, `available_until`, `referral_bps`, `payout`, `max_subscribers`, `retry_window_ledgers`, `trial_period_secs`, `setup_fee` |
| `plan_deleted` | `merchant`, `plan_id` | `remaining` |
| `plan_expired` | `merchant`, `plan_id` | `expiry_ledger` |
| `plan_renamed` | `merchant`, `plan_id` | `name` |
| `plan_tags_set` | `merchant`, `plan_id` | `tags` |
| `plans_created` | `merchant` | `plan_ids` |
| `plan_expiry_set` | `merchant`, `plan_id` | `expiry_ledger` |
| `plan_fee_bps_set` | `merchant`, `plan_id` | `fee_bps` |
| `profile_updated` | `merchant` | `name`, `url` |
| `plan_setup_fee_set` | `merchant`, `plan_id` | `setup_fee` |
| `plan_soft_deleted` | `merchant`, `plan_id` | `reason` |
| `plan_transferred` | `merchant`, `plan_id` | `new_owner` |
| `contract_upgraded` | `admin` | `new_wasm_hash` |
| `plan_successor_set` | `merchant`, `plan_id` | `successor_id` |
| `plan_activation_set` | `merchant`, `plan_id` | `activation_ledger` |
| `plan_categories_set` | `merchant`, `plan_id` | `categories` |
| `plan_status_changed` | `merchant`, `plan_id` | `active` |
| `plan_grace_period_set` | `merchant`, `plan_id` | `grace_period_secs` |
| `plan_trial_period_set` | `merchant`, `plan_id` | `trial_period_secs` |
| `plan_metadata_updated` | `merchant`, `plan_id` | `name_hash`, `description_hash`, `image_hash` |
| `plan_template_created` | `admin`, `template_id` | `name`, `description`, `period`, `keeper_bps` |
| `plan_partial_charge_set` | `merchant`, `plan_id` | `allow_partial_charge` |
| `plan_max_subscribers_set` | `merchant`, `plan_id` | `max_subscribers` |
| `plan_ownership_proposed` | `merchant`, `plan_id` | `new_owner` |
| `plan_pre_charge_notice_set` | `merchant`, `plan_id` | `pre_charge_notice_ledgers` |
| `merchant_plan_transferred` | `merchant`, `plan_id` | `new_owner` |
| `plan_charges_paused_changed` | `merchant`, `plan_id` | `paused` |
| `plan_minimum_commitment_set` | `merchant`, `plan_id` | `minimum_periods` |
| `merchant_ownership_proposed` | `merchant`, `new_owner` | — |

### vault

| Event | Topics | Data |
|---|---|---|
| `debit` | `user`, `token`, `to` | `amount`, `balance` |
| `deposit` | `user`, `token` | `amount`, `balance` |
| `withdraw` | `user`, `token` | `amount`, `balance` |
| `dust_swept` | `user`, `token` | `amount`, `threshold`, `balance` |
| `low_balance` | `user`, `token` | `deficit` |
| `reserve_set` | `user`, `token`, `mandate_id` | `amount`, `reserved_total` |
| `withdraw_to` | `user`, `to`, `token` | `amount`, `balance` |
| `operator_set` | `subscriber` | `operator` |
| `paused_event` | `admin` | — |
| `deposit_cap_set` | `user`, `token` | `cap` |
| `min_balance_set` | `admin` | `min` |
| `unpaused_event` | `admin` | — |
| `vault_transfer` | `user`, `token`, `from_vault`, `to_vault` | `amount`, `from_balance`, `to_balance` |
| `contract_upgraded` | `admin` | `new_wasm_hash` |
| `delegated_deposit` | `operator`, `subscriber`, `token` | `amount`, `balance` |
| `emergency_withdraw` | `subscriber` | `amount` |
| `recovery_cancelled` | `owner` | — |
| `recovery_completed` | `old_owner`, `new_owner` | — |
| `recovery_initiated` | `owner`, `new_owner` | `execute_after` |
| `cooldown_withdrawal` | `user`, `token` | `amount`, `released_reserves`, `cooldown_ends_at` |
| `snapshot_interval_set` | `admin` | `interval_ledgers` |
| `token_allowlist_updated` | `admin` | `tokens` |
| `withdrawal_cosigner_set` | `subscriber` | `cosigner` |
| `low_balance_threshold_set` | `user`, `token` | `threshold` |
| `large_withdrawal_threshold_set` | `admin` | `threshold` |

### subscription

| Event | Topics | Data |
|---|---|---|
| `charged` | `mandate_id`, `subscriber`, `merchant` | `token`, `amount`, `fee`, `tip`, `keeper`, `charges_made`, `next_charge`, `referral`, `referrer` |
| `refunded` | `mandate_id`, `subscriber`, `merchant` | `amount`, `refunded_total` |
| `upgraded` | `mandate_id`, `subscriber`, `merchant` | `old_plan_id`, `new_plan_id`, `old_amount`, `new_amount`, `charged`, `period`, `next_charge` |
| `cancelled` | `mandate_id`, `subscriber` | `charges_made`, `reason` |
| `fee_pending` | `admin` | `old_fee_bps`, `new_fee_bps`, `effective_at` |
| `subscribed` | `mandate_id`, `subscriber`, `merchant` | `plan_id`, `amount`, `period`, `next_charge`, `max_charges`, `max_total`, `fee_bps`, `keeper_bps`, `referrer`, `referral_bps`, `minimum_commitment`, `start_ledger`, `trial_period_secs`, `setup_fee` |
| `charge_failed` | `mandate_id`, `merchant`, `subscriber` | `plan_id`, `token`, `amount`, `due_at`, `failed_at`, `charges_made` |
| `extra_charged` | `mandate_id`, `subscriber`, `merchant` | `token`, `amount`, `merchant_amount`, `fee`, `tip`, `keeper`, `referral`, `referrer` |
| `fee_activated` | — | `old_fee_bps`, `new_fee_bps`, `effective_at` |
| `mandate_ended` | `mandate_id`, `merchant` | `subscriber`, `charges_made` |
| `pause_changed` | `mandate_id`, `subscriber` | `paused` |
| `referral_paid` | `mandate_id`, `referrer` | `token`, `amount` |
| `seats_changed` | `mandate_id`, `subscriber` | `old_seats`, `new_seats` |
| `charge_receipt` | `mandate_id`, `subscriber`, `merchant` | `token`, `gross_amount`, `protocol_fee`, `keeper_tip`, `referral`, `merchant_net`, `vault_balance_remaining` |
| `dispute_opened` | `mandate_id`, `subscriber`, `merchant` | `amount`, `opened_at`, `resolve_by_ledger` |
| `marked_past_due` | `mandate_id`, `merchant`, `subscriber` | `past_due_since` |
| `partial_charge` | `mandate_id`, `subscriber`, `merchant` | `token`, `amount_due`, `amount_billed` |
| `usage_reported` | `mandate_id`, `merchant` | `amount` |
| `charge_upcoming` | `mandate_id`, `merchant`, `subscriber` | `plan_id`, `token`, `amount`, `due_at`, `notice_ledgers` |
| `mandate_deleted` | `mandate_id`, `subscriber` | — |
| `mandate_updated` | `mandate_id` | `mandate` |
| `past_due_expired` | `mandate_id`, `subscriber` | `past_due_since` |
| `protocol_paused` | `admin` | — |
| `dispute_resolved` | `mandate_id`, `subscriber` | `outcome`, `refunded` |
| `mandate_expiring` | `mandate_id`, `subscriber`, `merchant` | `plan_id`, `token`, `charges_made`, `last_charge`, `max_charges_reached` |
| `mandate_upgraded` | `mandate_id`, `subscriber`, `merchant` | `old_plan_id`, `new_plan_id`, `old_amount`, `new_amount`, `credit`, `credit_amount`, `period`, `next_charge` |
| `operator_changed` | `admin` | `operator` |
| `contract_upgraded` | `admin` | `new_wasm_hash` |
| `discount_attached` | `mandate_id`, `merchant` | `discount_bps`, `discount_charges` |
| `mandate_activated` | `mandate_id`, `subscriber` | `start_ledger`, `ledger` |
| `mandate_cancelled` | `mandate_id`, `subscriber`, `plan_id` | `reason` |
| `mandate_completed` | `mandate_id`, `subscriber` | `charges_made` |
| `protocol_unpaused` | `admin` | — |
| `max_charges_changed` | `mandate_id`, `subscriber` | `max_charges` |
| `spend_limit_changed` | `mandate_id`, `subscriber` | `amount`, `window_ledgers` |
| `spend_limit_reached` | `mandate_id`, `subscriber` | `amount`, `spent`, `window_start_ledger`, `window_ledgers` |
| `grace_period_started` | `mandate_id`, `merchant`, `subscriber` | `past_due_since`, `grace_period_secs`, `expires_at` |
| `mandate_transferred` | `mandate_id`, `old_subscriber` | `new_subscriber` |
| `protocol_pause_changed` | `admin` | `paused` |
| `dispute_timeout_changed` | `admin` | `ledger_count` |
| `extra_charge_cap_changed` | `mandate_id`, `subscriber` | `cap` |
| `charge_batch_limit_changed` | `operator` | `limit` |
| `committed_revenue_changed` | `plan_id`, `merchant` | `token`, `new_committed`, `period` |
