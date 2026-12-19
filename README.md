# Upgradeable Reserve Vault Factory

| Document version | Date | Changes |
|---|---|---|
| V1.1 | 2026-12-20 | Specify per-vault accounting, deterministic deployment, upgrade checks and operational evidence |
| Initial specification | 2026-12-07 | Publish factory and vault requirements |
| Draft | 2026-12-06 | Define single-asset reserves and vault versions |

## 1. Overview

Teams deploy isolated mUSDC reserves through a single factory. Each vault issues transferable shares, settles deposits and redemptions against its own balance and retains its address across one approved upgrade. V1 and V2 refer to vault implementations.

**Status** · [Product specification](产品设计.md). Implementation, tests, upgrade validation and deployment are pending.

| Parameter | Value |
|---|---|
| Asset | Exact-transfer mUSDC, 6 decimals |
| Shares | ERC-20, 9 decimals, offset 3 |
| Initial cap | 100,000 mUSDC (100000e6 raw) per proxy |
| Fees | Zero |
| V1 | Fixed cap and ERC-4626 settlement |
| V2 | Deposit controls and 48-hour cap delay |

## 2. Functional requirements

### 2.1 Factory

Bind immutable asset, V1 and V2 addresses in the factory constructor in that order. Require distinct contracts with code, asset precision 6, expected implementation versions and the ERC-1967 implementation slot from each direct UUPS UUID query. Reject failed or malformed reads. Verify code hashes against the release manifest before publication.

The caller becomes admin. Admin and guardian must be distinct nonzero addresses. Use the following deterministic inputs, including the complete proxy creation code.

```text
key = keccak256(abi.encode(admin, salt))
data = abi.encodeCall(IReserveVaultV1.initialize, (admin, guardian, asset, implementationV2, 100000e6))
initCode = abi.encodePacked(type(ERC1967Proxy).creationCode, abi.encode(implementationV1, data))
predicted = last20(keccak256(abi.encodePacked(bytes1(0xff), address(factory), key, keccak256(initCode))))
```

Deploy with CREATE2, initialize inside the proxy constructor and register once under key, all atomically. Prediction is read-only. For a used key return the registered address for matching roles and reject a different guardian. Duplicate deployment always fails. Lookup returns zero before registration. A prefunded address contributes its existing balance to assets without issuing shares.

### 2.2 Share settlement

Use OpenZeppelin ERC4626Upgradeable with a decimals offset of 3. Let A be the proxy's actual mUSDC balance and S its share supply before the operation. All arithmetic uses raw units and full-precision multiplication followed by division.

| Operation | Result |
|---|---|
| deposit, previewDeposit, convertToShares | floor(assets × (S + 1000) / (A + 1)) |
| mint, previewMint | ceil(shares × (A + 1) / (S + 1000)) |
| withdraw, previewWithdraw | ceil(assets × (S + 1000) / (A + 1)) |
| redeem, previewRedeem, convertToAssets | floor(shares × (A + 1) / (S + 1000)) |

Use a standard mUSDC fixture with a fixed supply of 1,000,000e6 raw units for local tests. Keep the underlying exact-transfer and non-rebasing. A direct gift changes A only. Even after full redemption residual assets may remain. No sweep. Share transfers, minting and payouts to the proxy itself are forbidden.

- Pull exact assets from caller and mint to receiver. On exit burn owner shares and pay receiver. Delegates spend actual burned shares from allowance. Maximum approval remains unchanged.
- Check sender and receiver balance deltas. Guard every asset operation against nested writes. Both protected entries share internal settlement logic with the standard methods. Enforce the signed minimum once, allowing equality. Emit one standard Deposit or Withdraw per successful settlement alongside ERC-20 logs.
- With capacity C = max(cap − A, 0), maxMint is the deposit conversion of C. If maxMint is zero, maxDeposit is zero. Otherwise maxDeposit is C. Both return zero for pause, zero receiver or proxy receiver. Previews ignore deposit limits and permissions.
- maxWithdraw returns the redemption conversion of the owner's balance. maxRedeem returns that balance if maxWithdraw is positive, else zero. Exit limits ignore the cap and deposit pause. Views use current balances without iterating over holders.

### 2.3 Upgrade and controls

Lock both implementations with _disableInitializers in their constructors. Initialize each inherited component exactly once in the proxy. Keep admin, guardian, asset, approved target and cap in proxy state. Both versions expose a pure implementation version. No separate proxy administrator.

The admin calls upgradeToAndCall on the V1 proxy with the configured V2, zero value and exactly the four bytes of initializeV2(). Validate proxy context, admin, target and payload before delegation. Enforce target and admin in _authorizeUpgrade as well. V2 initialization requires the active proxy, admin and reinitializer(2). Set deposits open and the proposal empty. Keep inherited state, storage namespaces and existing field types and order unchanged. V2 rejects any further upgrade through both paths. A failed upgrade preserves the prior implementation and state.

In V2 the guardian pauses deposits and the admin resumes them. Share transfers and exits remain available. Only the admin queues one cap in the range 1 to 10¹² raw units inclusive (maximum 1,000,000 mUSDC) or executes it at or after the queued timestamp plus 172800 seconds. Either role may cancel before execution, including after maturity. Execution and cancellation clear both pending fields. Pause and proposal states are independent. A cap below A blocks new entries until sufficient headroom returns.

## 3. Public interface

The standalone declarations cover factory and vault-specific methods. The declarations include the four settlement methods. V1 implements the complete [ERC-4626 surface](https://eips.ethereum.org/EIPS/eip-4626) and ERC-20 metadata, balances and approvals. Standard selectors are inherited. V2 retains all V1 methods.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.28;

interface IReserveVaultFactory {
    error InvalidConfiguration();
    error AlreadyDeployed();
    event VaultDeployed(address indexed admin, address indexed guardian,
        bytes32 indexed salt, address vault);

    function asset() external view returns (address);
    function implementationV1() external view returns (address);
    function implementationV2() external view returns (address);
    function computeVaultAddress(address admin, address guardian, bytes32 salt)
        external view returns (address);
    function deployVault(address guardian, bytes32 salt) external returns (address);
    function vaultOf(address admin, bytes32 salt) external view returns (address);
}

interface IReserveVaultV1 {
    error InvalidConfiguration();
    error InvalidRecipient();
    error InvalidShareRecipient();
    error InvalidAmount();
    error DepositCapExceeded();
    error DustShares();
    error DustAssets();
    error InsufficientShares();
    error SlippageExceeded();
    error ReceiptMismatch();
    error Unauthorized();
    error InvalidImplementation();
    error InvalidUpgradeData();

    function initialize(address admin_, address guardian_, address asset_,
        address approvedV2_, uint256 initialCap) external;
    function version() external pure returns (uint256);
    function admin() external view returns (address);
    function guardian() external view returns (address);
    function approvedV2() external view returns (address);
    function cap() external view returns (uint256);
    function deposit(uint256 assets, address receiver) external returns (uint256 shares);
    function mint(uint256 shares, address receiver) external returns (uint256 assets);
    function withdraw(uint256 assets, address receiver, address owner)
        external returns (uint256 shares);
    function redeem(uint256 shares, address receiver, address owner)
        external returns (uint256 assets);
    function depositWithMinShares(uint256 assets, address receiver, uint256 minShares)
        external returns (uint256 shares);
    function redeemWithMinAssets(uint256 shares, address receiver, address owner, uint256 minAssets)
        external returns (uint256 assets);
    function upgradeToAndCall(address newImplementation, bytes calldata data) external payable;
}

interface IReserveVaultV2 is IReserveVaultV1 {
    error UpgradeDisabled();
    error DepositsSuspended();
    error AlreadyPaused();
    error NotPaused();
    error InvalidCap();
    error PendingCapUpdateExists();
    error NoPendingCapUpdate();
    error CapUpdateNotReady();

    event V2Initialized(address indexed admin);
    event DepositPaused(address indexed guardian);
    event DepositResumed(address indexed admin);
    event CapUpdateQueued(address indexed admin, uint256 newCap, uint256 executableAt);
    event CapUpdateExecuted(address indexed admin, uint256 oldCap, uint256 newCap);
    event CapUpdateCancelled(address indexed caller, uint256 cancelledCap);

    function initializeV2() external;
    function pause() external;
    function unpause() external;
    function queueCapUpdate(uint256 newCap) external;
    function executeCapUpdate() external;
    function cancelCapUpdate() external;
    function depositPaused() external view returns (bool);
    function pendingCap() external view returns (uint256);
    function pendingExecutableAt() external view returns (uint256);
    function minCapDelay() external pure returns (uint256);
}
```

## 4. Validation and events

Each successful custom action emits its matching event once. Preserve standard Upgraded and initializer logs. On failure restore all balances, allowances, roles, proposal state and logs. Apply reentrancy guards before settlement checks. Propagate token and library errors when the underlying call fails.

- **Factory** · InvalidConfiguration → AlreadyDeployed → proxy execution. Initializer locks and replay protection precede configuration validation.
- **Entry** · DepositsSuspended in V2 → InvalidRecipient for zero or InvalidShareRecipient for self → InvalidAmount → DepositCapExceeded → DustShares → SlippageExceeded → ReceiptMismatch. Compare required assets to available capacity after computing the quote. Reject self-directed share transfers with InvalidShareRecipient.
- **Exit** · InvalidRecipient for zero owner, zero receiver or proxy receiver → InvalidAmount → InsufficientShares → DustAssets → SlippageExceeded → allowance and transfer checks → ReceiptMismatch.
- **Upgrade** · UUPS context → Unauthorized → InvalidImplementation → InvalidUpgradeData for wrong data or value. V2 proxy upgrades fail with UpgradeDisabled. Use library initialization errors on replay.
- **Controls** · Unauthorized precedes state checks. Reject repeated pause or resume with AlreadyPaused or NotPaused. Queue checks InvalidCap then PendingCapUpdateExists. Execute and cancel require a proposal or revert NoPendingCapUpdate. Early execution reverts CapUpdateNotReady.

## 5. Verification and release

Target Solidity 0.8.28, Foundry, OpenZeppelin Contracts and Contracts Upgradeable v5.1.0. Pin tooling, dependency commits, compiler and optimizer settings. Keep factory, V1 and V2 in separate source files under src. Run unit, integration and stateful tests from test/ReserveVaultFactory.t.sol.

| ID | Acceptance evidence |
|---|---|
| T01 | Independently derive address, vary guardian and admin, pre-fund, deploy, verify registration and failed initialization rollback. Test duplicate salts across and within namespaces. |
| T02 | Empty vault deposit of 100,000,000 raw assets issues 100,000,000,000 shares. Test all four rounding directions, previews, delegated exits, finite and unlimited approvals, receiver restrictions and standard logs. |
| T03 | Deposit 1 raw asset, donate 1 and verify deposit of 1 now quotes 666 shares, mint of 667 costs 2, redemption of 666 returns 0 and withdrawal of 1 burns 667. Reject dust. Test protected limits at equality and one unit above. |
| T04 | Reach cap exactly and exceed it by one unit. Check all entry paths, donation above cap, tiny capacity, max views and residual balances. Exits stay open. |
| T05 | Deploy A and B. Snapshot proxy slots, asset, balances, total assets, supply, allowances, roles and cap. Upgrade A, compare every field, exercise old methods and show B remains V1. Reject direct initialization, replay, unauthorized caller, alternate target, value, empty or trailing data and second upgrade. |
| T06 | Test every privileged action from both roles and a stranger. Pause blocks all entries. Views, delegation, transfers and exits continue. Test repeated pause and resume. |
| T07 | Check cap values 0, 1, 10¹² and 10¹² + 1 raw. Exercise delay −1, equality and +1 second, concurrent requests, cancellation before and after maturity, rescheduling, reduction below balance and recovery by withdrawal. Repeat during pause. |
| T08 | Inject callback, false return, inexact transfer and failed payout. Fuzz conversions and run stateful multi-user sequences across upgrades. Assert exact errors, events and rollback. |

Track every share recipient in the invariant handler. Check sum of balances equals supply, proxy balance equals totalAssets, inflows plus gifts minus payouts equal actual reserves, and no successful entry exceeds the active cap. Operations on A must leave B unchanged.

Run forge fmt --check, forge build, forge test and a separate invariant suite in CI. Archive failures and reproducible seeds. Compare compiler storage layouts and validate namespaced storage with [OpenZeppelin upgrade tooling](https://docs.openzeppelin.com/upgrades-plugins/writing-upgradeable). Block release on an incompatible layout, a changed target hash or a failing suite.

Rehearse on a clean Anvil chain. Record chain ID, source revision, bytecode hashes, constructor arguments, [CREATE2 inputs](https://eips.ethereum.org/EIPS/eip-1014), proxy addresses, receipts and before/after snapshots. Verify the [implementation slot](https://eips.ethereum.org/EIPS/eip-1967) independently. Monitor upgrades, deposit pauses and cap proposals by proxy. On an unexpected change, suspend new entries where available, reconcile balances and publish incident instructions. V2 has no rollback path. Preserve exit access and prepare a separate user-directed migration if required.
