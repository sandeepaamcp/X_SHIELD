# X-SHIELD: Hierarchical, Scalable Poisoning Defence for Federated Learning

## Background 
- **Problem:** XAI-based robust FL defences degrade with **many clients** and become **slow**; decentralised/edge-heavy deployments need **scalable** defences.
- **Idea:** Push **lightweight XAI** to the **edge**, detect & filter **suspicious clients locally**, then perform **cluster-aware aggregation** at upper layers.
- **Goal:** Maintain **accuracy** and **throughput** under poisoning while keeping decisions **interpretable** and computation **bounded** per layer.
- **How:** Local **LIME/SHAP** to explain updates → **HDBSCAN/cluster checks** to flag outliers → **best-cluster averaging** and **down-weighting** at higher tiers → propagate only vetted models upward.

---

## X-SHIELD Summary
1. **Edge Explainability:** Each edge server computes **local explanations** (LIME/SHAP) for its attached clients.  
2. **Edge Filtering:** Cluster explanations (e.g., **HDBSCAN**) to flag **outliers/inconsistent** clients; **drop or down-weight** suspects.  
3. **Tiered Aggregation:** Forward only **cluster-centroid** (or best-cluster average) to the next tier; repeat per tier.  
4. **Global Selection:** At the top, choose the **most consistent cluster** (best validation/consensus) to form the global model.  
5. **Interpretability:** Keep **cluster labels, outlier scores, and attribution summaries** for audit logs.

---

## Features
- **Hierarchical** defence (edge → regional → global) with **bounded per-tier cost**.  
- **Local XAI** (LIME/SHAP) + **density-based clustering** for robust filtering.  
- **Cluster-level aggregation** (best-cluster selection / averaging / down-weighting).  
- Works with **FedAvg**, **Krum**, **FLAME** baselines; optional **DP** integration.  
- **Visual analytics**: t-SNE/cluster plots; per-tier audit logs.  
- Modular: plug new models, datasets, and clustering policies.

---

## 📂 Repository Layout

```text
X-SHIELD/
├─ notebooks/
│  └─ x_shield_exp.ipynb                  # End-to-end experiment & visualization
│
├─ src/
│  ├─ dataset/
│  │  ├─ customDatasets/
│  │  │  ├─ CelebA.py
│  │  │  ├─ CustomDataset.py
│  │  │  ├─ NIDD_5G.py
│  │  │  └─ NSL_KDD.py
│  │  ├─ dataLoaderFactory.py
│  │  ├─ datasetHandler.py
│  │  ├─ datasetStrategy.py
│  │  └─ poisoning.py
│  │
│  ├─ FLProcess/
│  │  ├─ CustomAggregate.py               # Tier-aware aggregation hooks
│  │  ├─ CustomFedAvg.py
│  │  ├─ CustomFedAvgBase.py
│  │  ├─ CustomFLAME.py
│  │  ├─ CustomKrum.py
│  │  ├─ DPFlowerClient.py                # (optional) DP-enabled client
│  │  ├─ FlowerClient.py
│  │  └─ FLUtil.py
│  │
│  ├─ NN/
│  │  ├─ MdlTraining.py
│  │  ├─ NNConfig.py
│  │  ├─ NNUtil.py
│  │  └─ ResNet.py
│  │
│  ├─ poisonDetection/
│  │  ├─ clientAnalysis/
│  │  │  ├─ strategyFnDebugging.py
│  │  │  ├─ strategyFnGeneralAlg.py
│  │  │  └─ strategyFnRandomPoison.py
│  │  ├─ clusteringHDBSCAN.py             # Edge/local clustering of explanations
│  │  ├─ tsneVisualisation.py
│  │  └─ xaiMetrics.py                     # LIME/SHAP utilities
│  │
│  └─ util/
│     └─ constants.py
│
├─ main.py                                 # Scripted entry-point (multi-tier runs)
├─ .gitignore
└─ README.md
