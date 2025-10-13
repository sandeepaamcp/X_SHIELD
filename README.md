# Hierarchical Federated Learning Poisoning Defence (Anonymized)

## Background
- **Problem:** Explainable AI (XAI) based federated learning (FL) defences slow down and lose accuracy as the number of clients grows; decentralised deployments demand scalable safeguards.
- **Idea:** Push lightweight explainability to the edge, discard suspicious updates locally, and aggregate only trusted information in higher tiers.
- **Goal:** Preserve model quality and throughput under poisoning while keeping decisions interpretable and computationally bounded per tier.
- **How:** Local LIME/SHAP analysis highlights abnormal updates, density-based clustering flags outliers, and upper tiers aggregate only the most consistent client groups.

---

## Approach Summary
1. **Edge Explainability:** Each edge server computes local explanations (LIME/SHAP) for its connected clients.
2. **Edge Filtering:** Cluster explanations (for example, with HDBSCAN) to detect outlier or inconsistent clients, then drop or down-weight them.
3. **Tiered Aggregation:** Forward cluster centroids (or best-cluster averages) upward and repeat filtering at each tier.
4. **Global Selection:** The top tier consolidates the most coherent cluster based on validation or consensus metrics.
5. **Interpretability:** Cluster labels, outlier scores, and attribution summaries are retained for audits.

---

## Features
- Hierarchical defence (edge + regional + global) with bounded per-tier compute.
- Local explainability (LIME/SHAP) paired with density-based clustering for robust filtering.
- Cluster-level aggregation (best-cluster selection, averaging, or down-weighting).
- Compatible with FedAvg, Krum, and FLAME baselines; optional differential privacy integration.
- Visual analytics via t-SNE and clustering plots; tier-level audit logs.
- Modular design for plugging in new datasets, models, and clustering strategies.

---

## Repository Layout

```text
project/
|-- experiments/
|   |-- edge-layer-tests.ipynb
|   |-- full-strategy-lime-shap-tests.ipynb
|   |-- hdbscan-tests.ipynb
|   |-- hierarchical-constraints-simulations.ipynb
|   |-- hierarhical-tests.ipynb
|   |-- non-iid-tests.ipynb
|-- src/
|   |-- dataset/
|   |   |-- customDatasets/
|   |   |   |-- CelebA.py
|   |   |   |-- CustomDataset.py
|   |   |   |-- NIDD_5G.py
|   |   |   |-- NSL_KDD.py
|   |   |-- dataLoaderFactory.py
|   |   |-- datasetHandler.py
|   |   |-- datasetStrategy.py
|   |   |-- poisoning.py
|   |-- FLProcess/
|   |   |-- CustomAggregate.py
|   |   |-- CustomFedAvg.py
|   |   |-- CustomFedAvgBase.py
|   |   |-- CustomFLAME.py
|   |   |-- CustomKrum.py
|   |   |-- DPFlowerClient.py
|   |   |-- FlowerClient.py
|   |   |-- FLUtil.py
|   |-- NN/
|   |   |-- MdlTraining.py
|   |   |-- NNConfig.py
|   |   |-- NNUtil.py
|   |   |-- ResNet.py
|   |-- poisonDetection/
|   |   |-- clientAnalysis/
|   |   |   |-- strategyFnDebugging.py
|   |   |   |-- strategyFnGeneralAlg.py
|   |   |   |-- strategyFnRandomPoison.py
|   |   |-- clusteringHDBSCAN.py
|   |   |-- tsneVisualisation.py
|   |   |-- xaiMetrics.py
|-- util/
|   |-- constants.py
|-- main.py
|-- .gitignore
|-- README.md
```
