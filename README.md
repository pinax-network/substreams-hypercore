# substreams-hypercore

Substreams for indexing [Hypercore](https://www.hyperliquid.xyz/) blockchain data.

## Overview

This repository contains Substreams modules for extracting and processing Hypercore blockchain data, with support for ClickHouse as a sink database.

## Fill stream

`map_fills` returns a `pinax.hypercore.v1.Block` containing the original block
header and fills, with the unrelated `events` list removed. Price, size, fee and
liquidation mark values keep their original decimal strings; timestamps retain
nanoseconds. Fill ordering, user identity and transaction provenance are preserved.

Use this output when consumers need precise source values before applying their
own normalization. It does not deduplicate counterparties, calculate USD prices,
classify markets or select a trading universe. A user fill is not automatically a
unique economic trade. Empty blocks retain their header and an empty fills list.

The existing `db_out` output and ClickHouse schema are unchanged.

## Block Structure

A Hypercore `Block` contains:

```protobuf
message Block {
  BlockHeader block_header = 1;
  repeated Fill fills = 2;
  repeated Event events = 3;
}

message BlockHeader {
  uint64 block_number = 1;
  google.protobuf.Timestamp block_time = 2;
}
```

## Events Structure

### Event Wrapper

All events are wrapped in an `Event` message that contains metadata and a list of event bodies:

```protobuf
message Event {
  google.protobuf.Timestamp time = 1;
  bytes hash = 2;
  repeated EventBody events = 3;
}
```

### Event Types

The `EventBody` message uses a `oneof` to represent different event types:

| Event Type | Description | ClickHouse Table |
|------------|-------------|------------------|
| `Delegation` | Staking delegation/undelegation events | `delegations` |
| `CDeposit` | Cross-chain deposit events | `c_deposits` |
| `CWithdrawal` | Cross-chain withdrawal events | `c_withdrawals` |
| `Funding` | Funding rate events with deltas | `funding_deltas` |
| `ValidatorRewards` | Validator reward distributions | `validator_rewards` |
| `LedgerUpdate` | Account ledger changes (see below) | Various tables |
| `GossipPriorityAuctionRestart` | Gossip priority auction slot restarts | none (decoded only) |
| `CreateSubAccount` | Sub-account creation | none (decoded only) |

Event types marked *decoded only* are part of the decoded `Block`, but `db_out` does
not write ClickHouse rows for them yet.

---

## Event Type Details

### Delegation

Represents staking delegation or undelegation events.

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | User address performing the delegation |
| `validator` | `bytes` | Validator address |
| `amount` | `string` | Delegation amount |
| `is_undelegate` | `bool` | `true` if undelegating, `false` if delegating |

### CDeposit (Cross-chain Deposit)

Represents cross-chain deposit events.

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | User address receiving the deposit |
| `amount` | `string` | Deposit amount |

### CWithdrawal (Cross-chain Withdrawal)

Represents cross-chain withdrawal events.

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | User address initiating withdrawal |
| `amount` | `string` | Withdrawal amount |
| `is_finalized` | `bool` | Whether the withdrawal is finalized |

### Funding

Contains funding rate deltas for perpetual positions.

| Field | Type | Description |
|-------|------|-------------|
| `deltas` | `repeated FundingDelta` | List of funding deltas |

#### FundingDelta

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | User address |
| `coin` | `string` | Trading pair/coin symbol |
| `funding_amount` | `string` | Funding payment amount |
| `szi` | `string` | Signed position size |
| `funding_rate` | `string` | Funding rate applied |

### ValidatorRewards

Contains validator reward distributions.

| Field | Type | Description |
|-------|------|-------------|
| `validator_to_reward` | `repeated ValidatorReward` | List of validator rewards |

#### ValidatorReward

| Field | Type | Description |
|-------|------|-------------|
| `validator` | `bytes` | Validator address |
| `reward` | `string` | Reward amount |

### GossipPriorityAuctionRestart

Restart of a gossip priority auction slot. Decoded only; no ClickHouse table.

| Field | Type | Description |
|-------|------|-------------|
| `slot_id` | `uint64` | Auction slot identifier |
| `previous_winner` | `optional GossipPriorityAuctionPreviousWinner` | Previous winner of the slot; absent when there is none |
| `end_gas` | `optional string` | Auction end gas; absent when the node omits it |

#### GossipPriorityAuctionPreviousWinner

| Field | Type | Description |
|-------|------|-------------|
| `ip` | `string` | IP address of the previous winner |

### CreateSubAccount

Creation of a sub-account. Decoded only; no ClickHouse table.

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | Account that created the sub-account |
| `sub_account` | `bytes` | New sub-account address |
| `name` | `string` | Sub-account name |

---

## Ledger Update Events

`LedgerUpdate` events represent changes to user account ledgers. Each update includes:

```protobuf
message LedgerUpdate {
  repeated bytes users = 1;
  LedgerUpdateDelta delta = 2;
}
```

### Ledger Update Delta Types

| Delta Type | Description | ClickHouse Table |
|------------|-------------|------------------|
| `SpotTransfer` | Spot token transfers | `ledger_spot_transfers` |
| `CStakingTransfer` | Cross-chain staking transfers | `ledger_c_staking_transfers` |
| `AccountClassTransfer` | Transfers between spot and perp accounts | `ledger_account_class_transfers` |
| `InternalTransfer` | Internal USDC transfers | `ledger_internal_transfers` |
| `SubAccountTransfer` | Sub-account USDC transfers | `ledger_sub_account_transfers` |
| `Send` | Cross-DEX token sends | `ledger_sends` |
| `Deposit` | USDC deposits | `ledger_deposits` |
| `Withdraw` | USDC withdrawals | `ledger_withdrawals` |
| `VaultDeposit` | Vault deposits | `ledger_vault_deposits` |
| `RewardsClaim` | Rewards claims | `ledger_rewards_claims` |
| `VaultWithdraw` | Vault withdrawals | `ledger_vault_withdrawals` |
| `VaultLeaderCommission` | Vault leader commission payments | `ledger_vault_leader_commissions` |
| `DeployGasAuction` | Gas auction deployments | `ledger_deploy_gas_auctions` |
| `AccountActivationGas` | Account activation gas fees | `ledger_account_activation_gas` |
| `ActivateDexAbstraction` | DEX abstraction activations | `ledger_activate_dex_abstractions` |
| `Liquidation` | Account liquidations | `ledger_liquidations` |
| `SpotGenesis` | Spot genesis token allocations | `ledger_spot_genesis` |
| `VaultDistribution` | Vault profit distributions | `ledger_vault_distributions` |
| `BorrowLend` | Borrow/lend operations | `ledger_borrow_lends` |
| `VaultCreate` | Vault creation events | `ledger_vault_creates` |
| `GossipPriorityGasAuction` | Gossip priority gas auction ledger changes | none (decoded only) |
| `Hip3LiquidatorDeposit` | HIP-3 liquidator deposits | none (decoded only) |

### Ledger Update Delta Details

#### SpotTransfer

| Field | Type | Description |
|-------|------|-------------|
| `token` | `string` | Token symbol |
| `amount` | `string` | Transfer amount |
| `usdc_value` | `string` | USDC equivalent value |
| `user` | `bytes` | Source user address |
| `destination` | `bytes` | Destination user address |
| `fee` | `string` | Transfer fee |
| `native_token_fee` | `string` | Fee in native token |
| `nonce` | `uint64` | Transaction nonce |
| `fee_token` | `string` | Token used for fee payment |

#### CStakingTransfer

| Field | Type | Description |
|-------|------|-------------|
| `token` | `string` | Token symbol |
| `amount` | `string` | Transfer amount |
| `is_deposit` | `bool` | `true` if deposit, `false` if withdrawal |

#### AccountClassTransfer

| Field | Type | Description |
|-------|------|-------------|
| `usdc` | `string` | USDC amount transferred |
| `to_perp` | `bool` | `true` if transferring to perp, `false` if to spot |

#### InternalTransfer

| Field | Type | Description |
|-------|------|-------------|
| `usdc` | `string` | USDC amount |
| `user` | `bytes` | Source user address |
| `destination` | `bytes` | Destination user address |
| `fee` | `string` | Transfer fee |

#### SubAccountTransfer

| Field | Type | Description |
|-------|------|-------------|
| `usdc` | `string` | USDC amount |
| `user` | `bytes` | Source user/sub-account address |
| `destination` | `bytes` | Destination user/sub-account address |

#### Send

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | Source user address |
| `destination` | `bytes` | Destination user address |
| `source_dex` | `string` | Source DEX identifier |
| `destination_dex` | `string` | Destination DEX identifier |
| `token` | `string` | Token symbol |
| `amount` | `string` | Token amount |
| `usdc_value` | `string` | USDC equivalent value |
| `fee` | `string` | Transfer fee |
| `native_token_fee` | `string` | Fee in native token |
| `nonce` | `uint64` | Transaction nonce |
| `fee_token` | `string` | Token used for fee payment |

#### Deposit

| Field | Type | Description |
|-------|------|-------------|
| `usdc` | `string` | USDC deposit amount |

#### Withdraw

| Field | Type | Description |
|-------|------|-------------|
| `usdc` | `string` | USDC withdrawal amount |
| `nonce` | `uint64` | Withdrawal nonce |
| `fee` | `string` | Withdrawal fee |

#### VaultDeposit

| Field | Type | Description |
|-------|------|-------------|
| `vault` | `bytes` | Vault address |
| `usdc` | `string` | USDC deposit amount |

#### RewardsClaim

| Field | Type | Description |
|-------|------|-------------|
| `amount` | `string` | Claimed reward amount |
| `token` | `string` | Reward token symbol |

#### VaultWithdraw

| Field | Type | Description |
|-------|------|-------------|
| `vault` | `bytes` | Vault address |
| `user` | `bytes` | User withdrawing |
| `requested_usd` | `string` | Requested USD amount |
| `commission` | `string` | Commission charged |
| `closing_cost` | `string` | Position closing cost |
| `basis` | `string` | Cost basis |
| `net_withdrawn_usd` | `string` | Net withdrawn USD amount |

#### VaultLeaderCommission

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | Vault leader address |
| `usdc` | `string` | Commission amount in USDC |

#### DeployGasAuction

| Field | Type | Description |
|-------|------|-------------|
| `token` | `string` | Token symbol |
| `amount` | `string` | Gas auction amount |

#### AccountActivationGas

| Field | Type | Description |
|-------|------|-------------|
| `amount` | `string` | Gas amount |
| `token` | `string` | Token symbol |

#### ActivateDexAbstraction

| Field | Type | Description |
|-------|------|-------------|
| `dex` | `string` | DEX identifier |
| `token` | `string` | Token symbol |
| `amount` | `string` | Amount for activation |

#### Liquidation

| Field | Type | Description |
|-------|------|-------------|
| `liquidated_ntl_pos` | `string` | Liquidated notional position value |
| `account_value` | `string` | Account value at liquidation |
| `leverage_type` | `LeverageType` | `CROSS` or `ISOLATED` |
| `liquidated_positions` | `repeated LiquidatedPosition` | List of liquidated positions |

##### LiquidatedPosition

| Field | Type | Description |
|-------|------|-------------|
| `coin` | `string` | Coin/trading pair |
| `szi` | `string` | Signed position size |

#### SpotGenesis

| Field | Type | Description |
|-------|------|-------------|
| `token` | `string` | Token symbol |
| `amount` | `string` | Genesis allocation amount |

#### VaultDistribution

| Field | Type | Description |
|-------|------|-------------|
| `vault` | `bytes` | Vault address |
| `usdc` | `string` | Distribution amount in USDC |

#### BorrowLend

| Field | Type | Description |
|-------|------|-------------|
| `token` | `string` | Token symbol |
| `amount` | `string` | Borrow/lend amount |
| `interest_amount` | `string` | Interest amount |
| `operation` | `string` | Operation type (borrow/repay/lend/withdraw) |

#### VaultCreate

| Field | Type | Description |
|-------|------|-------------|
| `vault` | `bytes` | New vault address |
| `usdc` | `string` | Initial USDC deposit |
| `fee` | `string` | Creation fee |

#### GossipPriorityGasAuction

Decoded only; no ClickHouse table.

| Field | Type | Description |
|-------|------|-------------|
| `token` | `string` | Token symbol |
| `amount` | `string` | Gas auction amount |

#### Hip3LiquidatorDeposit

Decoded only; no ClickHouse table.

| Field | Type | Description |
|-------|------|-------------|
| `dex` | `string` | HIP-3 DEX identifier |
| `token` | `string` | Token symbol |
| `amount` | `string` | Deposit amount |

---

## Fill Events

Fills represent trade executions on Hypercore.

```protobuf
message Fill {
  bytes user = 1;
  string coin = 2;
  string price = 3;
  string size = 4;
  FillSide side = 5;
  google.protobuf.Timestamp time = 6;
  string start_position = 7;
  TradingDirection direction = 8;
  string closed_pnl = 9;
  bytes hash = 10;
  uint64 order_id = 11;
  bool crossed = 12;
  string fee = 13;
  uint64 transaction_id = 14;
  string fee_token = 15;
  optional uint64 twap_id = 16;
  bytes client_order_id = 17;
  FillLiquidation liquidation = 18;
  string deployer_fee = 19;
  string builder = 20;
  string builder_fee = 21;
  string priority_gas = 22;
}
```

### Fill Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | `bytes` | User address |
| `coin` | `string` | Trading pair (e.g., "BTC", "ETH") |
| `price` | `string` | Execution price |
| `size` | `string` | Fill size |
| `side` | `FillSide` | `ASK` or `BUY` |
| `time` | `Timestamp` | Fill timestamp |
| `start_position` | `string` | Position size before fill |
| `direction` | `TradingDirection` | Trading direction (see below) |
| `closed_pnl` | `string` | Realized PnL from closing position |
| `hash` | `bytes` | Transaction hash |
| `order_id` | `uint64` | Order identifier |
| `crossed` | `bool` | Whether the order crossed the spread |
| `fee` | `string` | Trading fee |
| `transaction_id` | `uint64` | Transaction identifier |
| `fee_token` | `string` | Token used for fee payment |
| `twap_id` | `optional uint64` | TWAP order identifier; absent if not a TWAP fill (`db_out` writes absent as 0) |
| `client_order_id` | `bytes` | Client-specified order ID |
| `liquidation` | `FillLiquidation` | Liquidation details (if applicable) |
| `deployer_fee` | `string` | HIP-3 deployer fee paid on this fill |
| `builder` | `string` | Builder code address (HIP-3 builder-deployed venues) |
| `builder_fee` | `string` | Builder fee paid on this fill |
| `priority_gas` | `string` | Priority gas paid for this fill |

### FillSide Enum

| Value | Description |
|-------|-------------|
| `FILL_SIDE_UNSPECIFIED` | Unknown side |
| `FILL_SIDE_ASK` | Sell side |
| `FILL_SIDE_BUY` | Buy side |

### TradingDirection Enum

| Value | Description |
|-------|-------------|
| `TRADING_DIRECTION_UNSPECIFIED` | Unknown direction |
| `TRADING_DIRECTION_BUY` | Spot buy |
| `TRADING_DIRECTION_SELL` | Spot sell |
| `TRADING_DIRECTION_OPEN_LONG` | Open long position |
| `TRADING_DIRECTION_CLOSE_LONG` | Close long position |
| `TRADING_DIRECTION_OPEN_SHORT` | Open short position |
| `TRADING_DIRECTION_CLOSE_SHORT` | Close short position |
| `TRADING_DIRECTION_LONG_TO_SHORT` | Flip from long to short |
| `TRADING_DIRECTION_SHORT_TO_LONG` | Flip from short to long |
| `TRADING_DIRECTION_SPOT_DUST_CONVERSION` | Dust conversion |
| `TRADING_DIRECTION_LIQUIDATED_CROSS_LONG` | Cross long liquidation |
| `TRADING_DIRECTION_LIQUIDATED_CROSS_SHORT` | Cross short liquidation |
| `TRADING_DIRECTION_LIQUIDATED_ISOLATED_LONG` | Isolated long liquidation |
| `TRADING_DIRECTION_LIQUIDATED_ISOLATED_SHORT` | Isolated short liquidation |
| `TRADING_DIRECTION_AUTO_DELEVERAGING` | Auto-deleveraging event |
| `TRADING_DIRECTION_SETTLEMENT` | Position settlement |
| `TRADING_DIRECTION_NET_CHILD_VAULTS` | Net child vault positions |
| `TRADING_DIRECTION_BACKSTOP_BORROW_LIQUIDATION` | Backstop borrow liquidation |
| `TRADING_DIRECTION_PARTIAL_BORROW_LIQUIDATION` | Partial borrow liquidation |
| `TRADING_DIRECTION_SPLIT_OUTCOME` | HIP-4 split: X collateral → X Yes + X No outcome shares (mint) |
| `TRADING_DIRECTION_MERGE_OUTCOME` | HIP-4 merge: X Yes + X No → X collateral (burn) |
| `TRADING_DIRECTION_MERGE_QUESTION` | HIP-4 question merge: X Yes of every leg → X collateral (multi-outcome) |
| `TRADING_DIRECTION_NEGATE_OUTCOME` | HIP-4 negate: X No of outcome A → X Yes of every sibling under same question |

HIP-4 collateral reshapes (`SPLIT_OUTCOME`, `MERGE_OUTCOME`, `MERGE_QUESTION`, `NEGATE_OUTCOME`) and `SETTLEMENT` are not real order-book trades. They are recorded in the `fills` / `outcome_fills` tables for completeness, but materialized views treat them differently:

- `state_ohlcv_fills` excludes all five — OHLCV bars reflect taker market activity only.
- `state_user_by_coin` excludes the four collateral reshapes outright (no PnL, no notional volume). `SETTLEMENT` contributes to `realized_pnl` (the resolution payout is the realized portion for positions held to resolution) but does NOT count toward `transactions` / `buys` / `sells` / `volume_*`. `first_trade` / `last_trade` use the row's `fill_time` directly — for a (user, coin) whose only retained activity in the window is a settlement, `first_trade` equals the settlement timestamp.

This applies uniformly across dexes: HL emits `SETTLEMENT` on HIP-4 outcomes (resolution payouts) and on delisted builder-deployed perp markets (e.g. `km:SMALL2000`); both are treated as PnL-only.

### FillLiquidation

Present when the fill is part of a liquidation:

| Field | Type | Description |
|-------|------|-------------|
| `liquidated_user` | `bytes` | Address of liquidated user |
| `mark_px` | `string` | Mark price at liquidation |
| `method` | `string` | Liquidation method |

---

## ClickHouse Schema

The ClickHouse schema is organized in layers:

### Layer 0: Foundation

- `blocks` - Block metadata
- `TEMPLATE_EVENT` - Base template for all event tables

### Layer 1+: Event Tables

Each event type has its own table inheriting from `TEMPLATE_EVENT`, with projections for efficient querying by common fields like `user`, `validator`, `coin`, etc.

### Common Event Fields

All event tables share these base fields from `TEMPLATE_EVENT`:

| Field | Type | Description |
|-------|------|-------------|
| `block_num` | `UInt64` | Block number |
| `block_hash` | `String` | Block hash (hex with 0x prefix) |
| `timestamp` | `DateTime('UTC')` | Block timestamp |
| `minute` | `UInt32` | Relative minute number for partitioning |
| `event_index` | `UInt32` | Event index within the block |
| `event_hash` | `String` | Event/transaction hash (hex with 0x prefix) |
| `event_time` | `DateTime('UTC')` | Event-specific timestamp |

---

## Usage

### Building

```bash
cd clickhouse
make build
```

### Running with Substreams Sink

```bash
substreams-sink-sql run \
  clickhouse://<connection-string> \
  clickhouse/substreams.yaml \
  -e <hypercore-endpoint> \
  <start-block>:<stop-block>
```

## License

Apache-2.0

## Native fill extraction

Rust consumers can use this crate with `default-features = false` and call
`native::project(&block, max_fills)` on a decoded Firehose Hypercore block.
Projection borrows every fill field verbatim: decimal strings, nanosecond timestamps,
unknown enum values, liquidation metadata and original fill indexes are retained.
There is no Substreams runtime, WASM execution, network access or price computation
in this feature configuration. Bound input bytes/protobuf allocations before decode.
Missing headers and fill-count overflow fail without returning a partial prefix.

`decode::fills(payload, limits)` supplies bounded, fill-only protobuf admission
without any optional features. It uses the generated Prost header/fill decoder
once, checks encoded bytes before parsing, and checks each fill count before
decoding its body or growing the vector. This also limits empty-message
amplification. Unrelated event bodies are skipped without allocating or decoding
them; the result reports their count and has an empty `block.events`. Their inner
protobuf is deliberately not validated. Never pass this result to non-fill
projectors or call it a full-event decoder. Unknown fields follow the generated
schema's Prost semantics, and unknown top-level fields are counted. Byte and
fill-count limits bound admitted data and structures; they are not an RSS cap.
Clock/hash/parent/time validation still belongs to the source adapter.

`native::classify` is shared with the legacy formatter: regular fills, liquidation
fills and HIP-4 outcome fills remain distinct. Outcome classification takes
precedence even if a fill carries liquidation metadata. Invalid outcome coin names
retain their existing regular/liquidation classification. Decimal strings are not
silently converted to floats or validated as prices by the native API.

Default features retain the `map_fills` and `db_out` WASM entrypoints. The WASM
target keeps Substreams 0.7 and DatabaseChanges 3; native targets use Substreams
0.8 and DatabaseChanges 5 to coexist with other native chain decoders without
duplicate SDK allocator symbols. Payload bindings remain Prost 0.13 on both
targets. Clock/row Rust types follow the target's SDK; retained create-row wire
fields and normalized values are checked against the historical WASM corpus.
 `database_changes(&clock, &block)`
exposes the same current legacy formatter for host callers without invoking a
Substreams host function; it deliberately retains the old floating-point conversion
and field defaults. It still links Substreams types and is separate from the
runtime-free native projection. Matching the current formatter does not prove
parity with an older deployed package.

For fill-only legacy adapters, enable `legacy-rows` with default features disabled
and call `rows::fill_changes(&clock, &projection, limits)`. It reuses the same row
formatter over an existing `native::Projection`, without cloning or decoding the
block, traversing unrelated events, or invoking map handlers. It checks clock
number/time agreement, fill count, total encoded fill size and encoded output
size; `max_bytes` bounds the input and the output separately. These are admission
bounds, not a peak-memory guarantee. It retains `fills`, `fills_liquidation` and
`outcome_fills`, including outcome-first selection, original indexes,
floating-point conversion and field defaults. It omits the extra `blocks` row.
Consumers explicitly select their retained tables.

The output size is checked only after the complete `DatabaseChanges` is built, so
a block rejected for output size has already reached its peak. Measured peak RSS
for one block through `decode::fills`, `native::project` and `rows::fill_changes`,
including the payload buffer (release build, rustc 1.93.0, macOS arm64 with the
system allocator, `/usr/bin/time -l`, three runs each):

| Block | Limits | Payload | Result | Peak RSS |
|---|---|---|---|---|
| 61,378 typical fills of 232 bytes, the most the output limit fits | default | 14.2 MB | accepted, 67,108,798-byte output | 515 MiB |
| 65,536 empty fills | default | 0.13 MB | accepted, 49.4 MB output | 496 MiB |
| 65,536 fills padded to the payload limit | default | 33.5 MB | `Capacity` after formatting | 652 MiB |
| 100,000 fills padded to the payload limit | hard caps | 67.1 MB | `Capacity` after formatting | 1,088 MiB |

Default limits are 32 MiB / 65,536 fills for `decode::fills` and 64 MiB / 65,536
fills for `rows::fill_changes`; 64 MiB / 100,000 are the hard caps. Peak grows
mostly with fill count (about 7.7 KiB per fill, even for empty fills). Padded fills
carry long hashes, which each row repeats hex-encoded in a field and its primary
key. Each run took 0.5 to 1.3 s. Other allocators and platforms differ, and callers
that re-encode or normalize the rows hold further copies.

The [25-case historical corpus](tests/fixtures/legacy-v0.4.0/README.md) executes
the exact released v0.4.0 WASM and matches retained fill/liquidation row fields,
order, primary keys, ordinals and operations. It lists the intentional error-path
differences. It is an offline package gate, separate from provider and serving parity.
The interpreter is a test dependency only; `legacy-rows` uses Substreams protobuf
and row types but includes no map handlers, ABI package or EVM decoder dependency.

The payload header lacks a block hash and parent hash: continuity, undo and source
identity must come from the Firehose envelope. `twap_id` is `optional`, as in the
upstream schema, so the projection tells an absent TWAP id from zero; the legacy row
formatter and the non-nullable ClickHouse `UInt64` columns still write 0 for absent.
This API does not qualify live delivery, change package versions, or add typed
serving contracts.
