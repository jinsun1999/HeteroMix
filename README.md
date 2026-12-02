# HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation

Official repository for **HeteroMix** and **HeteroST-100M**.
🚧 The code, pretrained model weights, and HeteroST-100M dataset are being prepared for release. Stay tuned!

**Jin Sun\*, Xue Wang\*, Chao Niu, Renjie Ji, Xikang Yue, Jingyi Feng, Yuqing Pan, and Kun Tan**  
East China Normal University  
\* Equal contribution.

## Abstract

Earth observation (EO) data span multiple modalities and exhibit substantial heterogeneity in spatial resolution, spectral characteristics, and temporal coverage, making it challenging for existing foundation models to capture both shared cross-modal patterns and modality-specific characteristics. To address this challenge, this work introduces HeteroST-100M, a large-scale spatiotemporal pretraining dataset comprising approximately 100 million image patches. It integrates spatially aligned observations from eight distinct EO data sources across seven spatial resolution levels, ranging from 0.5 to 30 m, with diverse temporal sampling patterns and product types. Building on this dataset, HeteroMix is proposed as a metadata-conditioned mixture-of-experts framework that leverages physical observation descriptors to dynamically adapt tokenization and expert routing within a shared encoder. This design facilitates cross-modal knowledge sharing while preserving modality-specific characteristics. We pretrain HeteroMix with multimodal masked reconstruction, enabling its unified Transformer encoder to learn sensor-agnostic representations that generalize to both seen and unseen sensor configurations. Experiments on PANGAEA show that HeteroMix outperforms larger state-of-the-art models while requiring substantially fewer computational resources.

<p align="center">
  <img src="Visual_workflow_of_HeteroMix.png"
       alt="Visual workflow of HeteroMix"
       width="50%">
</p>

## HeteroST-100M

**HeteroST-100M** is a large-scale spatiotemporal EO dataset that supports joint self-supervised learning across diverse modalities, spatial resolutions, and temporal sampling patterns. HeteroST-100M supports research on multimodal pretraining, cross-modal fusion, spatial super-resolution, and missing-modality completion.

<p align="center">
  <img src="HeteroST-100M.png"
       alt="Overview of HeteroST-100M"
       width="100%">
</p>

## HeteroMix

**HeteroMix** is a metadata-conditioned mixture-of-experts architecture that learns shared, modality-aware representations by adapting tokenization and feature processing to heterogeneous observation properties.

<p align="center">
  <img src="HeteroMix.png"
       alt="Overview of HeteroMix"
       width="100%">
</p>
