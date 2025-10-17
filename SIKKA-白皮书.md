**目标**：以工程与密码学视角，完整阐述一条面向 RWA（Real-World Assets）的高可信、公有链的系统设计与代码实现路线，突出可验证合规、原像安全与可组合性。


## 0. 摘要（Abstract）

Sikka[^sikka] 面向企业与机构的 RWA（Real‑World Assets）上链需求，核心做法是把监管与业务规则写成机器可读的策略（SPDL），并以零知识/可携证明（ZK/PCD）与预编译（Policy/ZK/BLS/TEE）在 mempool 预筛与执行期复核两层保证一致性与可回放性；任何状态变更都附“证据包”（proofRef + 公开信号），便于审计与重演。  

目标是性能与合规并重：finality < 2s、批量 ZK 验证 ≈ <2ms/tx @ N=128、可观测性遵循 OpenTelemetry。


### AI 增强说明（AI Augmentation Overview）

Sikka 在全栈引入“AI‑in‑the‑loop”，但仅作为辅助：  

- LLM 帮助把自然语言条款起草为策略草案  
- 异常检测发现潜在审查或可疑来源  
- 贝叶斯优化/仿真用于参数回放与基准  
- 联邦学习与差分隐私用于欺诈/额度模型  

所有 AI 输出都要落到可验证证据上：模型版本与指纹入库，推理结果随 traceID 入链上事件，链上裁决仍以策略与证明为准，人类对关键环节“定锚”。


### AI × RWA 实例速览（Examples of AI‑backed Real‑world Verification）

**豪华地产（Luxury Real Estate）**  
高分辨率立面、无人机航拍与户型图结合城市数据（噪声、绿化、景观遮挡），AI 生成“估值区间 + 可信区间（CI）”与风险标签（违建、遮挡、结构异常）。估值结论由评估机构签章为 VAL‑PCD 上链，公开信号仅含 `asOf, mu, ci, comps_hash`。

**艺术品（Fine Art / Provenance）**  
多模态识别画布纹理/笔触频谱/颜料光谱与签名样式，叠加展览/拍卖/海关流转记录构建来源图谱；AI 给出“风格一致性/真伪概率”，仅作为聚合权重辅因子，最终由鉴定机构签章为 VAL‑PCD/PROV‑PCD。公开信号示例：`style_score, period, prov_root`。

**稀有商品（Rare Goods：腕表/珠宝/球鞋等）**  
结合序列号、NFC/RFID 与市场行情抓取，AI 标注“真伪/串货/同图多挂”风险；品牌或第三方溯源机构作为 Attester 出具 CUSTODY‑PCD/ANTI‑COUNTERFEIT‑PCD，异常自动进入 Frozen/Review 路径。

**大宗/供应链（Commodities / Logistics）**  
卫星遥感/热红外与港口 AIS 轨迹辅助核实仓储/装船；AI 识别“异地异常/异步数据”，与仓单/保单承诺共同形成 POR‑PCD/CUSTODY‑PCD，降低单一点假风险。


### 端到端最小例（Minimal End‑to‑End Example）

演示“AI 推断 → 形成公开信号 → 由鉴定/评估方签章 → 以 PCD 上链被策略消费”的最小闭环：

```python
# 1) AI 推断（以艺术品为例）
score = art_model.predict({"macro": photo, "micro": raking, "spectrum": xrf})
prov_root = merkle_root(provenance_events)
public = {"asOf": ts, "style_score": float(score), "prov_root": prov_root}

# 2) 鉴定机构签章为 PCD（仅公开最小信号）
pcd = attester.sign(kind="VAL", public_signals=public, payload=commit(artifact_hash))

# 3) 上链：ProofHub 校验并发布 proofRef
oK, ref = ProofHub.submit_and_verify(pcd)

# 4) 策略消费（Solidity，Policy 只看公开信号）
// R3: 风格一致性低于阈值或来源图谱不完整则拒绝
(bool ok,, uint reason) = ISikkaPolicy(SikkaPrecompile.POLICY)
  .verify(policyBlob, proofBlob, abi.encode(public));
require(ok && reason==0, "POLICY_DENY");
````

**关键点**：AI 的分数/建议不直接改变状态；只有当其被合格的 Attester 签章并通过 SikkaProofHub 验证后，才以最小公开信号被策略判定消费，从而把“AI 的直觉”落为“可机验的事实”。


### 品牌理念 × AI（Brand Principles × AI）

* **Trust by Design｜信任即设计**：每份 AI 结果都有“来历与边界”可查（模型卡/数据指纹/签名/日志）。
* **Beauty Meets Verifiability｜美学与可验证并行**：面向豪宅、艺术品、稀有商品等高价值场景，既追求展示体验，也把价值/溯源/权属做成可机验事实。
* **Human‑in‑the‑Loop｜人机共创**：AI 起草、专家定锚、链上固化；AI 永远是“增益”，不是“裁决者”。


## 1. 设计原则（Design Tenets）

* **可验证合规（Verifiable Compliance）**：把规则写成策略，落到电路与字节码里。能过就放行，过不了会给出明确原因码与可操作建议。
* **最小外部信任根（Min‑Trust Anchors）**：少依赖“谁说了算”，多依赖“拿得出手、机器能验的凭证”。外部机构统一叫 Attester，产出的都是 PCD，出了问题就有质押与证书撤销机制。
* **模块化与预编译（Modular × Precompiles）**：ZK/BLS/PCD/TEE/Policy 做成系统内置的“标准按钮”。合约按需调用，减少重复造轮子，也更稳定。
* **激励与安全对齐（Security‑Aligned Incentives）**：成功验证有返利，失败不返；有审查或绕过就能被举报并惩罚；越合规，成本越低。
* **隐私与选择性审计（Privacy w/ Selective Audit）**：日常只暴露最小必要信息。监管要查，走程序化工单与一次性授权，所有动作都留痕。


## 2. 系统总览（System Overview / Architecture Overview）

**Design mantra**：Composable compliance, auditable externalities, and enterprise‑grade operability — 为 Sikka[^sikka] 的 RWA 堆栈奠基。

### 2.1 分层与职责（Layering & Responsibilities）

**L0 Identity & Keys｜身份与密钥**

* /sikka/identity：DID/VC（W3C）解析、门限密钥（DKG/MPC）、审计密钥托管（regulatory escrow）。
* 输出：可验证主体属性（VC claims）、合规模块可用的最小标签（minimal labels）。

**L1 Consensus & Settlement｜共识与结算**

* /sikka/consensus：BFT-PoS + BLS 聚合签名
* 最终性 < 2s
* 拜占庭容错 f < n/3
* 提议者选择：VRF × 质押权重
* 内置 Slash 证据标准：双签、离线、选择性审查

**L1.5 Compliance Plane｜合规平面**

* SikkaPolicyVM + SikkaPrecompilePolicy
* 策略 DSL（SPDL）→ EVM Bytecode + ZK Circuit
* mempool 预筛 + 执行期复核
* 产物：ALLOW|DENY + reasonId + policyHash + proofRef

**L2 Execution｜执行环境**

* SikkaEVM（主网 EVM 兼容） + 可选 SikkaWASM/SikkaMove
* 强化：BLS/ZK/PCD 预编译、原子多调用
* 资源模型：可启用“隔离执行域（isolated execution domain）”

**DA Layer｜数据可用性**

* /sikka/da：自带或对接 Celestia/Eigen 类 DA
* 指标：数据发布延迟、采样成功率、成本（$/MB/epoch）

**Core Services｜核心服务**

* SikkaAssetRegistry（资产生命周期状态机）
* SikkaProofHub（ZK/PoR/签章/TEE 报告聚合与验证）
* SikkaAttestationBridge（链下事件→链上事实）
* SikkaSettlementEngine（赎回、违约、优先级现金流）
* SikkaOracleSet（多源估值/FX/Index，t/n BLS 聚合）


### 2.2 端到端路径（End‑to‑End Paths）

* **发行（Onboarding）**：Issuer 注册资产 → 提交 Attester PCD → ProofHub 验证 → 资产进入 Live
* **交易（Transfer）**：客户端附 proofRef → 节点 PreCheck → 执行期复核 → ProofReceipt 产出
* **赎回/违约（Redemption/Default）**：SettlementEngine 自动排程，链下处置以可验证日志串联回链


### 2.3 P2P 与 Mempool（网络与交易生命周期）

* Gossip：合规标签优先传播
* Mempool：tx_queue + proof_queue + pcd_cache
* DoS 抑制：无效 tx 快速拒绝
* 可观测性：traceID 贯穿全链路


### 2.4 预编译与系统调用（EVM Syscalls）

```solidity
(bool ok, bytes32 policyHash, uint reasonId) = SikkaPrecompilePolicy.verify(policyBlob, proofBlob);
bool zkok = SikkaPrecompileZK.verify(vkBlob, proofBlob, pubSignals);
bytes memory agg = SikkaPrecompileBLS.aggregate(sigs, aggPk, msg);
(bool pcdOK, uint8 kind) = SikkaPrecompilePCD.verify(pcdBlob);
```

* 纯函数、无外部状态写入、可回放、可测量延迟


### 2.5 Observability & SLO

* **SLO**：finality < 2s；ZK 批量验证 < 2ms/tx（N=128）；BLS 验证 < 1ms
* **Metrics**：policy_eval_latency, zk_verify_latency, proof_cache_hit, pcd_source_entropy, censorship_reports
* **Tracing**：span{mempool.precheck, exec.verify, da.publish, receipt.emit}


### 2.6 Repo Morphology（仓库形态）

```
/sikka-chain
  /node
  /consensus
  /evm
  /policy-vm
  /proof-hub
  /da
  /oracles
  /bridge
/contracts
  SikkaAssetRegistry.sol
  SikkaPolicyVM.sol
  SikkaProofHub.sol
  SikkaSettlementEngine.sol
  SikkaTrancheToken.sol
```


### 2.7 Compliance‑First UX（合规优先的开发体验）

* SDK 自动注入 policyBlob 与 proofRef
* 错误可解释：reasonId → ruleId → message(locale)
* 本地一键私链（devnet）内置 SPDL 调试器


### 2.8 AI×RWA 行业场景

**豪华地产（Luxury Real Estate）**

```python
imgs = load_images([fasade, aerial, floorplan])
feat = cnn.encode(imgs) + gnn.encode(poi_graph)
price_mu, price_ci = hedonic_head(feat)
pcd = make_pcd(kind="VAL", public={"asOf": ts, "mu": price_mu, "ci": price_ci})
submit_proof(pcd)
```

**艺术品（Fine Art）**

```python
score = art_model.predict({"macro": photo, "micro": raking, "spectrum": xrf})
prov = build_provenance_graph(events)
weight = calibrate(score, prov.completeness)
pcd = attester.sign({"kind":"VAL","style":style,"score":score})
```

**稀有商品（Rare Goods）**

```python
seen = dedup_by_serial(photo, serial, nfc)
px = price_model.predict(feature_from_listings(listings))
if seen.duplicated or px.zscore > 3: flag(assetId)
```

**Takeaway**：Sikka[^sikka] 把合规提升为共识前的系统平面，以确定性与可回放为第一原则，服务企业级 RWA 流程的可审计性与可升级性。

# 3. 共识与网络（Consensus & P2P / Proposer‑Builder Separation）

## 3.1 共识内核（Consensus Core）

- **范式**：BFT‑PoS（HotStuff/Tendermint like）+ BLS 聚合签名；epoch 级 DKG  
- **最终性**：< 2s；出块目标 ~1s  
- **提议者选择（Proposer Selection）**：VRF(seed, stake, epoch)，抗偏置  
- **PBS（Proposer‑Builder Separation）**：引入 builder 市场，对 policy‑clean bundle 提供优先通道，避免“合规证明泄露导致的抢跑”

## 3.2 Mempool & PreCheck（速拒通道）

- `SikkaPolicyVM.PreCheck(tx)` 仅以公开标签/承诺判定  
- 非合规或证明确认失败的 tx 被直接丢弃（fast‑fail）  
- 交易优先级：proofRef freshness → fee/gas → age

## 3.3 惩罚与证据（Slashing & Evidence）

- **双签/离线**：标准 BFT 证据  
- **选择性审查**：若同 epoch 出现“含合规 tx 的区块被反复丢弃”，可由 censorship report 触发仲裁  
- **证据对象**：

```json
Evidence {
  kind,
  blockRange,
  txHashes[],
  witness
}
````

（可哈希与复验）

## 3.4 P2P 网络（Gossip & QoS）

* **拓扑**：基于 libp2p，使用 GossipSub
* **QoS**：对 policy‑clean 通道设置更高配额
* **DoS 防护**：Bloom 过滤、速率限制、节流桶（token bucket）与 IP 混洗

## 3.5 代码轮廓（Go‑like）

```go
func Propose(h uint64) Block {
    txs := Mempool.Take(Filter(SikkaPolicyVM.PreCheck))
    return BuildBlock(txs, DA.Commitments(), StateRoot())
}

func VerifyBlock(b Block) error {
    for _, tx := range b.Txs { 
        must(SikkaPrecompilePolicy.verify(tx.Policy, tx.Proof)) 
    }
    return nil
}
```

**Takeaway**：在 Sikka[^sikka] 中，共识与合规并行构成“两层防护网”；任何可反驳的行为都被压缩为可提交、可重放的证据对象。


# 4. 执行环境（Execution VM / Multi‑Runtime）

本章说明 Sikka[^sikka] 的执行面：以 EVM 为主运行时，辅以可选 WASM 分区/侧链；通过一组**预编译（precompiles）**把合规、证明与来源管理做成“系统能力”，并在 mempool 预筛（pre‑admission）→ 执行期复核（during‑execution） 两个阶段保证语义一致性。

还讨论 AA/Paymaster、Gas 计量、批量验证、热路径缓存与升级策略，并给出可运行/易改造的代码片段。

## 4.1 运行时栈（Runtime Stack）

* **EVM 主运行时**：与主流工具链（Solidity/Foundry/Hardhat）无缝；合规模块以预编译呈现
* **WASM 分区（可选）**：长计算/大内存的批验证或 TEE 交互，放在 WASM 侧执行，再以 proofRef + 公开信号回传 EVM
* **执行边界**：EVM 与 WASM 之间只传递不可变输入与短输出，大型 payload 以哈希/承诺表征

## 4.2 预编译族与地址布局（Precompiles & ABI）

```solidity
// SPDX-License-Identifier: BUSL-1.1
pragma solidity ^0.8.24;

library SikkaPrecompile {
  address constant POLICY = 0x0000000000000000000000000000000000001001;
  address constant ZK     = 0x0000000000000000000000000000000000001002;
  address constant BLS    = 0x0000000000000000000000000000000000001003;
  address constant PCD    = 0x0000000000000000000000000000000000001004;
  address constant TEE    = 0x0000000000000000000000000000000000001005;
}

interface ISikkaPolicy {
  function verify(
    bytes calldata policy,
    bytes calldata proof,
    bytes calldata publicSignals
  ) external view returns (bool ok, bytes32 policyHash, uint256 reasonId);
}
```

**EVM 调用示例**：

```solidity
(bool s, bytes memory r) = SikkaPrecompile.POLICY.staticcall(
  abi.encode(policyBlob, proofBlob, publicSignals)
);
require(s);
(bool ok, bytes32 policyHash, uint reasonId) = abi.decode(r,(bool,bytes32,uint));
require(ok && reasonId==0, "POLICY_DENY");
```

Yul 调用（极致性能）：

```assembly
assembly {
  let p := mload(0x40)
  if iszero(staticcall(gas(), 0x1001, p, calldatasize(), 0, 0x60)) { revert(0,0) }
}
```

## 4.3 公共信号与对象模型（Public Signals & Objects）

所有与合规/证明相关的对象遵循最小公开信号原则：

```json
{
  "asOf": 1719820800,
  "jurisdiction": "EU",
  "quota_label": "INV_Q1",
  "nav_mu": 1.02,
  "nav_ci": 0.03,
  "method": "DCF@v2"
}
```

公开信号用于判定与记录，链下明细通过 `ref_uri/hash` 关联。

## 4.4 双层一致性：mempool 预筛 → 执行复核

* **预筛（pre‑admission）**：节点入池时快速调用轻量路径 `ISikkaPolicy.verify`
* **复核（during‑execution）**：执行阶段调用完整路径（含证明/聚合），不一致立即回滚；差异标记为审计事件
* **失败模式**：

  * 预筛放行但复核拒绝 → 计入“误放率”，惩罚异常来源
  * 复核放行但跨域缺证 → Frozen / 只赎回模式

## 4.5 账户抽象与 Paymaster（AA/Paymaster）

```solidity
function execWithPolicy(
    bytes calldata callData,
    bytes calldata policyBlob,
    bytes calldata proofBlob,
    bytes calldata publicSignals
) external returns (bool) {
    require(Session.validate(msg.sender, callData), "AA_DENY");

    (bool ok,, uint reason) = ISikkaPolicy(SikkaPrecompile.POLICY)
        .verify(policyBlob, proofBlob, publicSignals);
    require(ok && reason==0, "POLICY_DENY");

    Paymaster.payIfSuccess(msg.sender, gasleft());

    (bool s,) = target.call(callData);
    require(s, "BUSINESS_FAIL");
    return true;
}
```

Paymaster 仅在验证成功后代付，避免试错 spam。

## 4.6 证明批量验证与 Gas 计量（Batch Verify & Metering）

```solidity
function verifyBatch(
    bytes[] calldata proofs,
    bytes calldata vk,
    bytes[] calldata signals
) external view returns (bool ok);
```

Gas 模型：`base + α·n + β·log n`，实际参数通过 `sikka-bench zk` 回归写入链上参数表。BLS 聚合签名接口返回聚合签名与参与者位图，方便审计。

## 4.7 热路径缓存与确定性（Hot Cache & Determinism）

* **验证缓存**：短期重复 policyHash + publicSignals 缓存（块内有效）
* **不可缓存项**：涉及 asOf/ttl 的校验永不缓存
* **确定性**：缓存仅作本地优化，不改变共识；缓存命中率、过期率上报运维指标

## 4.8 升级与影子验证器（Upgrade & Shadow Verifier）

* 影子实例后台与主实例并跑，比较 ALLOW/DENY 差异与验证延迟
* 达标阈值（差异率 < 10⁻⁶、P95 延迟 < 目标×1.1）后发起时间锁提案切换
* 切换附“证据包”（回放脚本 + 基准报告 + 兼容清单）

## 4.9 AI‑增强（预编译路由建议 / Predictive Hinting）

```solidity
(bool needZK, uint8 which, uint32 batch) = SikkaAIPredict.precheck(
  msg.sender, to, amount, abi.encode(block.number, recentPolicyHash)
);

if (needZK && which == 1) {
  (bool ok,,) = ISikkaPolicy(SikkaPrecompile.POLICY)
      .verify(policyBlob, proofBlob, publicSignals);
  require(ok);
}
```

AI 仅给出建议，不改变判定逻辑。

## 4.10 与资产/合规模块的耦合（Coupling Points）

* **SikkaAssetRegistry**：Live → Transfer/Exit 必须附有效 proofRef
* **SikkaPolicyVM**：只消费最小公开信号，不接触 PII
* **SikkaSettlementEngine**：读取 NAV/LTV 等公共信号做现金流计算

## 4.11 失败模式与 SRE 操作基线（SRE Playbook）

* 预编译异常：降级到影子验证器或 WASM 侧通道
* 证明过期/撤销：拒绝执行并冻结相关资产路径
* 批量失败：回退到单笔验证，记录批量参数与失败分布
* 观测指标：`policy_eval_latency{p95,p99}`, `zk_verify

# 5. 资产模型（RWA State Machine / Asset Ontology）

**Design goal**：将现实世界的权利与义务映射为可验证的链上对象，并以有限状态机（FSM）描述其生命周期。Sikka[^sikka] 通过标准化对象模型与事件语义，使机构可以“可编程地”管理发行、估值、票息、赎回与违约。

## 5.1 对象与关系（Objects & Relations）

- **AssetClass**：资产类别/发行计划（e.g., Bond, Invoice, REIT‑like）  
- **Tranche**：分层（Senior/Mezz/Junior），包含收益/风险优先级  
- **Lot**：具体可流通的发行批次（batch/ISIN‑like）  
- **Claim**：对现金流/担保/优先权的可转让权利  
- **Liability**：发行人的负债承诺与到期义务  

关系以 Merkle/哈希承诺绑定，可被审计回放（replayable provenance）。

## 5.2 生命周期（Lifecycle FSM）

**Registered → Onboarding → Live → Frozen → Defaulted → Redeemed**

- **Registered**：登记元数据 `metaHash` 与初始 PCD（KYB/仓单/保单）  
- **Onboarding**：估值与储备证明（PoR）达标，合规策略通过  
- **Live**：可转让/可质押；NAV 与指标定期更新  
- **Frozen**：检测到规则触发（制裁、司法命令、估值异常），仅允许赎回或监管迁移  
- **Defaulted**：违约流程启动，进入 SikkaSettlementEngine 排程  
- **Redeemed**：完成兑付，状态关闭并归档

## 5.3 合约接口（Solidity 摘要）

```solidity
interface ISikkaAssetRegistry {
    event Registered(bytes32 assetId, address issuer, bytes metaHash);
    event StatusChanged(bytes32 assetId, uint8 fromS, uint8 toS, bytes proofRef);
    event NAVUpdated(bytes32 assetId, uint256 nav, uint64 asOf);

    function register(AssetMeta calldata m, bytes calldata issuerPCD) external;
    function updateStatus(bytes32 assetId, uint8 newStatus, bytes calldata proof) external;
    function updateNAV(bytes32 assetId, uint256 nav, uint64 asOf, bytes calldata pcd) external;
    function nav(bytes32 assetId) external view returns (uint256);
}
````

## 5.4 现金流与优先级（Cashflow & Waterfall）

* **SikkaSettlementEngine** 根据 `Tranche.priority` 与到期结构（maturity ladder）进行现金流瀑布分配
* 支持留存收益（retention）、超额抵押（over‑collateralization）、流动性储备（liquidity buffer）
* 上链事件：`CashflowApplied(assetId, epoch, amounts[], proofRef)`，审计可复验

## 5.5 抵押与组合（Collateral & Composability）

* 任何 Claim 可抵押至 DeFi 协议（risk‑aware）
* Policy VM 输出的“信用笔记（credit notes）”作为风险权重
* `SikkaTrancheToken`（ERC‑20 + ERC‑1400/3643）表达可转让份额，转移时必须通过策略验证

## 5.6 数据一致性与审计（Data Consistency & Auditability）

* **不可逆承诺**：链上仅存哈希与公共信号，PII 留在链下，受审计密钥管理
* **回放语义**：任一时点的 NAV、PoR、估值与状态迁移可用 `proofRef + policyHash + asOf` 重建
* **异常处置**：若数据源冲突，SikkaAssetRegistry 进入冻结，等待 SikkaProofHub 多源对齐或治理介入

## 5.7 行业对象扩展（豪华地产 / 艺术品 / 稀有商品）

* **Luxury Real Estate**：AssetMeta 增补 `geo_hash, zoning, facade_grade, view_score, noise_index, renovation_year`

  * 估值 PCD 公开信号含 `asOf, mu, ci, comps_hash`
  * 政策可要求“高风险分区需更高样本覆盖率”
* **Fine Art**：新增 `artist_id, medium, period, exhibition_ids[], auction_refs[]`

  * 来源图谱以 Merkle 根承诺，真伪/风格一致性仅作为权重
* **Rare Goods**：`serial_no, batch, nfc_pubkey, custody_path[]`

  * 串货/复刻模型提供异常标签与相似度证据，提交 SikkaProofHub

```solidity
struct RealEstateMeta { bytes12 geoHash; uint16 buildYear; uint8 facade; uint8 view; }
struct ArtMeta { bytes20 artistId; uint16 year; bytes32 provRoot; }
struct RareMeta { bytes32 serial; bytes nfcPub; bytes32 custodyRoot; }
```

**Essence**：资产模型不仅关乎“如何表示”，更关乎“如何被证明”。每次状态变化与相应证明对象牢固绑定，形成可审计的数据血缘（data lineage）。



# 6. 合规引擎（Compliance VM / Policy Engine）

**组件**：SikkaPolicyVM（runtime）、SikkaPrecompilePolicy（EVM precompile）、SPDL（Sikka Policy DSL）
**目标**：最小披露实现“证明合规而非披露隐私（prove compliance without exposing PII）”

## 6.1 语义与编译（Semantics & Compilation）

* SPDL = 逻辑约束（Boolean/Arithmetic） + 时间窗 + 地理域 + 名单 + 额度
* 编译产物：`evm_bytecode`（轻量求值） + `zk_circuit` + `vk` + `policy_meta`
* 属性：确定性（determinism）、可回放（replayability）、版本化（versioned policies）

## 6.2 API 摘要与错误可解释（Interfaces & Explainability）

```solidity
interface ISikkaPolicyVM {
    event PolicyUpdated(bytes32 policyHash, uint64 effectiveHeight, string uri);
    event Evaluated(bytes32 txRef, bytes32 policyHash, bool allow, uint256 reasonId);

    function compile(bytes calldata spdl)
        external returns (bytes32 policyHash, bytes memory evmBytecode, bytes memory vk);

    function verify(bytes calldata policyBlob, bytes calldata proofBlob, bytes calldata publicSignals)
        external view returns (bool ok, bytes32 policyHash, uint256 reasonId);

    function allowed(address actor, address from, address to, uint256 amount, bytes calldata ctx)
        external view returns (bool ok, uint256 reasonId);
}
```

* `reasonId → ruleId → message(locale)`：前端可本地化失败解释与合规建议

## 6.3 Mempool 预筛 & 执行复核（Dual Consistency）

* **PreCheck**：仅使用公开标签与承诺进行 5ms 级速拒
* **On‑chain Re‑verify**：执行器调用 `SikkaPrecompilePolicy.verify` 做最终裁决
* **Replay**：`replay(tx, state, proofRef)` 保证审计可重放

## 6.4 安全工程（Security Engineering）

* **形式化**：模型检查关键不变式（不可跨辖区、黑名单强制）
* **升级安全**：双轨验证器 + 时间锁窗口（grace window）
* **抗绕过**：所有资产转移/赎回/抵押必须经统一入口调用，旁路调用直接拒绝

## 6.5 典型策略（Examples in SPDL）

```
POLICY v=2 name="INV-PRIMARY-EU"
R1: investor.has(VC.KYB) and not investor.in(SANCTIONS)
R2: asset.region in {EU, CH} implies require(proof.KYB)
R3: rolling_sum(amount, 30d) <= investor.quota(30d)
R4: not(to in {Mixers, SanctionedExchanges})
EVAL: allow if R1 & R2 & R3 & R4 else deny(reason)
```

**Outcome**：Sikka[^sikka] 让“合规是机器测试的属性（machine‑checked property）”，而非手册宣言。



# 7. 证明与预言机（Proof Hub & Attestation Bridge）

Sikka[^sikka] 将外部事实抽象为可验证、可替换、可问责的证明对象（PCD），经由统一的 SikkaProofHub 管线进入链上世界。所有影响资产状态机、合规判定、现金流瀑布与清结算的外部输入均通过该管线进行格式化、验证、聚合与生命周期管理。

## 7.1 数据模型（Data Model）

```solidity
struct PCD {
  uint8 kind;              // POR | VAL | VC | CUSTODY | INSURANCE | TEE | OTHER
  bytes payload;           // 承诺（commitment）或脱敏明文片段
  bytes public_signals;    // 公开信号：asOf, currency, sample_n, LTV, SLA_id
  bytes proof;             // ZK 证明 / t-of-n BLS 签名 / TEE quote
  struct meta {
    bytes32 source_id;     // Attester DID/hash
    uint64 issued_at;      // 发行时间戳
    uint32 ttl;            // 有效期（秒）
    bytes32 policy_hash;   // 策略快照
    string ref_uri;        // 链下审计材料引用（可选）
  }
}
```

* **kind**：用于内部路由至不同验证器
* **payload**：承诺（Merkle/Poseidon root）避免大明文上链
* **public_signals**：字段集合由各证明家族定义，兼容跨链/多语言运行时
* **meta**：提供可问责与回放所需背景信息

## 7.2 协议流程（Lifecycle & Protocol）

1. **Attester 注册**：外部主体注册 DID 文档与质押，领取可撤销证书
2. **证明提交（Submit）**：生成 PCD 并提交至 `SikkaProofHub.submit()`
3. **类型化验证（Verify）**：调用对应预编译 `ZK/BLS/PCD/TEE`
4. **多源聚合（Aggregate）**：同一资产/窗口的多源证明聚合生成单一 proofRef
5. **发布（Publish）**：验证成功触发 `ProofAccepted(assetId, kind, proofRef, asOf)`
6. **消费（Consume）**：SikkaPolicyVM 与业务合约只消费 `proofRef + public_signals`
7. **更新与撤销（Rotate/Expire/Revoke）**：PCD 到期/撤销/冲突触发 ProofRevoked，相关资产进入 Frozen 或降级模式

# 7.3 证明家族（Proof Families）

- **Proof of Reserves（PoR）｜储备证明**  
  银行对账单 → TEE 抽样（含 quote） → 生成样本一致性与区间估计的 ZK 证明 → 提交承诺与公共信号（余额区间、样本量、误差界）

- **Valuation｜估值/定价**  
  多家评估机构对 NAV/LTV/波动率等指标提供签章，使用 BLS t‑of‑n 聚合  
  - 公共信号：`asOf、currency、NAV、LTV、vol、method_id（DCF/市场对比/收益法）`

- **Compliance VC｜合规凭证**  
  DID/VC + ZK 选择性披露  
  - 公共信号：最小标签，如 `jurisdiction=EU、qualified_investor=true`

- **Custody/Insurance｜托管/保险**  
  仓单/保单哈希承诺，续期与变更以增量方式上链  
  - 失效时触发冻结路径

- **TEE Reports｜可信执行环境报告**  
  密封竞价、批量清结算、隐私会计  
  - 远程证明（quote）经 `SikkaPrecompileTEE` 验证

## 7.4 聚合与权重（Aggregation & Weighting）

- **BLS t‑of‑n** 聚合多家签章为单一签名  
- **递归 ZK** 将多个证明折叠为 succinct proof  
- **权重分配**：基于 SLA、冲突率、回撤率、地理多样性与相关性，函数上链公开计算

## 7.5 冲突与仲裁（Conflict & Arbitration）

- 多源公共信号显著偏差（>3σ）触发冲突事件  
- 未达法定阈值时进入 Frozen 或 redemption‑only 模式  
- 治理仲裁需附“证据包”（数据源说明、交叉验证、审计报告哈希）

## 7.6 失败模式（Failure Modes）与 SRE 守则

- 伪证 → 减计/撤销/冷却  
- 延迟 → 扣罚与降级  
- 缺失 → Frozen  
- 跨域消息超时 → 回滚  
- `pcd_cache` 异常 → 全量重建 + 事务切换

## 7.7 审计与可观察性（Auditability & Observability）

- **指标**：`proof_accept_latency, source_diversity, revocation_rate, por_coverage, valuation_spread`  
- **事件**：所有 accept/revoke/rotate 带 traceID、policyHash 与 assetId  
- **回放**：`replay(assetId, asOf, proofRef)` 供全节点离线复验

## 7.8 模块耦合点（Interplay）

- Policy VM 仅消费 `proofRef + public_signals`  
- AssetRegistry 的状态迁移强制关联对应 kind 的有效 PCD  
- SettlementEngine 在瀑布计算时读取 NAV/LTV 等公共信号与时点

## 7.9 行业特定 Attester（Appraisal / Provenance / Anti‑Counterfeit）

- **地产估值 Attester**：评估机构或合规 AI 估值服务，签发 NAV 区间与样本覆盖度  
- **艺术鉴定 Attester**：美术馆/拍卖行/鉴定机构，将风格一致性与来源证据合并为签章  
- **反假团队**：品牌/第三方溯源机构，结合 NFC/链下稽核提供真伪与串货证明  

```solidity
PCD.kind = VAL | CUSTODY | OTHER
public_signals = { asOf, mu, ci, coverage, style_score, path_hash }
````

**小结**：SikkaProofHub 用统一数据模型与类型化验证，将线下背书压缩为可被任意节点毫秒级复放的证明对象，确保 RWA 上链的可信与可追责。



# 8. 隐私与密钥（Privacy & Keys / ZK‑KYC, AA, MPC）

RWA 的关键矛盾：合规需要审计轨迹，隐私要求最小披露。Sikka[^sikka] 处理方式：

* ZK 证明 → 合规而非披露隐私
* 账户抽象（AA）+ 门限密钥（MPC/DKG）兼顾企业运维性与密钥安全
* 选择性审计 → 受控监管协作

## 8.1 身份与凭证（Identity & Verifiable Credentials）

* 使用 W3C DID/VC 表达主体属性（jurisdiction、qualification、age、KYB/KYC 完成度）
* 默认不可链接匿名凭证，必要时引入可控链接标签
* 凭证到期需在 ttl 内刷新，否则判定为 stale

## 8.2 账户抽象（Account Abstraction, AA）

* 会话密钥（scope/额度/窗口受限）+ 限权签名
* 企业可由 paymaster 代付 Gas
* 支持“提交→审批→上链”的多签/门限流程，满足企业内控与财资系统集成

## 8.3 MPC/DKG 与密钥生命周期（Key Lifecycle）

* 验证者/Attester/发行方以 t‑of‑n 协议生成密钥片
* 新公钥承诺上链后，旧密钥进入冷却期，仅可执行撤回与移交
* 审计密钥由合规方 escrow，解密请求需程序化工单提交并上链留痕
* 要求 HSM/隔离环境并对访问日志做哈希链存证

## 8.4 ZK‑KYC/KYB 与最小公开信号

* 电路仅证明“属性满足阈值/集合”，非具体数值/明细
* 公共信号仅含 `policyHash、jurisdiction code、qualified=true/false、quota_label、time_window`
* 滚动额度以承诺表示，链上仅见 passed 与“剩余额度标签”
* 拒绝原因以 `reasonId→ruleId` 映射解释，避免额外敏感信息泄露

## 8.5 选择性审计（Selective Audit）

* 监管/法院可指定 `txHash/assetId/timeWindow/scope` 进行一次性解密
* 时间窗外的数据不可访问
* 解密请求、授权与响应全链路上链留痕，可回放验证合规性

## 8.6 隐私交易与 TEE（Privacy Tx & TEEs）

* 高敏感交易采用 commit‑reveal 或私有 mempool
* 批量清算或密封竞价通过 TEE 执行，输出远程证明（quote）
* ZK 提供数学完备的隐私与可验证性，TEE 提供低延迟与算力，二者协同满足企业级性能

## 8.7 落地建议（Operational Baselines）

* 密钥分层（主/会话/机器人）、凭证轮换、最小披露
* 策略标签前置，所有审计行为可回放

**小结**：ZK‑KYC/KYB、AA、MPC/DKG 与选择性审计组合实现“企业级、可运营且可证明合规的隐私保护”，PII 永不上链但监管可验证。



# 9. 经济模型（Tokenomics & Risk Engineering）

Sikka[^sikka] 经济系统以“安全与合规优先”为核心，围绕 Validators、Attesters/Oracles、Originators、Market Makers/Custodians 与 Investors 构建可持续的费用与激励闭环。核心原则：策略在先、参数随后；证据优先、可回放验证。

## 9.1 费用路径（Fee Flows）

* 基础 Gas 覆盖执行与状态写入
* 合规必经路径（Policy/ZK/PCD 预编译）按实际核销量执行“成功返利、失败不返”
* 证明验证费按 ZK/BLS/TEE 类型与复杂度计费，流向“验证者池/验证器维护池”
* 跨域消息轻客户端验证与目的链执行费由发起侧锁定，超时回滚返还剩余费用

## 9.2 验证者收入（Validator Revenues）

* 出块奖励（基础 + 绩效系数）
* 手续费分成（按 stake 与贡献加权）
* “合规守护奖励”：举报违规证据包经仲裁确认，从惩罚池划拨

## 9.3 证明提供方（Attester/Oracle）

* 各证明族分开质押并领证
* SLA 报酬按频率、覆盖率与可用性
* 伪证/延迟/缺失触发减计与冷却
* 可选“数据缺陷保险”覆盖量化损失

## 9.4 发行方与资产侧（Originators & Asset‑side）

* 登记押金与注册费覆盖审计与上链成本
* 估值与 PoR 更新按期收取运维费
* 赎回/提前赎回费依据期限错配采用阶梯曲线
* 违约进入 SikkaSettlementEngine，处置费率与拍卖成本按链上参数执行

## 9.5 风险参数（Risk Parameters）

* 期限错配：排队 + 动态费率 + 流动性缓冲池控制
* 估值延迟：`asOf` 过期阈值，冻结新转移与影子估值降低偏差
* PoR 频率/覆盖率（≥95%、误差≤ε）缺失时按主体分摊罚没

## 9.6 审查与绕过惩罚（Censorship & Bypass Slashing）

* 选择性审查证据经仲裁确认后减计
* 绕过 SikkaPolicyVM 尝试直接拒绝并记录
* 重复者列入黑名单，有效举报者分成惩罚金

## 9.7 治理财政（Protocol Treasury）

* 来源：手续费、罚没、回滚剩余、拍卖溢价
* 用途：审计、赏金、数据源资助、SDK/工具、生态基金
* 金库存取以证据包提案与执行

**小结**：Sikka[^sikka] 将合规成本内生化、失责成本量化，用可重放证据把激励—惩罚与系统安全紧耦合。

# 10. 跨链与结算（Interoperability / Light‑Client Bridges）

本章给出 Sikka[^sikka] 的跨域互操作与结算设计：轻客户端优先（Light‑Client First）、语义携带（policyHash + proofRef）、一次验证（One‑Shot Verify）与原子结算（Atomic Settlement）。面向 RWA，跨链不仅是“把消息送过去”，更要让目标域在本地复核合规与来源，并持续保持来源/权属/估值的语义一致性。本章包含消息结构、轻客户端实现、策略域映射 Φ、跨域赎回与回滚、安全模型、性能基准、AI 增强与行业案例（豪华地产/艺术品/稀有商品）。

## 10.1 设计要点（Design Tenets）

- **轻客户端优先**：目标链维护源链的简化客户端（区块头、验证者集合、签名规则），拒绝中心化多签桥  
- **语义携带**：跨域消息携带 `policy_hash + proof_ref + public_signals`，目标链本地完成合规判定  
- **一次验证**：轻客户端验真 + Policy 预编译合规 → 原子提交  
- **可回放审计**：所有跨域事件带 traceID、区块头哈希与模型指纹（若有 AI 评分），便于重演

## 10.2 跨域消息结构（Msg Schema）

```solidity
struct BridgeMsg {
  u32   src_chain_id;
  u32   dst_chain_id;
  bytes payload;            // 业务数据（转移/赎回/托管变更/估值同步等）
  bytes32 policy_hash;      // 源策略快照
  bytes  public_signals;    // 最小公开信号（asOf、NAV、style_score、prov_root 等）
  bytes32 proof_ref;        // 证明引用（ZK/BLS/TEE/PCD 聚合）
  u64    timeout;           // 超时回滚窗口（区块/秒）
  u64    nonce;             // 防重放
}
````

## 10.3 目标链验证（One‑Shot Verify on Destination）

在目标链合约 `SikkaBridgeDst` 内执行：

```solidity
function recv(BridgeMsg calldata m) external returns (bool) {
  // 1) 轻客户端：验证 m 对应的源链区块头及默克尔证明
  require(LightClient.verifyHeader(m), "LC_FAIL");

  // 2) 合规复核：基于策略与公开信号
  (bool ok,, uint reason) = ISikkaPolicy(SikkaPrecompile.POLICY)
    .verify(getPolicy(m.policy_hash), loadProof(m.proof_ref), m.public_signals);
  require(ok && reason == 0, "POLICY_DENY");

  // 3) 应用逻辑：资产映射 mint/锁仓释放/NAV 更新/托管变更
  _apply(m.payload);
  emit MsgSettled(m.src_chain_id, m.proof_ref, keccak256(m.payload));
  return true;
}
```

## 10.4 轻客户端实现（Light Client）

* **BFT‑PoS**：维护 ValidatorSet 与聚合签名（BLS）
* **更新频率**：按 epoch 同步 validator 集并校验签名门限
* **DA 证明（可选）**：对外部 DA（如 Celestia/EigenDA）可校验承诺根
* **安全落点**：若 LC 落后或不一致，自动将对应通道标记为 Frozen，仅允许赎回路径

## 10.5 策略域映射 Φ（Policy Domain Mapping）

* 不可放松强约束：KYC/KYB、Sanctions 必须保持同等强度或更严格
* 参数化差异：额度/时间窗可在目标域更严格，但不能更宽松
* 验证：建立“双端策略库”，用差分测试 + 影子回放验证 ALLOW/DENY 近似等价

## 10.6 跨域赎回与回滚（Redemption & Timeout）

* **赎回**：持有人在目标链发起赎回请求，需带上最新 PoR/NAV 的 `proof_ref`
* **回滚**：若 timeout 内未完成结算，消息可在源链撤回，资金落回源域安全落点
* **重放保护**：`nonce + 窗口高度` 限制重复执行

## 10.7 安全模型与失败模式（Security & Failure Modes）

* **LC 失步**：冻结通道，强制重新同步并出具差异证据
* **证明过期/撤销**：若 asOf/ttl 过期或源域撤销，目标域拒绝执行
* **策略不兼容**：Φ 失败 → 拒绝迁移或触发治理扩展映射
* **拥塞**：队列排队 + 费率曲线，优先级：赎回/合规模块升级 > 常规转移
* **审查**：对 builder/proposer 的“选择性拒打包”进行异常检测并出具证据包

## 10.8 性能基准（Benchmarking）

* **指标**：`bridge_rtt, lc_verify_latency, policy_eval_latency, settlement_finality, replay_success_rate`
* **脚本**：`sikka-bench bridge` 生成端到端回路并导出 jsonl + summary.json
* **报告**：向量 PDF 曲线 + 配置指纹（CPU/内存/OS/LC版本/电路版本）

## 10.9 AI × RWA：跨域来源与估值的语义保持（Provenance / Valuation Semantics）

### 豪华地产

* 源域 AI 估值与风险标签折叠为 VAL‑PCD（公开：mu, ci, asOf）与 CUSTODY‑PCD（开发商/托管方路径）
* 跨域转移到 `Sikka‑Dst` 时，消息携带 `policy_hash + proof_ref + public_signals`
* 目标域本地复核后，才允许映射资产的 mint/lock

### 艺术品

* 源域构建 `prov_root`（来源图谱哈希）与 `style_score`（风格一致性），由鉴定方签章为 PROV‑PCD/VAL‑PCD
* 目标域复核 `prov_root` 与 `style_score` 是否达到本地阈值（Φ_prov），否则进入 Frozen

### 稀有商品

* 源域结合 `serial_no/NFC` 与“同图多挂/串货”模型生成异常标签，签章为 ANTI‑COUNTERFEIT‑PCD
* 目标域若发现 serial 已映射或 `custody_root` 不一致，拒绝并通报源域

> AI 结论仅作为 PCD 的辅因子进入跨域消息，不直接改变状态；最终裁决由策略与证明完成

## 10.10 开发者接口与示例（Dev APIs & Examples）

### 发送端（Src）

```solidity
contract SikkaBridgeSrc {
  function send(
      bytes calldata payload, 
      bytes32 policyHash,
      bytes calldata publicSignals, 
      bytes32 proofRef,
      uint64 timeout
  ) external returns (bytes32 msgId) {
    // 1) 最小信号与证明检查（轻量路径）
    (bool ok,,) = ISikkaPolicy(SikkaPrecompile.POLICY)
      .verify(getPolicy(policyHash), loadProof(proofRef), publicSignals);
    require(ok, "POLICY_FAIL");

    // 2) 序列化与提交 LC outbox
    msgId = _commitOutbox(payload, policyHash, publicSignals, proofRef, timeout);
    emit MsgSent(msgId, policyHash, proofRef);
  }
}
```

### 消息语义测试（Foundry）

```solidity
function test_CrossDomain_Redeem() public {
  BridgeMsg memory m = mkRedeemMsg(assetId, amt, policyHash, proofRef, signals);
  vm.prank(dstRelayer);
  bool ok = SikkaBridgeDst(recv).recv(m);
  assertTrue(ok);
  assertEq(Asset(dst).balanceOf(user), amt);
}
```

## 10.11 AI‑增强：拥塞预测与审查证据包（Congestion & Censorship）

* **拥塞预测**：给 timeout/priority 建议（建议≠裁决）

```python
eta = queue_eta(dst_chain, backlog, recent_rate)
set_timeout = clamp(int(eta*1.5), min_t, max_t)
```

* **审查检测**：识别 builder/proposer 的“选择性打包/丢包”迹象，并导出证据包

```python
from sklearn.ensemble import IsolationForest
X = load_bridge_stats()  # 来源链头差、等待时间、失败比率等
model = IsolationForest(contamination=0.02).fit(X)
flags = model.decision_function(X) < -0.2
export_evidence(items[flags], model_hash="iforest-bridge-0.2")

```

> 品牌原则：Trust by Design。AI 结果必须配套模型卡与日志；链上仅记录指纹与阈值，不直接改变状态

## 10.12 结算一致性与现金流（Settlement Consistency）

- **双域证明**：赎回必须在两域都可重放（PoR/NAV 证明在目标域复核）  
- **现金流瀑布**：`SikkaSettlementEngine` 在目标域读取 NAV/LTV/coverage 等信号，执行 waterfall  
- **极端情形**：阈值失效/冲突 → Frozen/Redemption‑Only，直至新的有效 PCD

## 10.13 观测与运维（Observability & SRE）

- **指标**：`bridge_rtt, dst_policy_denyrate, lc_desync, frozen_duration, redeem_success`  
- **事件**：`MsgSent/MsgSettled/MsgRolledBack/PolicyMismatch`  
- **回放**：`replay(msgId)` 可在任意节点重演验证与合规判断

**小结（Summary）**：  
Sikka 的跨域与结算，以“轻客户端 + 语义携带 + 一次验证”为主线，把 AI 对现实对象的判断压缩为可验证的 PCD，再由策略在目标域本地裁决。对于豪华地产、艺术品与稀有商品，不仅迁移所有权映射，还携带来源与估值的语义，使跨域后的资产依然可信。

# 11. 安全工程（Secure SDLC / Formal Methods × Fuzzing）

本章给出 Sikka[^sikka] 的端到端安全工程：从威胁建模到形式化思维、静态分析与模糊、运行时防御、供应链与可复产构建、事故响应与披露、以及与 AI 的受控集成。目标是让每一条“安全断言”都能以证据包复演：模型、脚本、输入样本、环境指纹，对应可机验的结论。

## 11.1 攻击面与威胁建模（Threat Modeling）

- **外部事实造假**：估值、PoR、来源图谱、TEE 报告被伪造或抽样失真  
- **合规绕过**：绕开 `SikkaPolicyVM` 直接转移，跨域消息缺失 `policyHash` 或 `proofRef`  
- **审查与 MEV 偏置**：mempool 层选择性拒打包、前置或延迟合规交易  
- **密钥与门限**：验证者、Attester、审计密钥泄露；门限协议被降维打击  
- **跨域一致性**：轻客户端失步、消息重放、目标域放松策略域映射 Φ  
- **执行与资源**：Gas 计量规避、批验证退化、DoS 与资源耗尽  
- **供应链**：第三方库投毒、构建环境不可复产、SRS 或电路参数污染  
- **AI 相关**：模型漂移、数据投毒、解释不足导致过度信任

> 产出物：在 STRIDE/ELE 框架下的威胁表，每一项对应预防、检测、响应的控制项，以及可下载的证据链接

## 11.2 不变式与安全目标（Invariants & Goals）

1. **合规守门**：任何资产状态迁移必须经 `SikkaPolicyVM` 判定 ALLOW  
2. **证据绑定**：状态迁移必须绑定有效 `proofRef`，且 `publicSignals.asOf` 未过期  
3. **现金流恒等**：赎回与清算在费用与优先级规则下保持资产负债恒等式  
4. **冻结最小化**：紧急冻结仅作用于目标资产，不影响其他资产与全局进程  
5. **跨域单调**：跨域迁移不得放松强约束；Φ 为保守映射  
6. **审计可回放**：任意 `txHash` 与 `traceID` 在相同参数下可重演到相同判定  

> 这些不变式会被下游的属性测试、模糊与系统回放持续校验

## 11.3 静态与符号执行（Static & Symbolic）

- **Slither/Surya**：生成依赖图，检查重入、授权与不可达路径  
- **Foundry（Property/Invariants）**：对 `SikkaAssetRegistry`、`SikkaSettlementEngine`、`SikkaPolicyVM` 编写属性测试  
- **Manticore / hevm**：路径约束与符号执行，覆盖授权边界与金额上下界  

示例（Foundry 属性测试）：

```solidity
contract Invariants is Test {
  SikkaAssetRegistry R;

  function invariant_NoBypassPolicy() public {
    (bool ok,,) = R.lastPolicyCheck();
    assertTrue(ok, "BYPASS_POLICY");
  }

  function invariant_Conservation() public {
    assertEq(R.totalAssets(), R.totalLiabilities()+R.fees());
  }
}
````

## 11.4 模糊测试与输入生成（Fuzzing & Generation）

* **Echidna/Medusa**：策略组合、公开信号边界、批量大小分布的随机与引导式模糊
* **KLEE/LibFuzzer**：覆盖跨域消息解析、`nonce`、`timeout` 与排序器
* **受控 AI 辅助**：使用 LLM 生成“贴边界”输入作为种子，样本与提示词均归档

示例（KLEE，解析跨域消息）：

```c
struct BridgeMsg {
  unsigned s; unsigned d;
  unsigned long long t; unsigned long long n;
  unsigned char payload[256];
};

int parse(struct BridgeMsg* m){ /* ... */ return 0; }

int main(){
  struct BridgeMsg m;
  klee_make_symbolic(&m, sizeof(m), "m");
  klee_assume(m.t > 0); klee_assume(m.s != m.d);
  return parse(&m);
}
```

示例（Echidna 断言）：

```solidity
contract PolicyNoBypass is EchidnaTest {
  function echidna_policy_gate() public returns (bool) {
    return lastPolicyResult == true; // 任一状态迁移前都需 ALLOW
  }
}
```

## 11.5 运行时防御（Runtime Protections）

* **双层一致性**：mempool 预筛（轻量路径）与执行复核（完整路径）
* **失败分级**：`DENY(reasonId)`、`Frozen(asset)`、`Degraded(mode)`
* **速率与配额**：对高风险标签启用节流
* **私有内存池**：受控通道降低审查与 MEV 风险
* **TEE × ZK**：批量清算或密封竞价使用 TEE 输出 quote，再由 ProofHub 验证

## 11.6 供应链安全与可复产（Supply Chain & Reproducible Builds）

* **SBOM**：所有二进制与容器附 `sbom.spdx.json`
* **SLSA ≥3**：构建流水线签名与证明
* **电路与 SRS 仪式**：多方贡献与可验证参数生成记录
* **可复产构建**：固定编译器与链接器，Docker 多阶段，使用 `SOURCE_DATE_EPOCH`

示例（SBOM 摘要）：

```json
{"name":"sikka-node","version":"1.2.0","deps":[{"pkg":"go-ethereum","ver":"1.13"},{"pkg":"bellman","ver":"0.10"}]}
```

示例（Makefile 可复产）：

```makefile
build:
    docker build --build-arg SOURCE_DATE_EPOCH=$(EPOCH) -t sikka/node:$(VER) .
    docker run --rm sikka/node:$(VER) sh -c 'sha256sum /bin/sikka' > checksums.txt
```

## 11.7 访问控制与密钥生命周期（Access Control & Key Lifecycle）

* **多域密钥**：验证者、Attester、审计密钥分域存放
* **门限与轮换**：t-of-n DKG，冷却期内旧密钥仅可撤回
* **审计密钥 escrow**：法院或监管授权下一次性解密，动作上链留痕
* **HSM/TEE 要求**：高权限操作在 HSM 或 TEE 中执行并生成可验证报告

## 11.8 事故响应（Incident Response, IR）

目标：在不破坏全局可用性的前提下，最小化影响面并可审计恢复

IR 手册（Playbook）：

1. **检测**：规则与异常检测触发告警（Prometheus/Alertmanager）
2. **评估**：影子验证器快速复演，判定策略或电路问题
3. **处置**：

   * 合规问题：`Frozen(asset)` 并发布影响评估，提交修复提案
   * 供应链或二进制问题：快速回滚上一工件（有签名）
   * 跨域不一致：冻结通道，启动重同步与差异对账
4. **恢复**：灰度发布修复版本，满足 KPI 门槛后全量
5. **复盘**：公开技术报告（去敏）与时间线，更新测试与基线

SRE 告警指标：`policy_denyrate`、`zk_verify_latency p95/p99`、`bridge_lc_desync`、`frozen_assets`、`por_stale_ratio`

## 11.9 漏洞赏金与披露（Bounty & Disclosure）

* **分级奖励**：按影响域（资产、跨域、共识）、可复现性与可利用性分级
* **披露窗口**：受控披露与修复窗口，如 21/45/90 天梯度
* **公开存档**：修复后发布技术总结与复现实验脚本，进入知识库

## 11.10 AI × Security（受控集成）

* **位置**：AI 用于生成测试数据、识别异常、参数寻优，不参与最终裁决
* **证据化**：模型卡、指纹与阈值入库或上链，推理结果带 traceID
* **防投毒**：数据来源白名单、差分隐私与回溯；训练与推理分离环境
* **品牌原则**：Trust by Design，不让黑箱建议直接改状态

## 11.11 证据包格式（Evidence Pack）

```yaml
kind: incident|benchmark|audit
inputs:
  datasets: [s3://..., ipfs://...]
  commit: git:abcd1234
  params: {batch:128, curve:plonk, lc:hotstuff}
results:
  metrics: {p95:1.8, p99:2.3, deny_rate:0.002}
artifacts:
  - checksums.txt
  - modelcard.json
  - replay.script
signatures:
  - ed25519:deadbeef...
```

**小结**：
Sikka 的安全工程以不变式、形式化思维、测试与模糊、运行时防御、供应链与可复产、IR 与披露构成闭环，每一步都能产出可复演的证据包，把“安全”落为可被任何节点在任何时间复查的事实。


# 12. 合规与法务接口（Legal Interface）

本章聚焦 Sikka[^sikka] 将“现实世界的法律语义”映射为“链上可验证对象”的方法论与工具链。目标是在跨辖区、跨资产门类（豪华地产、艺术品、稀有商品、大宗物流）中，确保权利义务、来源（provenance）、估值、托管与披露等义务可机读、可机验、可复演，从而提升执行力与可审计性。

## 12.1 法律语义到链上语义（Mapping）

* **权利/义务（Rights/Liabilities）** → `Claim/Liability` 对象：以 `SikkaClaim`/`SikkaLiability` 合约接口登记，并与资产标识 `assetId` 绑定
* **合同/仓单/保单/评估报告** → 承诺（Commitment）+ 时间戳：链上仅存 Merkle 根与文件摘要（SHA‑256），全文存在经备案存储域（加密）
* **条件与排他性条款** → 策略（SPDL）+ 证明（PCD）：如“仅合格投资者、30 天滚动额度≤X、不得转入制裁清单”
* **司法/仲裁可执行性** → 证据链（evidence chain）：签署、背书、验证、撤销形成事件日志与链下材料可追索引用

## 12.2 合同与证据对象模型（Objects）

```solidity
interface ISikkaClaim {
  event ClaimCreated(bytes32 claimId, bytes32 assetId, bytes32 commitment, uint64 asOf);
  event ClaimSettled(bytes32 claimId, bytes32 proofRef);

  function create(bytes32 assetId, bytes32 commitment, uint64 asOf) external returns (bytes32);
  function settle(bytes32 claimId, bytes32 proofRef) external;
}
```

证据记录（链下登记，链上以 hash/URI 引用）：

```json
{
  "doc_type": "APPRAISAL|POLICY|BILL_OF_LADING|INSURANCE",
  "sha256": "b7e...",
  "uri": "ipfs://.../enc",
  "signers": ["did:sikka:attester:..."],
  "asOf": 1731388800,
  "jurisdiction": "AE|EU|US",
  "notary": "X.509/ED25519",
  "timestamp": "RFC3339"
}
```

## 12.3 合规策略与证明（Policy × Proof）

* **SPDL 策略**：从自然语言条款编译而来，附版本号与 `policyHash`，跨域时通过 Φ 映射复核
* **证明（PCD 家族）**：VAL（估值）、POR（储备）、CUSTODY（托管）、PROV（来源图谱）、ANTI‑COUNTERFEIT（反假）、TEE（远程证明）
* **最小公开信号**：合规引擎仅消费必要字段，如 `asOf/NAV_mu/NAV_ci/style_score/prov_root/coverage`

示例策略：

```
POLICY v=5 name="PRIMARY-SALE-REAL-ESTATE"
R1: buyer.has(VC.KYC) and buyer.jurisdiction in {AE,EU,SG}
R2: rolling_sum(amount, 30d) <= 1_000_000 EUR
R3: not(to in {Sanctions})
R4: asset.kind == REAL_ESTATE and asset.geo in AllowedZones
R5: exists(PCD.VAL) and VAL.ci <= 0.05 and VAL.asOf >= now-7d
```

## 12.4 品牌理念与 AI 合规（Brand × Responsible AI）

* **Trust by Design**：AI 只提供建议/评分，不得直接改变状态；所有推理产出附模型卡与指纹，链上记录其哈希与阈值
* **行业标准对齐**：

  * 豪华地产：按 IVS/RICS 评估规范表述估值公开信号
  * 艺术品：按 ICOM 与拍卖行实践表述来源与展览/拍卖引用
  * 稀有商品：按品牌/海关标准表述序列号、NFC 公钥与托管路径
* **可解释性**：拒绝原因以 `reasonId→ruleId→message(locale)` 结构化给出，并便于法务复核

## 12.5 监管接口与披露（Regulatory API & Disclosures）

* **程序化工单**：监管或法院以机器可读请求指定 `txHash/assetId/timeWindow/scope`
* **一次性解密**：审计密钥 escrow，解密动作上链留痕，仅对请求范围开放
* **持续披露**：高价值资产的 NAV/PoR 更新以 `ProofAccepted` 事件对外公示（不含 PII）

示例请求：

```http
POST /regulator/request
{ "assetId":"0x...", "scope":"NAV,PROV", "window":"2025-05-01/2025-06-01" }
```

## 12.6 争议处理与仲裁（Dispute & Arbitration）

* **冲突检测**：多源 `VAL/PROV/CUSTODY` 出现 >3σ 偏差触发 `ConflictRaised`
* **仲裁件**：要求提供证据包（数据源说明、交叉验证、审计报告摘要哈希）
* **执行路径**：裁决通过后由 `SikkaSettlementEngine` 或资产合约自动执行状态迁移
* **回放性**：第三方可调用 `replay(assetId, asOf, proofRef)` 重放验证序列以审核公正性

# 13. 参考文献与资料引用（References & Bibliography）

## 13.1 方法与引用说明（Notes on Sources）

- 本白皮书的术语、接口与安全工程做法参考下列学术论文、行业标准与开源规范，用于术语统一与实现比对，并不构成对任一机构或技术路线的背书。  
- 涉及 AI 的部分仅作受控辅助（human‑in‑the‑loop），其结论必须以可验证证明（PCD/ZK/TEE/BLS）与策略（SPDL）落地，方可进入合约裁决与状态迁移。  
- 由于跨辖区法规差异显著，所有合规示例均以“最小公开信号”示范，具体落地以当地法律法规与监管口径为准。  

## 13.2 基础密码学与证明（Cryptography & Proof Systems）

1. Boneh, D., Lynn, B., & Shacham, H. *Short Signatures from the Weil Pairing (BLS Signatures)*, 2001.  
2. Groth, J. *On the Size of Pairing-based Non-interactive Arguments*, 2016（Groth16）.  
3. Gabizon, Ariel; Williamson, Zachary; Ciobotaru, Oana. *PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive arguments of Knowledge*, 2019（PLONK）.  
4. Bootle et al. *Pointproofs: Aggregating Proofs for Efficient Verifiable Computation*, 2020.  
5. Ben-Sasson et al. *Scalable, Transparent, and Post-Quantum Secure Computational Integrity*（STARKs 概念论文）, 2018.  

## 13.3 共识、网络与执行（Consensus, PBS, Execution）

1. Yin, Maofan et al. *HotStuff: BFT Consensus in the Lens of Blockchain*, 2019.  
2. Buchman, Ethan. *Tendermint: Byzantine Fault Tolerance in the Age of Blockchains*, 2016.  
3. Flashbots Research. Proposer‑Builder Separation (PBS) & MEV‑Boost 技术文档与报告合集.  
4. Ethereum Foundation. *EIP‑4337: Account Abstraction via EntryPoint Contract*, 2021–2024.  
5. Buterin, Vitalik et al. *Ethereum Yellow Paper & EVM Semantics*（持续更新）.  

## 13.4 数据可用性与跨链（Data Availability & Interop）

1. Celestia. *Data Availability Sampling (DAS) Whitepaper*.  
2. EigenLayer / EigenDA 设计文档与安全分析.  
3. IBC / Light‑Client 桥梁的参考实现与形式化规范（Cosmos/IBC）.  

## 13.5 身份、隐私与合规（Identity, Privacy & Compliance）

1. W3C. *Decentralized Identifiers (DID) v1.0*；*Verifiable Credentials (VC) Data Model 2.0*.  
2. ERC‑1400 / ERC‑3643：Security Tokens / Permissioned Transfers 标准草案与实现.  
3. 欧盟与英国：IVS / RICS（International Valuation Standards / Royal Institution of Chartered Surveyors）估值准则.  
4. ICOM（International Council of Museums）艺术品馆藏/流转与出处（Provenance）最佳实践.  
5. 制裁清单：OFAC/EU/UN 公布的制裁与反洗钱（AML/CFT）参考名录（以哈希镜像方式校验）.  
6. ISO/IEC 27001/27701：信息安全与隐私信息管理体系（用于供应链与运维基线）.  

## 13.6 TEE、供应链与可复产（TEEs, Supply Chain & Reproducibility）

1. Intel SGX / AMD SEV / ARM CCA：远程证明（quote）与威胁模型白皮书.  
1. OpenSSF. *SLSA Framework（Supply‑chain Levels for Software Artifacts）*, v1.0+.  
2. SPDX. *Software Package Data Exchange (SPDX) 规范，SBOM 生成与验证*.  
3. Reproducible Builds Project：可复产构建方法与工具链文档.  