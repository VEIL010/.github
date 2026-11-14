<div align="center">

<img src="./assets/veil-banner.svg" alt="VEIL — Privacy-preserving medical search" width="100%" />

<br />

### Search with confidence. Protect by design.

**VEIL** is a research-driven project exploring privacy-preserving similarity search for medical records using homomorphic encryption.

<sub>Medical Data · Privacy-Preserving Search · Homomorphic Encryption</sub>

<br /><br />

[![Project](https://img.shields.io/badge/PROJECT-VEIL-15191E?style=flat-square)](https://github.com/VEIL010)
[![Status](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-49555C?style=flat-square)](https://github.com/VEIL010)
[![Research](https://img.shields.io/badge/RESEARCH-BLIND--MATCH-2E4742?style=flat-square)](https://arxiv.org/abs/2408.06167)

</div>

---

## About VEIL

Medical data is valuable for research and care, but searching it should not require unnecessary exposure of sensitive information.

VEIL explores a medical-record similarity search system inspired by **Blind-Match**, combining structured-data preprocessing, vector similarity search, and a planned CKKS-based encrypted computation pipeline.

Our current prototype focuses on the **UCI Heart Disease (Cleveland)** dataset and uses cosine similarity to retrieve the most similar records. The plaintext implementation serves as a baseline for validating future encrypted search.

## How it works

```text
     Medical institution                    Search service
  ┌──────────────────────────┐          ┌────────────────────────┐
  │ Patient feature input    │          │ Registered vectors     │
  │          ↓               │          │          ↓             │
  │ Preprocess & normalize   │ ──────── │ Similarity computation │
  │          ↓               │          │          ↓             │
  │ Query vector             │ ◀──────── │ Search result          │
  └──────────────────────────┘          └────────────────────────┘

          Current: plaintext baseline
          Planned: CKKS encrypted search via BlindMatchCore
```

> **Development note:** The plaintext search path is implemented. The CKKS / HE-C³ encrypted search engine is not yet connected end to end. VEIL is a research prototype, not a deployed clinical system.

## Repositories

| Component | Responsibility |
|:--|:--|
| [**Medical-Data-Pipeline**](https://github.com/VEIL010/Medical-Data-Pipeline) | Prepare the Heart Disease dataset, encode features, normalize vectors, and generate baseline Top-K results. |
| [**Medical-Search-API**](https://github.com/VEIL010/Medical-Search-API) | Serve similarity-search requests and provide the interface for future encrypted-engine integration. |
| [**Interface-**](https://github.com/VEIL010/Interface-) | Medical feature entry, search results, and demonstration views. |
| [**BlindMatchCore**](https://github.com/VEIL010/BlindMatchCore) | Planned homomorphic-encryption search core based on CKKS and HE-C³. |

## Technology

<div align="center">

![Python](https://img.shields.io/badge/Python-21262D?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-21262D?style=flat-square&logo=fastapi&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-21262D?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-21262D?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-21262D?style=flat-square&logo=scikitlearn&logoColor=white)

**Encryption research:** [OpenFHE](https://github.com/openfheorg/openfhe-development) · CKKS · HE-C³

</div>

## Development roadmap

- [x] Heart Disease dataset preprocessing and 32-dimensional vector generation
- [x] Plaintext cosine-similarity Top-K baseline
- [x] Search API and clinical interface integration for plaintext search
- [ ] CKKS / HE-C³ engine integration
- [ ] Encrypted similarity-search validation against the plaintext baseline
- [ ] Security and performance evaluation

## Research & references

- [Blind-Match paper](https://arxiv.org/abs/2408.06167)
- [Blind-Match reference implementation](https://github.com/hm-choi/blind-match)
- [OpenFHE](https://github.com/openfheorg/openfhe-development)
- [UCI Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)

---

<div align="center">

<sub>VEIL · Privacy by design, from data to discovery.</sub>

</div>
