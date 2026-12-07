# Upgradeable Reserve Vault Factory

Deterministic deployment of isolated ERC-4626 reserve vaults with a tightly scoped UUPS upgrade and deposit safety controls.

**Status:** Specification only. Implementation, security verification and deployment are pending.

## Product

Each vault holds one fixed ERC20 asset, issues shares, and lets holders redeem their asset claims. The factory deploys independent ERC1967 proxies; the depositor's vault address does not change when its implementation changes. No admin withdrawal of user assets.

| Parameter | Value |
|---|---|
| Underlying | Standard mUSDC (6 decimals) |
| Share precision | 9 decimals, offset 3 |
| Initial cap | 100,000 mUSDC |
| Cap change delay | 48h in V2 |
| V1 | Fixed cap, ERC4626 entrypoints |
| V2 | Guardian pause, Admin resume, delayed cap |
| Upgrade | One permitted V1→pinned V2; atomic initialization |
| Fees | None |

## Function modules

**Factory:** computeVaultAddress(admin,guardian,salt), deployVault(guardian,salt), vaultOf(admin,salt). Salt is namespaced by caller/admin; deterministic init code includes implementation and initialization data. Register once per key.

**V1:** initialize, deposit, mint, withdraw, redeem, depositWithMinShares, redeemWithMinAssets, upgradeToAndCall. All ERC4626 conversion, preview and max views; ERC20 share allowances. No arbitrary implementation selection.

**V2:** initializeV2, pause, unpause, queueCapUpdate, executeCapUpdate, cancelCapUpdate. V2 preserves storage, cap, balances and allowances, and rejects further upgrades.

## Required public interface

~~~solidity
// Factory
function computeVaultAddress(
    address admin, address guardian, bytes32 salt
) external view returns (address vault);
function deployVault(address guardian, bytes32 salt)
    external returns (address vault);
function vaultOf(address admin, bytes32 salt)
    external view returns (address vault);

// V1 proxy and inherited ERC-4626
function initialize(
    address admin, address guardian, address asset,
    address approvedV2, uint256 initialCap
) external;
function deposit(uint256 assets, address receiver)
    external returns (uint256 shares);
function mint(uint256 shares, address receiver)
    external returns (uint256 assets);
function withdraw(uint256 assets, address receiver, address owner)
    external returns (uint256 shares);
function redeem(uint256 shares, address receiver, address owner)
    external returns (uint256 assets);
function depositWithMinShares(
    uint256 assets, address receiver, uint256 minShares
) external returns (uint256 shares);
function redeemWithMinAssets(
    uint256 shares, address receiver, address owner, uint256 minAssets
) external returns (uint256 assets);
function upgradeToAndCall(address newImplementation, bytes calldata data)
    external payable;

// V2 additions
function initializeV2() external;
function pause() external;
function unpause() external;
function queueCapUpdate(uint256 newCap) external;
function executeCapUpdate() external;
function cancelCapUpdate() external;
~~~

The inherited ERC-4626 view and ERC-20 surfaces remain standard. The engineering details below define every custom getter and validation rule.

## Accounting

```text
A = actual asset balance of proxy
S = total share supply
assetsToShares = assets * (S + 1000) / (A + 1)
sharesToAssets = shares * (A + 1) / (S + 1000)
```

Round down deposit/redeem, up mint/withdraw. Cap limits contract deposits and mints based on actual assets; direct donations can exceed cap. Withdrawals remain available after pause or cap reduction. Preview reflects conversion, not cap or permission; max functions reflect available capacity. No sweep or guaranteed yield. See the [product design (中文)](产品设计.md) for user-facing behavior. Engineering details below specify error order, events, storage and tests.

## Safety

- Deploy atomically through CREATE2 ERC1967Proxy. Lock implementation initializers.
- Upgrade only through the affected proxy and fixed admin to configured V2 with exact initializeV2 calldata; no ETH, no arbitrary target, no later upgrade.
- Validate storage compatibility separately; version pins are not an audit guarantee.
- Guardian pauses new deposits/mints and may cancel pending cap; Admin resumes and schedules/executes updates. Users retain their redemption rights.
- Prevent zero-output deposits/redemptions and self-held shares. Exact-transfer standard assets; no rebasing, fees, blacklist or transfer callbacks supported.
- Virtual offset mitigates deposit inflation but cannot guarantee price safety; protected wrappers check user limits.

## Testing

T01 deterministic deployment; T02 standard shares and four rounding directions; T03 donation/inflation and limits; T04 initial cap; T05 two-instance upgrade isolation, initializer and authorization negatives; T06 pause; T07 timing/cap reduction; T08 fuzz, invariant and failed transfers; D01 reproducible local deployment. All are intended, not executed.

## Intended structure

```text
src/ReserveVaultFactory.sol
src/ReserveVaultV1.sol
src/ReserveVaultV2.sol
test/ReserveVaultFactory.t.sol
foundry.toml
```

Three business files correspond to three separately deployed bytecodes, not gratuitous interfaces or wrappers. Tests and substitutes share one test file. Solidity ^0.8.28, pinned OZ/Upgradeable v5.1.0.

References: [ERC4626](https://eips.ethereum.org/EIPS/eip-4626), [CREATE2](https://eips.ethereum.org/EIPS/eip-1014), [OpenZeppelin upgradeable patterns](https://docs.openzeppelin.com/upgrades-plugins/writing-upgradeable), [OpenZeppelin ERC4626](https://docs.openzeppelin.com/contracts/5.x/erc4626).

## Detailed engineering specification（中文）

### 2. 从函数反推架构

```mermaid
flowchart LR
    D[Deployers] --> F[VaultFactory]
    F --> A[Vault A proxy]
    F --> B[Vault B proxy]
    A -. V1 to V2 .-> I2[Implementation V2]
    B -. V1 .-> I1[Implementation V1]
    U[Share holders] <-->|Assets / shares| A
```

### 工厂

- 构造 ReserveVaultFactory(asset,implementationV1,implementationV2)：绑定三地址，验证代码存在、资产精度、版本不同且部署清单验证，不可修改。
- computeVaultAddress(address admin,address guardian,bytes32 salt) → address：预测。两个角色非零、不同。
- deployVault(address guardian,bytes32 salt) → address：Admin=msg.sender；原子部署 ERC1967Proxy，构造时调用 V1.initialize，登记并发事件。
- vaultOf(address admin,bytes32 salt) → address：登记地址，无记录返回0。

有效 salt=keccak256(abi.encode(admin,salt))；init code=ERC1967Proxy.creationCode + abi.encode(V1,encoded initialize(admin,guardian,asset,V2,100000e6))；预测按 CREATE2 factory、salt、init code hash。不得只 hash salt。相同(admin,salt)仅部署一次，不同 guardian 不可绕过重复登记；已登记时 compute 匹配原配置返回已有地址，不匹配回滚 AlreadyDeployed。任何人可部署自己的实例，不可抢他人盐/角色。工厂无资产提取路径。预付预测地址不铸份额，可能消耗 cap；不建议预付，误转资产不承诺救回。

### V1: 资金与升级

- initialize(address admin,address guardian,address asset,address approvedV2,uint256 initialCap)：一次性通过代理执行、父类 initializer、固定配置。
- deposit(uint256 assets,address receiver) → uint256 shares：实际实收，按当前兑换率铸份额。
- mint(uint256 shares,address receiver) → uint256 assets：取得指定份额，支付向上取整资产。
- withdraw(uint256 assets,address receiver,address owner) → uint256 shares：取出指定资产、烧对应份额。
- redeem(uint256 shares,address receiver,address owner) → uint256 assets：指定份额换回原币。
- depositWithMinShares(uint256 assets,address receiver,uint256 minShares) → uint256 shares；redeemWithMinAssets(uint256 shares,address receiver,address owner,uint256 minAssets) → uint256 assets：复用对应业务、交易中校验滑点。
- upgradeToAndCall(address newImplementation,bytes data)：仅 admin，通过代理，目标只能为批准 V2，data 必须是无参 initializeV2 的精确编码，禁止 ETH；升级和初始化同交易。

ERC4626 查询：asset、totalAssets；convertToShares/convertToAssets；previewDeposit/previewMint/previewWithdraw/previewRedeem；maxDeposit/maxMint/maxWithdraw/maxRedeem；继承标准 ERC20 查询和转账授权。额外 getter：admin、guardian、approvedV2（address）；depositCap、availableDepositCapacity（uint256）；version（uint8=1/2）。

### V2: 安全控制

- initializeV2()：仅 admin、reinitializer(2)，新增 depositPaused、pendingCap、pendingExecutableAt（初始 false/0/0），不改原 cap。
- pause()：Guardian；停止 deposit/mint/wrapper，不停 withdraw/redeem/transfer。
- unpause()：Admin。
- queueCapUpdate(uint256 newCap)：Admin；正值、只有一个 pending，记 48h 后可执行秒。
- executeCapUpdate()：Admin；到期才可更新，清除 pending。
- cancelCapUpdate()：Admin 或 Guardian；清空尚未执行申请。
- 额外 views：depositPaused() bool、pendingCap()/pendingExecutableAt()/minCapDelay() uint256；version()=2。V2 所有继续升级请求拒绝。

### 公共写入接口签名

完整公共接口见上文 Required public interface。

标准 ERC4626 全部查询由继承实现；以上为 ABI 规格，不是在空白源码中填入答案。

### 3. 会计及边界

A=实际 underlying balanceOf(proxy)；S=actual share supply；virtual assets=1、virtual shares=1000，单位均为最小单位。采用 OZ ERC4626Upgradeable 与 offset=3，不复写标准 ERC20。

| 方法 | 计算 |
|---|---|
| deposit / convertToShares | floor(assets×(S+1000)/(A+1)) |
| mint / previewMint | ceil(shares×(A+1)/(S+1000)) |
| withdraw / previewWithdraw | ceil(assets×(S+1000)/(A+1)) |
| redeem / convertToAssets | floor(shares×(A+1)/(S+1000)) |

用操作前快照，Math.mulDiv；一次性四种舍入。空库100 mUSDC=100,000,000 raw assets，铸100,000,000,000 raw shares，即100 share。直接捐赠不铸份额、增加实际 A；虚拟偏移有可能造成少量残余，不能保证最后一个持有人拿走一切。不存在 share 持有人时捐赠仍留库，无任意清理。offset 降低 inflation 攻击收益，仍需要滑点约束，不保证绝对防操纵。

标准 ERC20 资产精确收付，零输入、零计算份额/赎回资产、无效地址、余额不足均拒绝；禁止向 proxy 自身转账/铸份额，防止锁死；授权第三方可按 owner 份额提现，有限 allowance 减去烧毁份额，无限 allowance 不减。所有外部资产操作 nonReentrant、遵循 CEI，实际余额差严格核验，失败原子回滚。wrapper 复用内部标准入口，不能重复取得锁或发重复事件。

cap 是入金限制，不是硬 TVL 保证：capacity=max(0,cap−A)。直接捐赠可超 cap。deposit / mint 分别核验实际所需资产≤capacity；所有 wrappers 同规则。maxDeposit=capacity，maxMint=floor(capacity×(S+1000)/(A+1))；暂停或无效 receiver 时为0；极端输入需避免 max 溢出（饱和）。maxWithdraw 为所有者当前份额兑换资产向下取整；maxRedeem 为其份额（若全部兑出也为0则0）。preview 只反映数学，不因暂停或 cap 改变；max 反映实际限制，不因暂停而 revert。withdraw/redeem 不受 cap 与暂停约束。降 cap 低于 A 可执行，后续存款被关，赎回后逐步恢复。

### 4. 升级和权限

实现构造禁用 initializer；代理一次初始化，调用一致的 OZ Upgradeable 父初始化。地址/配置在代理存储中。同一版本布局、继承序不变，V2 追加字段；业务数据不移动、不重置。V1 覆盖 UUPS 公共 upgradeToAndCall 和 _authorizeUpgrade：onlyProxy、固定 admin、固定 approvedV2、精确 initializeV2 calldata、零 ETH；不允许任意升级或不初始化升级。V2 覆盖升级入口及 authorization 拒绝继续升级。工厂不能升级用户 proxy，也没有 Transparent proxy admin 旁路。直接实现 initialize、二次初始化、恶意 target / data、未授权、V2→任意实现都须回滚。

A 实例升级后，A 地址、A/S、份额余额、授权、cap、admin、guardian 等不变；B 实例仍V1。必须保存布局报告，版本地址由部署清单验证；固定 implementation 也有供应链与代码安全风险，不是审计证明。V1 无 pause，V2 增加暂停/延时；这是版本区别。Guardian 不可恢复、不取资产；管理员无任意提款、转移角色、改变资产/offset 或 sweep。暂停不阻止 cap 队列操作；t==executableAt 可以执行；重复暂停或解暂停回滚。密钥丢失影响运维，不影响正常赎回。

### 5. 事件与错误

标准 ERC4626 Deposit、Withdraw 及 ERC20 Transfer/Approval；wrapper 只发一次标准事件。Factory: VaultDeployed(admin indexed,guardian indexed,salt indexed,vault)。OZ Upgraded(implementation indexed)。V2: V2Initialized(admin indexed)、DepositPaused(guardian indexed)、DepositResumed(admin indexed)、CapUpdateQueued(admin indexed,newCap,executableAt)、CapUpdateExecuted(admin indexed,oldCap,newCap)、CapUpdateCancelled(caller indexed,cancelledCap)。金额按 raw 单位。

**检查顺序**：重入库优先；标准 token/授权错误允许传播；业务失败不留下状态/日志。
- Factory：InvalidConfiguration → AlreadyDeployed → 底层部署/初始化失败（原子）。
- initialize：库 InvalidInitialization → InvalidConfiguration；V2 另需 admin 和 proxy。
- deposit/mint：DepositPaused（V2）→ InvalidRecipient → InvalidAmount → DepositCapExceeded → DustShares（deposit）→ SlippageExceeded（wrapper）→ ReceiptMismatch。
- withdraw/redeem：InvalidRecipient → InvalidAmount → InsufficientShares → DustAssets（redeem）→ SlippageExceeded（wrapper）→ allowance 错误 → ReceiptMismatch。
- share transfer 或 mint 至自身：InvalidShareRecipient（入金的接收者检查阶段）；升级：onlyProxy 库错误 → Unauthorized → InvalidImplementation → InvalidUpgradeData；V2 UpgradeDisabled。
- pause/unpause：Unauthorized → AlreadyPaused/NotPaused。
- queue：Unauthorized → InvalidCap → PendingCapUpdateExists；execute：Unauthorized → NoPendingCapUpdate → CapUpdateNotReady；cancel：Unauthorized → NoPendingCapUpdate。

### 7. 验收

**T01 Factory**：预测=部署、配置改变地址、不同用户/salt 隔离、同 key 拒绝、非零角色及代码、原子初始化不可抢、工厂不托管。

**T02 ERC4626**：四种操作与 preview、6→9精度、四舍入方向、标准事件、第三方有限/无限 allowance、零输入/零输出与实际收付。

**T03 Donation**：捐赠仅增 A，不增 S；极小额、前置 donation、minShares/minAssets 失败及虚拟残余；无任意 sweep。

**T04 V1 cap**：四种操作及 wrapper，deposit/mint 恰等于/超过上限、maxDeposit/maxMint、捐赠超 cap、赎回保持，拒绝份额自转。

**T05 Upgrade**：两个用户部署两库、存入、转账、approve；A 升级后 proxy、资产、A/S、个人余额、allowance、cap、角色不变，B 仍V1；直接实现初始化、重复初始化、非Admin、错误 target、空/错误 data、再次升级拒绝；保存 storage layout。

**T06 V2 controls**：角色与暂停、同状态错误、max=0、preview 不变、所有出金正常、暂停不影响 cap 队列。

**T07 Timelock**：48h−1/等于/之后、重复 pending、两角色取消、非授权、降 cap 至 A 以下、新增受限、资产下降恢复 cap、实例隔离。

**T08 Security**：重入、false/revert、非精确转账、原子回滚；fuzz 份额转换与余额；handler 总份额=已知用户余额和、资产实账、升级保持状态、cap 对合约入金成立。

**D01 Reproducible deployment**：Anvil 两个实例和实际升级，保存 solc/OZ、源文件、实现/代理地址、初始化参及 layout diff；执行记录不夸大为审计。

### 8. 文件及开发顺序

这里拆三个业务源码是有必要的：三个不同部署 bytecode，不是为了增加文件：

- src/ReserveVaultFactory.sol
- src/ReserveVaultV1.sol
- src/ReserveVaultV2.sol
- test/ReserveVaultFactory.t.sol（所有 mock/升级/不变式同文件）

配置 foundry.toml 后续补。先数学与资产操作→V1 可初始化代理→CREATE2→真实升级保留状态→V2 cap/guardian→负面与不变式。源码和测试文件已初始化为空白占位，实际实现、配置及验证尚未完成。
