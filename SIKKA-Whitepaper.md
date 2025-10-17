# Sikka Whitepaper — Full English 1.0

**Objective:**  
Provide an engineering‑ and cryptography‑first blueprint for an enterprise‑grade public chain purpose‑built for Real‑World Assets (RWA), emphasizing verifiable compliance, commitment/preimage security, composability, and replayable audits.  
**Issuer:** Dubai Sikka Foundation.

## 0. Abstract

Sikka encodes regulatory/business requirements into a machine‑readable policy DSL (SPDL) and enforces them via ZK/PCD and precompiles (Policy/ZK/BLS/TEE). A two‑layer consistency model—mempool pre‑screening and in‑execution re‑verification—keeps state transitions deterministic and replayable. Every change includes an evidence pack (proofRef + minimal public signals) for audit/replay.  

**Targets:**  
- finality < 2s  
- batched ZK ≈<2ms/tx @ N=128  
- observability aligned to OpenTelemetry

### AI‑in‑the‑loop (Assistance, not Adjudication)

- LLMs draft policy candidates  
- Anomaly detection surfaces suspicious provenance/censorship  
- Bayesian optimization/simulation supports parameter replay  
- FL/DP harden fraud/limit models  

**Important:** AI outputs are never decisive—they must be notarized by attesters into PCD; model/version fingerprints and traceID appear in events; on‑chain adjudication is by policy + proofs.

### AI‑backed Verification Examples

- **Luxury Real Estate:** imagery + city data → valuation range + CI; notarized as `VAL‑PCD` (`asOf`, `mu`, `ci`, `comps_hash`)  
- **Fine Art:** texture/brush/pigment spectra + provenance graph → style consistency (auxiliary weight) → `VAL/PROV‑PCD` (`style_score`, `prov_root`)  
- **Rare Goods:** serial/NFC + market feeds → counterfeit/cross‑listing flags → `CUSTODY/ANTI‑COUNTERFEIT‑PCD`  
- **Commodities/Logistics:** remote sensing + AIS → warehousing/boarding checks → `POR/CUSTODY‑PCD`

### Minimal End‑to‑End Example

```solidity
score = art_model.predict({"macro":photo, "micro":raking, "spectrum":xrf})
prov_root = merkle_root(provenance_events)
public = {"asOf": ts, "style_score": float(score), "prov_root": prov_root}
pcd = attester.sign(kind="VAL", public_signals=public, payload=commit(artifact_hash))

(bool ok,, uint reason) = ISikkaPolicy(SikkaPrecompile.POLICY)
  .verify(policyBlob, proofBlob, abi.encode(public));

require(ok && reason==0, "POLICY_DENY");
````

# 1. Design Tenets

- **Verifiable Compliance.**  
  Rules → SPDL → bytecode + circuit; return reasonId → ruleId → message(locale) for explainable denial.

- **Minimal Trust Anchors.**  
  External institutions act as Attesters producing PCD with staking/cert revocation.

- **Modular × Precompiles.**  
  ZK/BLS/PCD/TEE/Policy exposed as pure precompiles for determinism & replay.

- **Security‑Aligned Incentives.**  
  Success‑rebates; evidence‑driven slashing for censorship/bypass; better compliance → lower costs.

- **Selective Audit Privacy.**  
  Minimal disclosure by default; one‑time authorized audits, fully logged.


# 2. System Overview / Architecture

**Design mantra:** composable compliance, auditable externalities, enterprise‑grade operability.

## 2.1 Layering & Responsibilities

- **L0 Identity & Keys.**  
  W3C DID/VC, DKG/MPC, audit‑key escrow; capability‑bound signatures & session keys.

- **L1 Consensus & Settlement.**  
  BFT‑PoS (HotStuff/Tendermint‑like) + BLS; finality < 2s; VRF proposers; slashable evidence.

- **L1.5 Compliance Plane.**  
  SikkaPolicyVM + SikkaPrecompilePolicy enforce SPDL at PreCheck and Re‑verify; produce ALLOW|DENY, reasonId, policyHash, proofRef.

- **L2 Execution.**  
  EVM primary; optional WASM partition for heavy verify & TEE IO; unified precompiles.

- **DA Layer.**  
  Pluggable Celestia/Eigen‑like via DACommitment.

- **Core Services.**  
  SikkaAssetRegistry, SikkaProofHub, SikkaSettlementEngine, SikkaAttestationBridge, SikkaOracleSet.

## 2.2 End‑to‑End Paths

- Onboarding → attester PCDs → ProofHub verify → Live  
- Transfer → PreCheck → Re‑verify → ProofReceipt  
- Redemption/Default → SikkaSettlementEngine waterfall + verifiable off‑chain actions

## 2.3 P2P & Mempool

Prioritized gossip for compliant tx; structure: tx_queue + proof_queue + pcd_cache; fast‑fail invalid/expired proofs; end‑to‑end traceID.

## 2.4 Precompiles / EVM Syscalls

```solidity
(bool ok, bytes32 policyHash, uint reasonId) = SikkaPrecompilePolicy.verify(policyBlob, proofBlob);
bool zkok = SikkaPrecompileZK.verify(vkBlob, proofBlob, pubSignals);
bytes memory agg = SikkaPrecompileBLS.aggregate(sigs, aggPk, msg);
(bool pcdOK, uint8 kind) = SikkaPrecompilePCD.verify(pcdBlob);
````

## 2.5 Observability & SLOs

* **SLOs:** finality < 2s; batched ZK < 2ms/tx@128; BLS < 1ms/sig; PreCheck P95 < 5ms
* **Metrics:** policy_eval_latency, zk_verify_latency, proof_cache_hit, pcd_source_entropy, censorship_reports
* **Tracing:** mempool.precheck, exec.verify, da.publish, receipt.emit

## 2.6 Repo Morphology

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
/contracts: 
  SikkaAssetRegistry.sol, 
  SikkaPolicyVM.sol, 
  SikkaProofHub.sol,
  SikkaSettlementEngine.sol, 
  SikkaTrancheToken.sol
```

## 2.7 Compliance‑First Dev UX

* SDK auto‑injects policyBlob & proofRef
* Explainability via reasonId → ruleId → message(locale)
* Devnet with fake PoR/VC + SPDL debugger

## 2.8 AI × RWA Verticals

Examples and minimal code for LRE/ART/RARE with minimal public signals; AI advisory only.

### # Luxury Real Estate — imagery/floorplan fused valuation (illustrative)

```python
imgs = load_images([fasade, aerial, floorplan])
feat = cnn.encode(imgs) + gnn.encode(poi_graph)
price_mu, price_ci = hedonic_head(feat)
pcd = make_pcd(kind="VAL", public={"asOf": ts, "mu": price_mu, "ci": price_ci})
submit_proof(pcd)
```

### # Fine Art — multimodal style/provenance fusion (illustrative)

```python
score = art_model.predict({"macro": photo, "micro": raking, "spectrum": xrf})
prov = build_provenance_graph(events)
weight = calibrate(score, prov.completeness)
pcd = attester.sign({"kind": "VAL", "style": style, "score": score})
```

### # Rare Goods — serial/NFC dedup + market price anomaly (illustrative)

```python
seen = dedup_by_serial(photo, serial, nfc)
px = price_model.predict(feature_from_listings(listings))
if seen.duplicated or px.zscore > 3:
    flag(assetId)
```


# 3. Consensus & P2P / PBS

## 3.1 Core

BFT‑PoS + BLS; finality < 2s; VRF proposers; PBS with a priority lane for policy‑clean bundles.

## 3.2 Mempool & PreCheck

SikkaPolicyVM.PreCheck(tx) using labels/commitments; drop unverifiable tx; priority: proofRef freshness → fee/gas → age.

## 3.3 Slashing & Evidence

Double‑sign/offline; selective censorship evidence; Evidence{kind, blockRange, txHashes[], witness}.

## 3.4 P2P Gossip & QoS

libp2p + GossipSub; quotas for policy‑clean channels; DoS controls (Bloom, rate‑limit, token bucket, IP shuffle).

## 3.5 Go‑like Outline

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

# 4. Execution VM / Multi‑Runtime

## 4.1 Runtime Stack

EVM primary; optional WASM for heavy batch verify/TEE IO; boundary is immutable inputs + short outputs; large payloads via commitments.

## 4.2 Precompiles & Addresses

```solidity
library SikkaPrecompile {
  address constant POLICY = 0x0000000000000000000000000000000000001001;
  address constant ZK     = 0x0000000000000000000000000000000000001002;
  address constant BLS    = 0x0000000000000000000000000000000000001003;
  address constant PCD    = 0x0000000000000000000000000000000000001004;
  address constant TEE    = 0x0000000000000000000000000000000000001005;
}

interface ISikkaPolicy {
  function verify(bytes calldata policy, bytes calldata proof, bytes calldata publicSignals)
    external view returns (bool ok, bytes32 policyHash, uint256 reasonId);
}
````

# 4. Execution VM / Multi‑Runtime

## 4.1 Runtime Stack

EVM primary; optional WASM for heavy batch verify/TEE IO; boundary is immutable inputs + short outputs; large payloads via commitments.

## 4.2 Precompiles & Addresses

```solidity
library SikkaPrecompile {
  address constant POLICY = 0x0000000000000000000000000000000000001001;
  address constant ZK     = 0x0000000000000000000000000000000000001002;
  address constant BLS    = 0x0000000000000000000000000000000000001003;
  address constant PCD    = 0x0000000000000000000000000000000000001004;
  address constant TEE    = 0x0000000000000000000000000000000000001005;
}

interface ISikkaPolicy {
  function verify(bytes calldata policy, bytes calldata proof, bytes calldata publicSignals)
    external view returns (bool ok, bytes32 policyHash, uint256 reasonId);
}
````

Use `staticcall` for determinism.

## 4.3 Minimal Public Signals

```json
{"asOf":1719820800,"jurisdiction":"EU","quota_label":"INV_Q1","nav_mu":1.02,"nav_ci":0.03,"method":"DCF@v2"}
```

## 4.4 Dual Consistency

Pre‑admission vs during‑execution; mismatches are audited; false‑admit tracked; bypass rejected and logged.

## 4.5 AA & Paymaster

Session keys/capability signatures; paymaster reimburses on success only. Example provided in code.

## 4.6 Batch Verify & Gas Model

base + α·n + β·log n; parameters from sikka-bench zk; BLS aggregation returns aggregate sig + bitmap.

## 4.7 Hot Cache & Determinism

Block‑local cache for identical `(policyHash, publicSignals)`; never cache `asOf`/ttl checks; export hit/miss.

## 4.8 Upgrades & Shadow Verifiers

Shadow run; diff thresholds; timelocked switch with evidence pack (replays + benchmarks + compat matrix).

## 4.9 AI Predictive Hinting (Advisory)

Hints routing/batch sizes; never changes verdicts.

## 4.10 Coupling Points

AssetRegistry (Live → Transfer/Exit requires proofRef), PolicyVM (consume signals only), SettlementEngine (read NAV/LTV signals).

## 4.11 SRE Playbook

Fallback to shadow/WASM; freeze on revoked/expired proofs; degrade batch → single; export `policy_eval_latency{p95,p99}`, `zk_verify_cpu%`, `deny_reason_hist`.


# 5. RWA State Machine / Asset Ontology

## 5.1 Objects & Relations

AssetClass, Tranche, Lot, Claim, Liability; relations bound by Merkle/commitments for audit replay.

## 5.2 Lifecycle

Registered → Onboarding → Live → Frozen → Defaulted → Redeemed with state definitions and transitions.

## 5.3 Solidity Interfaces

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
```

## 5.4 Cashflow Waterfall

Priority distribution with retention/OC/liquidity buffers; `CashflowApplied(...)` events ensure replayability.

## 5.5 Collateral & Composability

SikkaTrancheToken (ERC‑20 + ERC‑1400/3643) with policy‑gated transfers; risk‑aware DeFi collateralization.

## 5.6 Data Consistency & Auditability

On‑chain commitments + minimal signals; proofRef + policyHash + asOf enables deterministic replay; conflicts freeze and trigger re‑alignment.

## 5.7 Vertical Extensions

Structs for LRE/ART/RARE (geo_hash/zoning/facade/view/noise, artist/period/prov_root, serial/nfc/custody_path) and example snippets.


# 6. Compliance VM / Policy Engine

## 6.1 Semantics & Compilation

SPDL = logic + windows + geography + lists + quotas; compiled to `evm_bytecode` + `zk_circuit` + `vk` + `policy_meta`.

## 6.2 Interfaces & Explainability

`PolicyUpdated`, `Evaluated`; compile, verify, allowed APIs; reasonId → ruleId → message(locale) for client UX.

## 6.3 Dual Consistency

5ms PreCheck with labels/commitments; on‑chain verify before state transition; `replay(tx,state,proofRef)` for audits.

## 6.4 Security Engineering

Formal invariants; upgrade safety (shadow + timelock); bypass resistance with single policy gate.

## 6.5 SPDL Examples

```
POLICY v=2 name="INV-PRIMARY-EU"
R1: investor.has(VC.KYB) and not investor.in(SANCTIONS)
R2: asset.region in {EU, CH} implies require(proof.KYB)
R3: rolling_sum(amount, 30d) <= investor.quota(30d)
R4: not(to in {Mixers, SanctionedExchanges})
EVAL: allow if R1 & R2 & R3 & R4 else deny(reason)

# 7. Proof Hub & Attestation Bridge

## 7.1 Data Model

PCD{kind, payload(commitment), public_signals, proof(ZK/BLS/TEE), meta{source_id, issued_at, ttl, policy_hash, ref_uri}} — minimal public signals only.

## 7.2 Lifecycle & Protocol

Register → Submit → Type‑verify (ZK/BLS/PCD/TEE) → Aggregate → Publish (ProofAccepted) → Consume → Rotate/Expire/Revoke (ProofRevoked).

## 7.3 Proof Families

PoR, Valuation, Compliance VC, Custody/Insurance, TEE; signals include `asOf`, `currency`, `NAV`, `LTV`, `vol`, `method_id`, etc.

## 7.4 Aggregation & Weighting

BLS t‑of‑n, recursive ZK; weights by SLA/conflict rate/geodiversity/correlation.

## 7.5 Conflict & Arbitration

3σ deviations trigger `ConflictRaised`; enter Frozen / redemption‑only; governance requires evidence packs.

## 7.6 Failure Modes & SRE

Forgery/latency/missing → slashing/cooldown; cross‑domain timeouts → rollback; pcd_cache rebuild + transactional switchover.

## 7.7 Auditability & Observability

Metrics: `proof_accept_latency`, `source_diversity`, `revocation_rate`, `por_coverage`, `valuation_spread`; all events carry `traceID`/`policyHash`/`assetId`; `replay(assetId, asOf, proofRef)`.

## 7.8 Interplay

How PolicyVM/AssetRegistry/SettlementEngine consume proofs (signals only).

## 7.9 Vertical Attesters

Appraisal (LRE), Provenance (ART), Anti‑Counterfeit (RARE) roles and minimal signals (`mu`, `ci`, `coverage`, `style_score`, `path_hash`).  

```text
PCD.kind = VAL | CUSTODY | OTHER
public_signals = { asOf, mu, ci, coverage, style_score, path_hash }
````

---

# 8. Privacy & Keys (ZK‑KYC, AA, MPC)

The core tension for RWA is: compliance demands audit trails while privacy requires minimal disclosure. Sikka addresses this by proving compliance with zero‑knowledge instead of exposing PII, combining Account Abstraction (AA) and threshold cryptography (MPC/DKG) for enterprise operability and key safety, and enabling Selective Audit for regulator/court collaboration.

We detail identity & credentials, AA, MPC/DKG rotation, ZK‑KYC/KYB, selective audit, TEE‑assisted flows, and operational baselines.

## 8.1 Identity & Verifiable Credentials

Adopt W3C DID/VC to express subject attributes (jurisdiction, qualification, age, KYB/KYC completeness). Default to unlinkable anonymous credentials; introduce controlled linkability tags only under regulator/court authorization via audit keys. Credentials must refresh within `ttl`; otherwise the compliance engine labels them stale.

## 8.2 Account Abstraction (AA)

Use session keys (scoped/amount/time‑window limited) + capability‑bound signatures. Enterprises may rely on Paymasters for gas sponsorship. AA contracts support enterprise internal controls (submit → approve → on‑chain) with multisig/threshold paths to integrate treasury systems.

## 8.3 MPC/DKG & Key Lifecycle

Validators/Attesters/Issuers derive keys via t‑of‑n protocols. After a new pubkey commitment is on‑chain, the old key enters a cool‑down period and is only allowed for withdrawal/transfer. Audit keys are escrowed for regulators; all decrypt actions are filed as programmatic tickets and logged on‑chain. HSM/isolated environments are mandatory and access logs are chained via hashes.

## 8.4 ZK‑KYC/KYB & Minimal Public Signals

Circuits prove threshold/set membership rather than revealing concrete values. Public signals contain only `policyHash`, `jurisdiction_code`, `qualified=true/false`, `quota_label`, `time_window`. Rolling limits appear as commitments in circuits; on‑chain we only see passed and a residual quota tag. Explanations map `reasonId → ruleId` with localized messages to avoid leaking extra sensitive data.

## 8.5 Selective Audit

Regulators/courts submit machine‑readable requests pinpointing `txHash`/`assetId`/`timeWindow`/`scope`. One‑time decrypt grants only the requested scope; everything is logged for replay. Third parties can verify that audit actions obey policy and scope.

## 8.6 Privacy Transactions & TEEs

For highly sensitive flows, use commit‑reveal or private mempools. For batch settlement/sealed bids, execute in TEEs and expose a remote attestation quote. SikkaProofHub verifies the quote and hands minimal public signals to contracts. ZK offers mathematical privacy/verifiability; TEEs offer low latency/compute. The hybrid delivers enterprise‑grade performance.

## 8.7 Operational Baselines

Key tiering (master/session/bot), credential rotation, minimal disclosure, policy labels upfront, and replayable audit actions.

**Summary:** Privacy is preserved with ZK‑KYC/KYB + AA + MPC/DKG + Selective Audit, ensuring PII never goes on‑chain while regulators retain verifiable access.

---

# 9. Tokenomics & Risk Engineering

The economic system prioritizes security & compliance. It aligns incentives for Validators, Attesters/Oracles, Originators, Market Makers/Custodians, and Investors. Core principles: policy first, parameters second; evidence first, replayable verification.

## 9.1 Fee Flows

Base gas covers execution/state writes. Mandatory paths (Policy/ZK/PCD precompiles) follow success‑rebate, failure‑no‑rebate. Proof verification fees are metered by SikkaProofHub (ZK/BLS/TEE complexity) and distributed to validator/verifier pools. Cross‑domain messages lock destination verification/exec fees at source; timeouts rollback and refund the remainder.

## 9.2 Validator Revenues

Block rewards (base + performance), fee sharing (stake + contribution weighted), and compliance guardian rewards for confirmed censorship/bypass evidence (paid from penalty pools).

## 9.3 Attesters & Oracles

Stake per proof family and receive revocable certs. SLA payments reflect frequency/coverage/availability. Forgery/latency/missing trigger slashing and cool‑down. Optional data defect insurance can cover quantified losses.

## 9.4 Originators & Asset‑side

Registration deposits/fees cover audits/onboarding. Valuation/PoR updates charge periodic O&M fees. Redemption/early‑redemption fees follow a ladder curve based on maturity mismatch. Defaults route to SikkaSettlementEngine; liquidation and auction fees are parameterized on‑chain.

## 9.5 Risk Parameters

Maturity mismatch managed by queues + dynamic fees + liquidity buffers. Valuation staleness handled via `asOf` expiry thresholds, freezing new transfers and falling back to shadow valuations. PoR frequency/coverage (≥95%, error≤ε) are enforced; lapses are penalized by party.

## 9.6 Censorship & Bypass Slashing

Confirmed selective censorship incurs slashing. Any bypass of SikkaPolicyVM is rejected and logged; repeat offenders enter deny‑lists. Valid reporters share penalties.

## 9.7 Protocol Treasury

Sources: fees, slashing, rollback remainders, auction premiums. Uses: audits, bounties, data‑source grants, SDK/tools, ecosystem funds. Treasury access requires evidence‑backed proposals.

**Summary:** Compliance costs are internalized and negligence is quantified; replayable evidence tightly couples incentives/penalties with system safety.

---

# 10. Interoperability / Light‑Client Bridges

Design pillars: Light‑client first, semantic carry (`policyHash` + `proofRef` + `public_signals`), one‑shot verify, atomic settlement. For RWA, cross‑chain is not only message delivery but also local re‑verification of compliance and provenance in the destination domain while keeping valuation/title semantics consistent.

## 10.1 Design Tenets

Light clients on destination chains; semantic carry; one‑shot verify (LC + Policy precompile) → atomic apply; full replayability with `traceID`, source header hashes, and (if any) AI model fingerprints.

## 10.2 Message Schema

```solidity
struct BridgeMsg {
  u32   src_chain_id;
  u32   dst_chain_id;
  bytes payload;            // transfer/redeem/custody change/NAV sync
  bytes32 policy_hash;      // source policy snapshot
  bytes  public_signals;    // minimal signals: asOf, NAV, style_score, prov_root, ...
  bytes32 proof_ref;        // aggregated proof ref (ZK/BLS/TEE/PCD)
  u64    timeout;           // rollback window
  u64    nonce;             // anti‑replay
}
```

## 10.3 Destination Verify (One‑Shot)

```solidity
function recv(BridgeMsg calldata m) external returns (bool) {
  require(LightClient.verifyHeader(m), "LC_FAIL");
  (bool ok,, uint reason) = ISikkaPolicy(SikkaPrecompile.POLICY)
    .verify(getPolicy(m.policy_hash), loadProof(m.proof_ref), m.public_signals);
  require(ok && reason == 0, "POLICY_DENY");
  _apply(m.payload);
  emit MsgSettled(m.src_chain_id, m.proof_ref, keccak256(m.payload));
  return true;
}
```

## 10.4 Light Client

BFT‑PoS validator‑set tracking with BLS signatures; epoch updates; optional DA commitment checks; auto‑freeze channel on desync.

## 10.5 Policy Domain Mapping Φ

Strong constraints never relaxed; parameter differences (quota/windows) may be stricter on destination. Dual policy repos, differential testing and shadow replay to assert ALLOW/DENY near‑equivalence.

## 10.6 Redemption & Timeout

Redemption carries the latest PoR/NAV `proofRef`; timeout triggers rollback; nonce + window prevents replays.

## 10.7 Security & Failure Modes

LC desync, expired/revoked proofs, Φ incompatibilities, congestion handling (queues + fee curves; priority to redemption/policy upgrades), and censorship detection with evidence packs.

## 10.8 Benchmarks

KPIs: `bridge_rtt`, `lc_verify_latency`, `policy_eval_latency`, `settlement_finality`, `replay_success_rate`. Tooling: `sikka-bench bridge`.

## 10.9 AI × RWA: Cross-domain Semantics

AI contributes advisory context to cross-domain messages but never decides state. Each vertical carries a domain-specific PCD-bounded signal set with strict schemas, versioning, and expiry (`asOf`/`ttl`).

### Common Envelope

```json
{
  "v": 2,
  "domain": "LRE|ART|RARE",
  "asOf": 1731500000,
  "signals": { /* vertical-specific */ },
  "model": {"hash": "sha256:...", "ver": "lre-val@1.7.2"},
  "attesters": ["did:sikka:appraisal:ae:..."],
  "traceID": "obs-...",
  "ttl": 86400
}
```

### LRE (Luxury Real Estate)

* **oSignals:** `{ "mu": float, "ci": float, "method": "HEDONIC|DCF|COMPS", "coverage": float }`
* **oConstraints:** `0<ci<=0.5`, `coverage>=0.9`, `asOf + ttl > now`
* **oPCD kinds:** VAL-PCD, CUSTODY-PCD (escrow/custodian proofs), INS-PCD (insurance coverage)

### ART (Fine Art)

* **oSignals:** `{ "style_score": float, "period": "Baroque|...", "prov_root": "0x...", "sampling": "macro|micro|xrf" }`
* **oConstraints:** `style_score>=0 & style_score<=1`, provenance DAG must include last transfer node
* **oPCD kinds:** PROV-PCD, VAL-PCD, CUSTODY-PCD

### RARE (Rare Goods)

* **oSignals:** `{ "serial": "...", "nfc": "0x...", "anti_cf": true, "coverage": float }`
* **oConstraints:** serial uniqueness across domains, nfc anti-replay, coverage>=0.95
* **oPCD kinds:** ANTI-COUNTERFEIT-PCD, CUSTODY-PCD

## Validation Pipeline (Destination Chain)

```mermaid
flowchart LR
  A[recv(msg)] --> B[LightClient.verify]
  B --> C[Policy.verify(policyHash, proofRef, public_signals)]
  C -->|ok| D[DomainValidator(domain).check(signals)]
  D -->|ok| E[Apply payload]
  C -->|deny| X[Reject + Event]
  D -->|fail| X
```

**Failure Semantics:** if domain checks fail but LC & Policy pass, channel enters `; only redemption or corrective messages are allowed until a new proofRef arrives`.

```

# 10.10 Dev APIs & Examples

Provide developers with SDK primitives for safe bridging, back-pressure, and replay:

### Source SDK

```ts
// types.d.ts
export type BridgeMsg = {
  src: number;
  dst: number;
  payload: string;
  policyHash: string;
  publicSignals: Uint8Array;
  proofRef: string;
  timeout: number;
  nonce: bigint;
};

// send.ts
export async function send(msg: BridgeMsg): Promise<string /* msgId */> {
  await preflightPolicy(msg.policyHash, msg.publicSignals, msg.proofRef);
  const msgId = await Contracts.Bridge.send(msg);
  await Metrics.emit("MsgSent", {msgId, dst: msg.dst});
  return msgId;
}
````

### Ack/Retry Pattern

```ts
export async function waitSettled(msgId: string, ms=5000, max=60) {
  for (let i=0;i<max;i++) {
    const s = await Contracts.Bridge.status(msgId);
    if (s === 'Settled') return true;
    if (s === 'RolledBack') throw new Error('rolled back');
    await sleep(ms);
  }
  throw new Error('timeout');
}
```

### Foundry Test Skeleton

```solidity
contract BridgeTest is Test {
  function test_recv_rejects_policy_mismatch() public {
    BridgeMsg memory m = makeMsg(/* ... */);
    vm.expectRevert("POLICY_DENY");
    dst.recv(m);
  }
}
```

* Security Hooks: SDK enforces nonce monotonicity, timeout windows, and domain allow-lists. Payloads must be idempotent.
* Back-Pressure: If `dst_policy_denyrate` rises, SDK rate-limits sends and prompts re-evaluation of `policyHash`/signals.

---

# 10.11 AI Aids: Congestion & Censorship Evidence

AI provides advisory scoring for path selection, congestion anticipation, and censorship suspicion. Outputs are logged as OBS-ALERT PCDs for auditing.

### Advisory Routing

```python
def route_score(feats):
    # feats = [rtt, dst_deny, lc_desync, backlog, gas_price]
    y = model.predict_proba(feats)
    return float(y[0,1])  # prefer lower risk
```

### Censorship Evidence Pack

```json
{
  "kind": "OBS-ALERT",
  "pattern": "selective_drop",
  "window": "2025-10-14T00:00:00Z/2025-10-14T01:00:00Z",
  "stats": {"z": 3.2, "p": 0.0011},
  "samples": ["0xmsg1", "0xmsg2"],
  "model": {"hash": "sha256:...", "ver": "obs@0.3.1"}
}
```

* On-chain Correlation: bridge contracts accept alerts as evidence only; governance may launch an investigation. No alert can alter state without passing Policy/Proof checks.
* Human-in-the-loop: security ops review samples, reproduce with `sikka-cli bridge replay`, and file a formal evidence submission if corroborated.

---

# 10.12 Settlement Consistency & Cashflows

Destination settlement must conserve cashflows and reflect the same priority waterfall as the source domain, subject to Φ (domain mapping) being equally or more restrictive.

### Deterministic Waterfall

Inputs: `NAV`, `LTV`, `coverages`, `tranches[T_i:{priority, outstanding, rate}]`

For i from highest to lowest priority:

```
pay_i = min(available_cash, outstanding_i * rate_i)
outstanding_i -= pay_i
available_cash -= pay_i
Emit CashflowApplied(tranche_i, pay_i)
```

* Proof Binding: settlement reads `proofRef` → resolves PoR/NAV/valuation proofs via ProofHub; rejects stale/expired.
* Cross-domain Invariants:

  1. Σ payouts_dst ≤ Σ payouts_src over any observation window.
  2. No tranche at destination may receive funds if its source counterpart is Frozen.
  3. If Φ tightens limits (e.g., investor quotas), destination MUST re-evaluate transfers under stricter policy.
* Corner Cases:

  * Partial Data: missing valuation → enter Redemption-Only pending fresh VAL-PCD.
  * Desync: LC lag triggers queue freeze; resume after validator-set update.
  * Rollback: timeout elapses → compensating entry applied, events `MsgRolledBack` + audit record.

### Example Contract Snippet

```solidity
function settle(bytes calldata payload, bytes32 proofRef) external {
  NAV memory nav = ProofHub.resolveNAV(proofRef);
  require(block.timestamp - nav.asOf < TTL, "STALE_NAV");
  _applyWaterfall(payload, nav);
}
```

Result: Cashflow semantics remain consistent across chains, auditable via receipts and replay tooling.

---

# 10.13 Observability & SRE

Observability for bridge and settlement layers includes structured telemetry and full replayable traces.

### Metrics Definition

* `bridge_rtt_ms`: average and percentile latency between source and destination confirmation.
* `dst_policy_denyrate`: ratio of policy-denied messages on destination chain.
* `lc_desync`: number of detected light-client desynchronizations per epoch.
* `frozen_duration`: average time assets remain frozen during verification mismatch.
* `redeem_success_rate`: ratio of successful redemptions versus total attempts.

### SLA Targets

* Bridge finality ≤ 3s for same-consensus domains, ≤ 5s for cross-consensus domains.
* Policy verification rate ≥ 99.95% pass for valid proofs.
* LC consistency check must not lag more than one epoch.

### Extended Event Catalog

* `MsgSent`, `MsgSettled`, `MsgRolledBack`, `PolicyMismatch`, `LCDesync`, `AuditReplayStart`, `AuditReplayComplete`.
* Each event carries `traceID`, `policyHash`, `proofRef`, and timestamp for end-to-end auditing.

### AI‑Assisted Observability

AI models assist in identifying anomaly clusters across chains—detecting latency spikes, censorship patterns, or bridge throughput drops. Model output is advisory and encoded as OBS-ALERT PCD for audit correlation.

### Example Monitoring Dashboard (PromQL)

```promql
avg_over_time(bridge_rtt_ms[5m]) by (src_chain, dst_chain)
rate(policy_denied_total[5m]) / rate(bridge_msgs_total[5m])
sum(increase(lc_desync_total[1h])) by (domain)
quantile_over_time(0.99, redeem_success_rate[1h])
```

### Replay & Incident Integration

```bash
sikka-cli bridge replay --msg 0xabc... --src 110 --dst 210 --since 2025-10-14T00:00:00Z
```

Fetches message logs, associated policy proofs, and reconciliation data for validation across domains. Combined with Prometheus metrics, allows deterministic revalidation of every cross-chain transaction.

**Summary:** Cross‑domain flows keep ownership + provenance + valuation semantics intact, using LC + policy‑carry + one-shot verification.

---

# 11. Security Engineering (Secure SDLC / Formal × Fuzz)

End‑to‑end security covers threat modeling, formal thinking, static/symbolic tests, fuzzing, runtime protections, supply-chain & reproducible builds, incident response/disclosure, and controlled AI use—each yielding evidence packs for replayable verification.

## 11.1 Threat Modeling

External fact forgery (valuation/PoR/provenance/TEE quotes), policy bypass, censorship/MEV bias, cross-domain inconsistency, key threshold failures, resource/Gas abuse, supply-chain poisoning, AI drift/poisoning/over-trust.

## 11.2 Invariants & Goals

1. Gatekeeping via SikkaPolicyVM for all state transitions.
2. Evidence binding (valid `proofRef`, non-stale `asOf`).
3. Cashflow conservation.
4. Minimal freezing.
5. Cross-domain monotonicity (no relaxation).
6. Audit replayability.

## 11.3 Static & Symbolic

Slither/Surya; Foundry invariants for AssetRegistry/SettlementEngine/PolicyVM; Manticore/hevm for boundary/path constraints. Key invariants enforced in tests:

```solidity
// Foundry invariants — bypass prevention & conservation
contract Invariants is Test {
  SikkaAssetRegistry R;
  function invariant_NoBypassPolicy() public {
    (bool ok,,) = R.lastPolicyCheck();
    assertTrue(ok, "BYPASS_POLICY");
  }
  function invariant_Conservation() public {
    assertEq(R.totalAssets(), R.totalLiabilities() + R.fees());
  }
}
```

## 11.4 Fuzzing & Input Generation

Echidna/Medusa for policy combos/signals/batch sizes; KLEE/LibFuzzer for bridge/P2P/parsers. LLM-seeded inputs archived with prompts.

## 11.5 Runtime Protections

Dual consistency, graded failures (DENY/Frozen/Degraded), rate quotas by risk tags, private pools for regulated flows, TEE×ZK hybrids.

## 11.6 Supply Chain & Reproducible Builds

SBOM (SPDX), SLSA≥L3, multi-party SRS for circuits, pinned toolchains and `SOURCE_DATE_EPOCH`.

Example SBOM entry:

```json
{
  "name": "sikka-policy-vm",
  "version": "1.0.3",
  "license": "Apache-2.0",
  "supplier": "Dubai Sikka Foundation",
  "hash": "sha256-8fa9a...",
  "buildType": "slsa/v1",
  "dependencies": [
    {"name": "go-ethereum", "version": "1.14.7"},
    {"name": "zksnark-lib", "version": "0.9.1"}
  ]
}
```

Makefile snippet ensuring reproducibility:

```makefile
export SOURCE_DATE_EPOCH := $(shell date +%s)

build:
    @echo "Building with deterministic timestamp $(SOURCE_DATE_EPOCH)"
    go build -trimpath -ldflags "-buildid= -X main.buildTime=$(SOURCE_DATE_EPOCH)" -o bin/sikka-policy ./cmd/policy
```

## 11.7 Access Control & Key Lifecycle

Domain-separated keys, t-of-n DKG rotation, escrowed audit keys, HSM/TEE for high-privilege ops.

## 11.8 Incident Response

Detection → assessment (shadow verifier) → containment (Frozen/rollback) → recovery (gray release with KPIs) → post-mortem (public technical note + replay scripts).

SRE alerts: deny-rate, zk latency p95/99, LC desync, frozen assets, PoR staleness.

Example `incident.yml` template:

```yaml
id: inc-2025-10-14-001
asset_id: 0xabc123...
trigger: deny_rate_p99 > 0.05
stage: assessment
handler: verifier-ops
summary: >
  Elevated denial rates detected in NAV validation pipeline.
actions:
  - isolate shadow verifier
  - initiate rollback of ProofHub queue
  - notify governance
next_step: containment
```

CLI replay example:

```bash
sikka-cli ir replay --incident inc-2025-10-14-001 --since 2025-10-13 --until 2025-10-14
```

## 11.9 Bounty & Disclosure

Tiered rewards by impact/reproducibility/exploitability; 21/45/90-day windows; public archives with scripts.

## 11.10 AI × Security

AI for test data/anomaly/parameter search; model cards/fingerprints/thresholds registered; sources allow-listed; DP & rollback; training vs inference isolation. Trust by Design—no black-box decisions change state.

## 11.11 Evidence Pack Schema

YAML schema mirrors CN version; includes inputs/datasets/commits/params, metrics, artifacts (checksums/modelcards/replay.scripts), and signatures.

**Summary:** Security is evidence-driven and replay-verifiable, aligning preventive/detective/corrective controls with provable artifacts.

---

# 12. Legal Interface

Map legal semantics to verifiable on-chain objects across jurisdictions and asset classes (LRE/ART/RARE/Commodities). Ensure rights/obligations, provenance, valuation, custody, and disclosures are machine-readable, machine-verifiable, and replayable.

## 12.1 Mapping

Rights/Liabilities → Claim/Liability; contracts/bills/policies/appraisals → commitments + timestamps; exclusivity/conditions → SPDL + PCD; judicial/arbitration → evidence chains (events + off-chain materials with hashed URIs).

This mapping allows auditors and legal stakeholders to reconstruct asset lifecycles with cryptographic guarantees.

## 12.2 Contract & Evidence Objects

Interfaces for `ISikkaClaim` and `EvidenceRecord` ensure interoperability between legal documents and blockchain representations.

```solidity
interface ISikkaClaim {
  event ClaimCreated(bytes32 claimId, bytes32 assetId, bytes32 commitment, uint64 asOf);
  event ClaimSettled(bytes32 claimId, bytes32 proofRef);
  function create(bytes32 assetId, bytes32 commitment, uint64 asOf) external returns (bytes32);
  function settle(bytes32 claimId, bytes32 proofRef) external;
}
```

Example of a verifiable evidence record stored off-chain with an on-chain hash:

```json
{
  "doc_type": "APPRAISAL | POLICY | BILL_OF_LADING | INSURANCE",
  "sha256": "b7e...",
  "uri": "ipfs://bafy.../enc",
  "signers": ["did:sikka:attester:xyz"],
  "asOf": 1731388800,
  "jurisdiction": "AE|EU|US",
  "notary": "X.509/ED25519",
  "timestamp": "RFC3339",
  "status": "active",
  "remarks": "Digitally notarized and encrypted under jurisdictional data rules"
}
```

## 12.3 Policy × Proof

SPDL compiled with versioned `policyHash`; PCD families: VAL/POR/CUSTODY/PROV/ANTI-COUNTERFEIT/TEE. Minimal signals only: `asOf`, `NAV_mu`, `NAV_ci`, `style_score`, `prov_root`, `coverage`. PolicyVM ensures that evidence and SPDL logic correspond to the correct legal interpretation. Failure


cases return `reasonId→ruleId→message(locale)` for transparent denial.

## 12.4 Brand × Responsible AI

AI remains advisory; model cards and fingerprints appear on-chain for traceability. Industry compliance alignment includes IVS/RICS (Real Estate), ICOM (Art), and Customs/Brand Authorities (Rare Goods). Explainability links each AI decision to `reasonId` for audit.

## 12.5 Regulatory API & Disclosures

Programmatic interfaces allow regulators to issue machine-readable tickets for inspection, decrypt requests, and real-time NAV/PoR updates. Continuous disclosure runs via events, without PII exposure.

Example HTTP workflow:

```http
POST /regulatory/audit
Content-Type: application/json
Authorization: Bearer <attested_token>

{
  "assetId": "0xabc123...",
  "scope": "NAV | PoR",
  "timeWindow": "2025-10-01/2025-10-07",
  "purpose": "Routine inspection",
  "reply_to": "did:reg:ae:authority"
}
```

Response:

```json
{
  "ticket_id": "r-20384839",
  "status": "granted",
  "valid_until": "2025-10-08T00:00:00Z",
  "uri": "ipfs://auditlog/xyz",
  "proofRef": "0x4e5...",
  "public_signals": {"NAV": 105.23, "coverage": 0.97}
}
```

## 12.6 Dispute & Arbitration

When valuation deviations exceed 3σ, the `ConflictRaised` event is triggered. Governance requires full Evidence Packs with proofs, signatures, and AI model fingerprints. Arbitration is executed programmatically via the SikkaSettlementEngine with deterministic replay capability.

Example arbitration flow:

1. Trigger — `ConflictRaised(assetId, proofRef, reason)` logged on-chain.
2. Submission — parties upload signed evidence packs to ProofHub.
3. Evaluation — consensus committee or smart contract evaluates evidence deterministically.
4. Resolution — state changes enforced automatically: `Frozen → Redeemed` or compensation release.
5. Auditability — all steps replayable with event logs + hashed documents.

Example replay command:

```bash
sikka-cli replay --asset 0xabc123 --asOf 2025-10-07 --proof 0x4e5
```

**Summary:** The Legal Interface ensures verifiable compliance and legal enforceability of every RWA object under Sikka’s framework, bridging blockchain determinism with regulatory and judicial transparency.

# 13. References & Bibliography

## 13.1 Notes on Sources

Unify terminology & benchmarks without endorsing institutions; AI is controlled assistance; examples use minimal public signals; deployments align with local law.

## 13.2 Cryptography & Proof Systems

1. Boneh, Lynn, Shacham – BLS Signatures (Crypto 2001).  
2. Jens Groth – On the Size of Pairing-based Non-interactive Arguments (Eurocrypt 2016).  
3. Gabizon, Williamson, Ciobotaru – PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive arguments of Knowledge.  
4. Ben-Sasson et al. – STARKs: Scalable Transparent ARguments of Knowledge.  
5. Pointproofs – Aggregatable subvector commitments for stateless cryptocurrencies.  

## 13.3 Consensus, PBS & Execution

1. Yin et al. – HotStuff: BFT Consensus with Linear View Change (2019).  
2. Buchman et al. – Tendermint: Byzantine Fault Tolerance in the Age of Blockchains (2018).  
3. Flashbots Research – Proposer-Builder Separation (PBS) Papers & MEV-Boost specs.  
4. Ethereum Foundation – EIP‑4337: Account Abstraction via Entry Point Contract.  
5. Buterin et al. – Ethereum Yellow Paper (latest edition).  

## 13.4 Data Availability & Cross-chain Interoperability

1. Celestia Labs – Modular Data Availability Sampling Protocol.  
2. EigenLayer / EigenDA – Restaking & Data Availability Security.  
3. Interchain Foundation – IBC Specification (v1.0 & later).  
4. Near Protocol / Cosmos SDK Docs – cross-chain client model comparisons.  

## 13.5 Identity, Privacy & Compliance

1. W3C – Decentralized Identifiers (DID) v1.0 & Verifiable Credentials Data Model.  
2. Ethereum ERC‑1400 / ERC‑3643 – Security Token & Permissioned Transfer Standards.  
3. IVS / RICS – International Valuation Standards & Royal Institution of Chartered Surveyors Guidance.  
4. ICOM Code of Ethics – Museum Object Provenance Framework (ART).  
5. OFAC / EU / UN Sanctions Lists – compliance datasets for screening.  
6. ISO / IEC 27001 & 27701 – Information Security & Privacy Management Systems.  

## 13.6 Trusted Execution, Supply Chain & Reproducibility

1. Intel SGX / AMD SEV / ARM CCA – hardware-based TEE architectures.  
2. OpenSSF SLSA Framework – Supply-chain Levels for Software Artifacts.  
3. SPDX – Software Package Data Exchange Standard (Linux Foundation).  
4. Reproducible Builds Project – Deterministic Build Verification and `SOURCE_DATE_EPOCH`.  
5. NIST 800‑204D – DevSecOps Practices for Secure Supply Chains.  


```
