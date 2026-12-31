---
title: Error codes
nav_order: 8
---

# Error codes

Contract errors surface as `Error(Contract, #N)`. Each contract owns a range of
one hundred, so the number alone tells you which contract raised it, even when
the error came through a call from another contract:

| Range | Contract |
|---|---|
| 1xx | `plan-registry` |
| 2xx | `vault` |
| 3xx | `subscription` |

## plan-registry

| # | Name | Meaning |
|---|---|---|
| 101 | `AlreadyInitialized` | The contract has already been initialized. |
| 102 | `NotInitialized` | The contract or its subscription address has not been initialized. |
| 103 | `PlanNotFound` | The requested plan ID does not exist in storage. |
| 104 | `NotPlanOwner` | The caller is not the merchant that owns the plan. |
| 105 | `InvalidAmount` | The plan amount must be positive. |
| 106 | `InvalidPeriod` | The billing period must be at least `MIN_PERIOD`. |
| 107 | `NameTooLong` | The plan name exceeds `MAX_NAME_LEN` bytes. |
| 108 | `ProfileNotFound` | A getter found no profile for the merchant. |
| 109 | `ProfileNameTooLong` | `set_profile` was given a name longer than `MAX_NAME_LEN` bytes. |
| 110 | `ProfileUrlTooLong` | `set_profile` was given a URL longer than `MAX_URL_LEN` bytes. |
| 111 | `KeeperBpsTooHigh` | `create_plan` was given a keeper tip above `MAX_KEEPER_BPS`. |
| 112 | `SuccessorNotFound` | `set_successor` was given a plan that does not exist. |
| 113 | `SelfSuccessor` | A plan cannot be its own successor. |
| 114 | `SuccessorTokenMismatch` | The replacement plan has no accepted token in common with the plan it replaces, so a subscriber cannot carry its mandate token to it. |
| 115 | `DescriptionTooLong` | `create_plan` was given a description longer than `MAX_DESCRIPTION_LEN` bytes. |
| 116 | `PlanNameTooLong` | `set_plan_name` was given a name longer than `MAX_NAME_LEN` bytes. |
| 117 | `UriTooLong` | `create_plan` was given a terms URI longer than `MAX_TERMS_LEN` bytes. |
| 118 | `ReferralBpsTooHigh` | `create_plan` was given a referral rate above `MAX_REFERRAL_BPS`. |
| 119 | `AmountTooLow` | `create_plan` was given an amount below `MIN_CHARGE_AMOUNT`. |
| 120 | `PendingOwnershipNotFound` | `accept_plan_owner` was called for a plan with no pending ownership proposal, or after the proposal was already accepted. |
| 121 | `NotPendingOwner` | The address accepting ownership is not the one the current owner proposed in `propose_plan_owner`. |
| 122 | `EmptyBatch` | `create_plans` was given no plans. |
| 123 | `BatchTooLarge` | `create_plans` was given more plans than `MAX_BATCH_PLANS`. |
| 124 | `PlanIdOverflow` | The next plan ID cannot be represented: the counter is at `u64::MAX`, or a batch would carry it past `u64::MAX`. |
| 125 | `PendingAdminNotFound` | `accept_admin` was called with no pending admin handover, or after the proposal was already accepted. |
| 126 | `NotPendingAdmin` | The address accepting the admin role is not the one the current admin proposed in `propose_admin`. |
| 127 | `InvalidAddress` | A configured token address is zero/burn or otherwise invalid. |
| 128 | `InvalidToken` | The plan token address is a reserved Payflow contract address. |
| 129 | `InvalidAcceptedTokens` | `create_plan` was given no accepted tokens or listed a token more than once. |
| 130 | `TooManyCategories` | A plan was given more than `MAX_CATEGORIES` category tags. |
| 131 | `InvalidCategory` | A category tag is empty, longer than `MAX_CATEGORY_LEN` bytes, contains a character other than an ASCII letter, digit or hyphen, or appears twice on the same plan. |
| 132 | `PreChargeNoticeTooLong` | `set_plan_pre_charge_notice` was given more than `MAX_PRE_CHARGE_NOTICE_LEDGERS`. |
| 133 | `SubscriptionCallFailed` | `delete_plan` could not cancel the plan's mandates because the call to the configured subscription contract failed. |
| 134 | `InvalidExpiryLedger` | `set_plan_expiry` was given an expiry ledger that is not in the future: the plan would already be expired. |
| 135 | `InvalidSetupFee` | A plan setup fee is negative or overflows when added to its charge. |
| 136 | `MerchantOwnerProposalNotFound` | `accept_merchant_owner` was called for a merchant with no pending catalogue-ownership proposal, or after the proposal was already consumed. |
| 137 | `NotPendingMerchantOwner` | The address accepting ownership is not the one the merchant proposed in `propose_merchant_owner`. |
| 138 | `PlanVersionNotFound` | The requested plan version does not exist. |
| 139 | `TooManyAcceptedTokens` | `create_plan` or `create_plans` was given more than `MAX_ACCEPTED_TOKENS` accepted tokens. |
| 140 | `TemplateNotFound` | The requested plan template does not exist. |
| 141 | `TemplateIdOverflow` | The next template ID cannot be represented: the counter is at `u64::MAX`. |
| 142 | `InvalidTombstoneReason` | `soft_delete_plan` was given an empty reason or one longer than `MAX_TOMBSTONE_REASON_LEN` bytes. |
| 143 | `PlanSoftDeleted` | `soft_delete_plan` was called for a plan that is already soft-deleted, or `set_plan_active(true)` tried to reactivate one. |
| 144 | `InvalidActivationLedger` | `set_plan_activation_ledger` was given an activation ledger that is not in the future. |
| 145 | `PlanFeeBpsTooHigh` | `set_plan_fee_bps` or `create_plans` was given a fee above `MAX_FEE_BPS`. |

## vault

| # | Name | Meaning |
|---|---|---|
| 201 | `AlreadyInitialized` | The contract has already been initialized. |
| 202 | `NotInitialized` | The contract has not been initialized with an admin. |
| 203 | `InvalidAmount` | An amount was zero or negative, or an invalid parameter was given. |
| 204 | `InsufficientBalance` | The user's spendable vault balance is insufficient for the requested amount. |
| 205 | `SubscriptionNotSet` | No subscription contract address has been configured. |
| 206 | `TokenNotAllowed` | The allowlist is enabled and this token is not on it. |
| 207 | `DepositCapExceeded` | The deposit would take the subscriber's balance for this token above the cap the admin set. |
| 208 | `AllowanceNotEnabled` | The subscriber has not opted in to allowance top-up for this mandate. |
| 209 | `AllowanceInsufficient` | The shortfall could not be covered by the SEP-41 allowance granted to the vault, either because the allowance is too small or the subscriber never granted one. |
| 210 | `AllowanceExpired` | The SEP-41 allowance granted to the vault has expired (its expiration ledger has passed). |
| 211 | `AmountOverflow` | An amount calculation would overflow `i128`. |
| 212 | `SpendLimitExceeded` | The debit would take the user over their per-window spend limit. |
| 213 | `InvalidWindow` | `set_spend_limit` was given a positive amount with a zero window. |
| 214 | `ReserveExceedsBalance` | `set_reserve` would earmark more than the subscriber's balance for this token across all of their mandates. |
| 215 | `RateLimitExceeded` | The (user, token) pair has reached the per-window limit on deposit/withdraw operations. |
| 216 | `UnexpectedTransferAmount` | A token transfer did not move exactly the requested amount, so the token is not safe for the vault's exact-amount accounting (for example a fee-on-transfer token). |
| 217 | `ZeroAddress` | A transfer destination is the zero/unset address: the all-zero contract or account strkey. |
| 218 | `ReserveCapExceeded` | The reserve would take the subscriber's total reserve above the cap the vault was deployed with. |
| 219 | `InvalidReserveCap` | `__constructor` was given a reserve cap above 10,000 basis points (100% of the balance), which is not a meaningful cap. |
| 220 | `PendingAdminNotFound` | `accept_admin` was called with no pending admin handover, or after the proposal was already accepted. |
| 221 | `NotPendingAdmin` | The address accepting the admin role is not the one the current admin proposed in `propose_admin`. |
| 222 | `InvalidAddress` | A configured address is the contract itself or otherwise invalid for this role. |
| 223 | `TooManyTokens` | `balances` was given more than 20 tokens in a single call. |
| 224 | `EmptyReserveBatch` | A bulk reserve update contains no entries. |
| 225 | `ReserveBatchTooLarge` | A bulk reserve update exceeds `MAX_RESERVE_UPDATES`. |
| 226 | `DuplicateReserve` | A bulk reserve update contains the same mandate more than once. |
| 227 | `BelowMinBalance` | A `withdraw` or `withdraw_to` would leave the subscriber's balance for the token below the admin-configured minimum. |
| 228 | `NotOperator` | `deposit_for` was called by an account that is not the subscriber's designated operator. |
| 229 | `NotAdmin` | The `admin` passed to an admin entry point is not the configured admin. |
| 230 | `CosignerNotSet` | `remove_withdrawal_cosigner` was called for a subscriber who has no co-signer. |
| 231 | `InvalidCooldown` | `__constructor` was given a cooldown above `MAX_COOLDOWN_LEDGERS`. |
| 232 | `VaultOwnerMismatch` | A cross-vault transfer was attempted between vaults that do not share the same admin/owner. |
| 233 | `VaultNotTrusted` | The source vault of a `credit_from_vault` call is not registered as a trusted peer vault by the destination vault's admin. |
| 234 | `InvalidSnapshotInterval` | `set_snapshot_interval` was given an interval above `MAX_SNAPSHOT_INTERVAL_LEDGERS`. |
| 235 | `Paused` | A debit was attempted while the vault is in emergency pause. |
| 236 | `AlreadyPaused` | `pause` was called while the vault is already paused. |
| 237 | `NotPaused` | `unpause` was called while the vault is not paused. |
| 238 | `InvalidRecoveryConfig` | `__constructor` was given a social-recovery configuration that cannot hold: a threshold of 0 or above the number of recovery addresses, a zero delay, a duplicate address, or a threshold or delay set while no recovery addresses were given. |
| 239 | `RecoveryNotConfigured` | A recovery entry point was called on a vault deployed without any recovery addresses, which disables the feature entirely. |
| 240 | `NotRecoveryAddress` | A signer offered to `initiate_recovery` is not one of the addresses configured at deployment. |
| 241 | `InsufficientRecoverySignatures` | `initiate_recovery` was given fewer signers than the configured M-of-N threshold. |
| 242 | `DuplicateRecoverySigner` | The same recovery address appears more than once in one `initiate_recovery` call, which would let N-1 keys meet an N threshold. |
| 243 | `NoPendingRecovery` | `complete_recovery` or `cancel_recovery` was called with no recovery pending. |
| 244 | `RecoveryDelayNotElapsed` | `complete_recovery` was called before the configured delay elapsed, the window in which the current owner may still cancel. |
| 245 | `SubscriptionAlreadySet` | `set_subscription` was called after the subscription contract was already configured. |
| 246 | `BalanceAboveDustThreshold` | `sweep_dust` was called while the subscriber's unreserved balance for the token is above the threshold they called dust. |

## subscription

| # | Name | Meaning |
|---|---|---|
| 301 | `AlreadyInitialized` | The contract has already been initialized. |
| 302 | `NotInitialized` | The contract has not been initialized with required configuration. |
| 303 | `MandateNotFound` | The requested mandate ID does not exist in storage. |
| 304 | `NotSubscriber` | The caller is not the subscriber who opened the mandate. |
| 305 | `MandateNotActive` | The mandate is not active (paused, cancelled, or completed). |
| 306 | `NotDue` | The current ledger timestamp is earlier than the mandate's next charge time. |
| 307 | `PlanInactive` | The plan is inactive and does not accept subscriptions or upgrades. |
| 308 | `FeeTooHigh` | The requested protocol fee in basis points exceeds `MAX_FEE_BPS`. |
| 309 | `MaxChargesReached` | The mandate has reached its maximum charge count. |
| 310 | `InvalidMaxCharges` | The maximum charge count parameter is invalid. |
| 311 | `NotMerchant` | The caller is not the merchant of the mandate. |
| 312 | `AmountOverflow` | Fee or tip math would overflow `i128` at this amount. |
| 313 | `InvalidUntil` | `pause_until` was given a date that has already passed. |
| 314 | `RefundExceedsReceived` | A refund larger than what the merchant has collected for this mandate. |
| 315 | `InvalidAmount` | A refund amount that is zero or negative. |
| 316 | `DifferentToken` | The plan a mandate is being moved to is denominated in another token. |
| 317 | `DifferentMerchant` | The plan a mandate is being moved to belongs to another merchant. |
| 318 | `ScheduleOverflow` | The estimated end timestamp for a mandate's remaining schedule overflows `u64`. |
| 319 | `InvalidSeats` | The seat count is zero, or exceeds the plan's `max_seats`. |
| 320 | `SeatsNotApplicable` | The seat count was supplied for a plan that is not seat-based, or was omitted for one that is. |
| 321 | `SeatsOverflow` | `price * seats` overflows `i128`. |
| 322 | `InvalidMaxTotal` | A total-spend cap that is negative. |
| 323 | `PauseNotExpired` | The pause has lasted longer than the maximum pause length frozen into the mandate, so it can be expired. |
| 324 | `PauseExpired` | The pause has exceeded its maximum length and must be expired with `expire_pause`, not resumed or extended. |
| 325 | `BatchTooLarge` | `subscribe_batch` was given more subscribers than `MAX_SUBSCRIBE_BATCH`. |
| 326 | `EmptyBatch` | `subscribe_batch` was given no subscribers. |
| 327 | `InvalidStart` | `subscribe_at` was given a `start` before the current ledger timestamp or more than `MAX_START_OFFSET` (one year) after it, or a `start_ledger` earlier than the current ledger sequence. |
| 328 | `InvalidCancelReason` | A cancellation reason outside the documented `CANCEL_REASON_*` code set was supplied. |
| 329 | `InvalidSubscriberIndex` | The caller gave a position in `subscriber_mandates` that does not hold this mandate, so the transfer cannot update the old index in place. |
| 330 | `NoPendingTransfer` | `accept_mandate_owner` was called for a mandate with no pending transfer, or after the transfer was already accepted. |
| 331 | `NotProposedOwner` | The address accepting the transfer is not the one the current subscriber proposed in `propose_mandate_owner`. |
| 332 | `SameSubscriber` | A transfer was proposed to the mandate's current subscriber; a move to the same address is a no-op and is rejected. |
| 333 | `MandateIndexFull` | The new subscriber already holds the maximum number of mandates its index can track. |
| 334 | `PlanFull` | A new subscription was rejected because the plan is at its `max_subscribers` seat cap. |
| 335 | `ChargeWouldSucceed` | `flag_failed_charge` was called for a due mandate whose charge would succeed right now: the subscriber's vault covers it. |
| 336 | `PlanNotFound` | The plan registry did not return a plan for the requested ID. |
| 337 | `VaultCallFailed` | The vault rejected a deposit or debit. |
| 338 | `PlanChargesPaused` | The mandate's plan has charging paused by its merchant. |
| 339 | `ProtocolPaused` | The admin has paused the protocol. |
| 340 | `UnexpectedTransferAmount` | A refund transfer did not deliver exactly the recorded refund amount, so the token is unsafe for exact-amount accounting (for example a fee-on-transfer token). |
| 341 | `PendingAdminNotFound` | `accept_admin` was called with no pending admin handover, or after the proposal was already accepted. |
| 342 | `NotPendingAdmin` | The address accepting the admin role is not the one the current admin proposed in `propose_admin`. |
| 343 | `MandateIdTombstoned` | The requested mandate ID has been tombstoned after deletion and cannot be reused. |
| 344 | `MandateAlreadyExists` | The requested mandate ID is already assigned to an existing mandate. |
| 345 | `InvalidMandateId` | The requested mandate ID is invalid (mandate IDs start at 1). |
| 346 | `MandateStillActive` | An active or paused mandate cannot be deleted until it is cancelled or completed. |
| 347 | `InvalidAddress` | A configured address is the contract itself or otherwise invalid for this role. |
| 348 | `RetryWindowActive` | `flag_failed_charge` was called inside the plan's frozen retry window. |
| 349 | `InvalidDiscount` | A `discount_bps` of `10_000` or greater would make the charge amount zero or negative, which is not a valid price. |
| 350 | `MandatePastDue` | A mandate is `PastDue` and its frozen grace window has elapsed without a successful charge. |
| 351 | `NotPastDue` | `mark_past_due` was called on a mandate that is not currently due, whose vault balance is sufficient to cover the charge, or on a `PastDue` mandate whose grace window has not elapsed; or `expire_past_due` ran before the grace window elapsed. |
| 352 | `UsageNotForMerchant` | A mandate was submitted for `report_usage` but it does not belong to the calling merchant. |
| 353 | `UsageExceedsMaxAmount` | `report_usage` was called with an amount that exceeds the mandate's `max_amount` ceiling set at subscription time. |
| 354 | `UsageAlreadyReported` | `report_usage` was called more than once in the same billing period for this mandate, which is not allowed. |
| 355 | `ExtraChargeNotAuthorized` | No subscriber-authorized one-off charge is pending. |
| 356 | `ExtraChargeExceedsCap` | A one-off charge exceeds the subscriber-authorized cap. |
| 357 | `ExtraChargeAlreadyUsed` | The mandate's one-time extra-charge authorization has already been used. |
| 358 | `MinimumCommitmentNotMet` | Cancellation, an upgrade, or a mandate cap would prevent the mandate from completing its frozen minimum number of billing periods. |
| 359 | `InsufficientBalance` | The subscriber's unreserved vault balance cannot cover one period's charge for a new mandate. |
| 360 | `TokenNotAccepted` | The selected token is not accepted by the requested plan. |
| 361 | `ChargeNoticeDisabled` | The mandate's plan has no pre-charge notice window configured, so there is no `ChargeUpcoming` to emit. |
| 362 | `ChargeNoticeTooEarly` | The charge is further away than the plan's pre-charge notice window; try again once the window opens. |
| 363 | `ChargeAlreadyDue` | The charge is already due, so it is no longer upcoming. |
| 364 | `ChargeNoticeAlreadySent` | A `ChargeUpcoming` notice was already emitted for this billing cycle. |
| 365 | `PlanNotDeleted` | `cancel_deleted_plan_page` was called for a plan its merchant has not deleted. |
| 366 | `NotAdmin` | The `admin` argument is not the contract admin. |
| 367 | `NotOperator` | The `operator` argument is not the configured operator, or none is configured. |
| 368 | `InvalidBatchSize` | A batch is empty or above the batch limit, or the requested batch limit is 0 or above `MAX_CHARGE_BATCH`. |
| 369 | `FeeDelayTooShort` | A fee change was scheduled sooner than the minimum delay allows. |
| 370 | `NoPendingFee` | `activate_fee` was called with no fee change pending. |
| 371 | `FeeNotEffective` | The pending fee change has not reached its `effective_at` ledger. |
| 372 | `NotYetActive` | `charge` was attempted before the mandate's activation ledger. |
| 373 | `PlanExpired` | A new subscription was rejected because the plan's expiry ledger has been reached. |
| 374 | `DuplicateSubscriber` | `subscribe_batch` was given the same subscriber more than once. |
| 375 | `PlanNotYetActive` | A new subscription or upgrade was rejected because the plan's activation ledger has not been reached yet. |
| 376 | `SpendLimitExceeded` | A charge would push the mandate past the ceiling of its rolling spend window. |
| 377 | `InvalidWindow` | `set_spend_limit` was given a negative ceiling, or a non-zero ceiling with a zero ledger window. |
| 378 | `MandateDisputed` | The mandate has an open dispute, so it cannot be charged until the merchant resolves it or its resolution timeout passes. |
| 379 | `NoOpenDispute` | The dispute entry point was called for a mandate with no open dispute. |
| 380 | `DisputeAlreadyOpen` | `dispute_charge` was called for a mandate that already has an open dispute. |
| 381 | `DisputeNotExpired` | `finalize_dispute` was called before the dispute's resolution timeout passed; the merchant still has time to answer. |
| 382 | `InvalidDisputeTimeout` | `set_dispute_timeout` was given 0 or more than `MAX_DISPUTE_TIMEOUT_LEDGERS` ledgers. |
| 383 | `NothingToDispute` | `dispute_charge` was called for a mandate that has never settled a charge, so there is nothing to dispute. |

## Common situations

**"Charge fails but the mandate looks fine."** Almost always the vault's `#204`
(`InsufficientBalance`). Check the subscriber's vault balance.

**"Subscribe fails with `#307`."** The merchant deactivated the plan. Existing
mandates are unaffected; only new ones are blocked.

**"`#306` immediately after subscribing."** Without a trial the first charge is
due at once, so this normally means it was already settled. Check
`charges_made`.

**"Refund fails with `#314`."** The refund, added to earlier ones, is more than
the merchant received from this mandate.
