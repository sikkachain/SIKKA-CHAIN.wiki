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
