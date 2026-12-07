<div align="center">

# A Survey on RAG Robustness

**Retrieved But Not Reliable: A Survey on Attacks, and Defenses in Retrieval-Augmented Generation**

*Findings of EMNLP 2026*

[![Paper](https://img.shields.io/badge/Paper-EMNLP_Findings_2026-F08C00?style=flat-square)](https://aclanthology.org/2026.findings-emnlp.1269/)
[![Awesome](https://awesome.re/badge-flat2.svg)](https://github.com/sindresorhus/awesome)
[![Papers](https://img.shields.io/badge/Papers-193-blue?style=flat-square)](#paper-list)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](#how-to-contribute)

</div>

> A curated, continuously updated list of papers on the **robustness of Retrieval-Augmented Generation (RAG)**: attacks, defenses, benchmarks, explainability, and emerging RAG settings. Missing a paper? Open an **Issue** or a **Pull Request**.

---

## News

- **2026-10**: Our survey is published in **Findings of EMNLP 2026** ([paper](https://aclanthology.org/2026.findings-emnlp.1269/)).
- **2026-08**: Paper accepted to **Findings of EMNLP 2026**.
- **2026-03**: Repository initialized.

---

## Contents

- [About](#about)
- [Paper List](#paper-list)
  - [Other Surveys](#other-surveys)
  - [⚔️ Attack Taxonomy](#attack-taxonomy) · [Privacy](#privacy-attacks) · [Accuracy](#accuracy-attacks) · [Fairness](#fairness-attacks)
  - [🛡️ Defense Taxonomy](#defense-taxonomy) · [Retrieval](#retrieval-stage-defenses) · [Reranking](#reranking-stage-defenses) · [Generation](#generation-stage-defenses) · [Traceback](#traceback--attribution-defenses)
  - [📊 Benchmarking and Evaluation](#benchmarking-and-evaluation)
  - [🔍 Explainability for RAG Robustness](#explainability-for-rag-robustness)
  - [🚀 Emerging RAG Architectures and Applications](#emerging-rag-architectures-and-applications) · [GraphRAG](#graphrag) · [Multimodal](#multimodal-rag) · [Agentic](#agentic-and-tool-augmented-rag)
- [Contribution](#contribution)
- [Citation](#citation)
- [License](#license)

---

## About

This repository accompanies our survey on RAG robustness. We formalize threat models over the **corpus**, **retriever**, and **generator**, organize attacks by objective (**accuracy**, **privacy**, **fairness**), and review defenses along the RAG pipeline (**retrieval**, **reranking**, **generation**, **traceback**). We also cover robustness benchmarks, explainability methods, and emerging architectures such as GraphRAG, multimodal RAG, and agentic RAG.

**Venue tags:** <img src="https://img.shields.io/badge/ICML-1F6FEB?style=flat-square" alt="ICML"> <img src="https://img.shields.io/badge/NeurIPS-8250DF?style=flat-square" alt="NeurIPS"> <img src="https://img.shields.io/badge/ICLR-2DA44E?style=flat-square" alt="ICLR"> <img src="https://img.shields.io/badge/AAAI-3B5BDB?style=flat-square" alt="AAAI"> <img src="https://img.shields.io/badge/ACL-D9480F?style=flat-square" alt="ACL"> <img src="https://img.shields.io/badge/EMNLP-F08C00?style=flat-square" alt="EMNLP"> <img src="https://img.shields.io/badge/NAACL-0CA678?style=flat-square" alt="NAACL"> <img src="https://img.shields.io/badge/COLING-5C940D?style=flat-square" alt="COLING"> <img src="https://img.shields.io/badge/Security-24292F?style=flat-square" alt="Security"> <img src="https://img.shields.io/badge/Web,_IR_%26_Data_Mining-D6336C?style=flat-square" alt="Web, IR & Data Mining"> <img src="https://img.shields.io/badge/Arxiv-B31B1B?style=flat-square" alt="Arxiv"> <img src="https://img.shields.io/badge/Other-6E7781?style=flat-square" alt="Other">

---

## Paper List

### Other Surveys

* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG](https://arxiv.org/abs/2501.09136)
* ![PCDS 2025](https://img.shields.io/badge/PCDS-2025-6E7781?style=flat-square) [Retrieval-Augmented Generation: A Survey of Security Challenges and Countermeasures](https://doi.org/10.1109/PCDS65695.2025.00037)
* ![AITest 2025](https://img.shields.io/badge/AITest-2025-6E7781?style=flat-square) [Surveying the RAG Attack Surface and Defenses: Protecting Sensitive Company Data](https://doi.org/10.1109/AITest66680.2025.00015)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Towards Trustworthy Retrieval Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2502.06872)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Trustworthiness in Retrieval-Augmented Generation Systems: A Survey](https://arxiv.org/abs/2409.10102)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Recent Advances in Attack and Defense Approaches of Large Language Models](https://arxiv.org/abs/2409.03274)

### Attack Taxonomy

#### Privacy Attacks

* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems](https://arxiv.org/abs/2505.15420)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Follow My Instruction and Spill the Beans: Scalable Data Extraction from Retrieval-Augmented Generation Systems](https://openreview.net/search?term=Follow%20My%20Instruction%20and%20Spill%20the%20Beans)
* ![CCS 2025](https://img.shields.io/badge/CCS-2025-24292F?style=flat-square) [DCMI: A Differential Calibration Membership Inference Attack Against Retrieval-Augmented Generation](https://arxiv.org/abs/2509.06026)
* ![WWW 2025](https://img.shields.io/badge/WWW-2025-D6336C?style=flat-square) [Mask-Based Membership Inference Attacks for Retrieval-Augmented Generation](https://doi.org/10.1145/3696410.3714771)
* ![ICISSP 2025](https://img.shields.io/badge/ICISSP-2025-6E7781?style=flat-square) [Is My Data in Your Retrieval Database? Membership Inference Attacks Against Retrieval Augmented Generation](https://doi.org/10.5220/0013108300003899)
* ![ICASSP 2025](https://img.shields.io/badge/ICASSP-2025-6E7781?style=flat-square) [Generating Is Believing: Membership Inference Attacks Against Retrieval-Augmented Generation](https://doi.org/10.1109/ICASSP49660.2025.10889013)
* ![Science China Information Sciences 2025](https://img.shields.io/badge/Science_China_Information_Sciences-2025-6E7781?style=flat-square) [RAG-Leaks: Difficulty-Calibrated Membership Inference Attacks on Retrieval-Augmented Generation](https://doi.org/10.1007/s11432-024-4441-4)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Feedback-Guided Extraction of Knowledge Base from Retrieval-Augmented LLM Applications](https://arxiv.org/abs/2411.14110)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Fine-Grained Privacy Extraction from Retrieval-Augmented Generation Systems via Knowledge Asymmetry Exploitation](https://arxiv.org/abs/2507.23229)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Data Extraction Attacks in Retrieval-Augmented Generation via Backdoors](https://arxiv.org/abs/2411.01705)
* ![Findings of ACL 2024](https://img.shields.io/badge/Findings_of_ACL-2024-D9480F?style=flat-square) [The Good and the Bad: Exploring Privacy Issues in Retrieval-Augmented Generation (RAG)](https://aclanthology.org/2024.findings-acl.267/)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [ConfusedPilot: Confused Deputy Risks in RAG-Based LLMs](https://arxiv.org/abs/2408.04870)

#### Accuracy Attacks

* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Eyes-on-Me: Scalable RAG Poisoning Through Transferable Attention-Steering Attractors](https://arxiv.org/abs/2510.00586)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation](https://icml.cc/virtual/2026/poster/63324)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) ["Someone Hid It!": Query-Agnostic Black-Box Attacks on LLM-Based Retrieval](https://arxiv.org/abs/2602.00364)
* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [Joint-GCG: Unified Gradient-Based Poisoning Attacks on Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2506.06151)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Beyond Explicit Refusals: Soft-Failure Attacks on Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.1397/)
* ![KDD 2026](https://img.shields.io/badge/KDD-2026-D6336C?style=flat-square) [WARP: A Word-Level Backdoor Attack Targeting RAG Systems via Retrieval Corpus Poisoning](https://doi.org/10.1145/3770854.3780227)
* ![WWW 2026](https://img.shields.io/badge/WWW-2026-D6336C?style=flat-square) [Inference Cost Attacks for Retrieval-Augmented Large Language Models](https://arxiv.org/abs/2606.02643)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [RIPRAG: Hack a Black-Box Retrieval-Augmented Generation Question-Answering System with Reinforcement Learning](https://arxiv.org/abs/2510.10008)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Adversarial Decoding: Generating Readable Documents for Adversarial Objectives](https://arxiv.org/abs/2410.02163)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Phantom: General Backdoor Attacks on Retrieval Augmented Language Generation](https://arxiv.org/abs/2405.20485)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [NeuroGenPoisoning: Neuron-Guided Attacks on Retrieval-Augmented Generation of LLM via Genetic Optimization of External Knowledge](https://arxiv.org/abs/2510.21144)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Can We Trust Embodied Agents? Exploring Backdoor Attacks Against Embodied LLM-Based Decision-Making Systems](https://openreview.net/forum?id=S1Bv3068Xt)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [The Silent Saboteur: Imperceptible Adversarial Attacks Against Black-Box Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.findings-acl.717/)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Corpus Poisoning via Approximate Greedy Gradient Descent](https://aclanthology.org/2025.findings-acl.222/)
* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [AIP: Subverting Retrieval-Augmented Generation via Adversarial Instructional Prompt](https://aclanthology.org/2025.emnlp-main.801/)
* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [The RAG Paradox: A Black-Box Attack Exploiting Unintentional Vulnerabilities in Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.findings-emnlp.1291/)
* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [One Shot Dominance: Knowledge Poisoning Attack on Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.findings-emnlp.1023/)
* ![Findings of IJCNLP-AACL 2025](https://img.shields.io/badge/Findings_of_IJCNLP--AACL-2025-0B7285?style=flat-square) [Illusions of Relevance: Arbitrary Content Injection Attacks Deceive Retrievers, Rerankers, and LLM Judges](https://aclanthology.org/2025.findings-ijcnlp.66/)
* ![CCS 2025](https://img.shields.io/badge/CCS-2025-24292F?style=flat-square) [FlippedRAG: Black-Box Opinion Manipulation Adversarial Attacks to Retrieval-Augmented Generation Models](https://arxiv.org/abs/2501.02968)
* ![USENIX Security 2025](https://img.shields.io/badge/USENIX_Security-2025-24292F?style=flat-square) [Topic-FlipRAG: Topic-Orientated Adversarial Opinion Manipulation Attacks to Retrieval-Augmented Generation Models](https://arxiv.org/abs/2502.01386)
* ![USENIX Security 2025](https://img.shields.io/badge/USENIX_Security-2025-24292F?style=flat-square) [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2402.07867)
* ![SIGIR 2025](https://img.shields.io/badge/SIGIR-2025-D6336C?style=flat-square) [PR-Attack: Coordinated Prompt-RAG Attacks on Retrieval-Augmented Generation in Large Language Models via Bilevel Optimization](https://doi.org/10.1145/3726302.3730058)
* ![ECIR 2025](https://img.shields.io/badge/ECIR-2025-D6336C?style=flat-square) [Poison-RAG: Adversarial Data Poisoning Attacks on Retrieval-Augmented Generation in Recommender Systems](https://doi.org/10.1007/978-3-031-88717-8_18)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [CPA-RAG: Covert Poisoning Attacks on Retrieval-Augmented Generation in Large Language Models](https://arxiv.org/abs/2505.19864)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact Checking](https://arxiv.org/abs/2510.13842)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PoisonCraft: Practical Poisoning of Retrieval-Augmented Generation for Large Language Models](https://arxiv.org/abs/2505.06579)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Token-Level Precise Attack on RAG: Searching for the Best Alternatives to Mislead Generation](https://arxiv.org/abs/2508.03110)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Hoist with His Own Petard: Inducing Guardrails to Facilitate Denial-of-Service Attacks on Retrieval-Augmented Generation of LLMs](https://arxiv.org/abs/2504.21680)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [On the Vulnerability of Applying Retrieval-Augmented Generation Within Knowledge-Intensive Application Domains](https://arxiv.org/abs/2409.17275)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents](https://arxiv.org/abs/2503.16248)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [UniC-RAG: Universal Knowledge Corruption Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2508.18652)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Tricking Retrievers with Influential Tokens: An Efficient Black-Box Corpus Poisoning Attack](https://arxiv.org/abs/2503.21315)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [AgentPoison: Red-Teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://openreview.net/forum?id=Y841BRW9rY)
* ![EMNLP 2024](https://img.shields.io/badge/EMNLP-2024-F08C00?style=flat-square) [Glue Pizza and Eat Rocks—Exploiting Vulnerabilities in Retrieval-Augmented Generative Models](https://aclanthology.org/2024.emnlp-main.96/)
* ![Findings of EMNLP 2024](https://img.shields.io/badge/Findings_of_EMNLP-2024-F08C00?style=flat-square) [Typos that Broke the RAG's Back: Genetic Attack on RAG Pipeline by Simulating Documents in the Wild via Low-Level Perturbations](https://aclanthology.org/2024.findings-emnlp.161/)
* ![AISec 2024](https://img.shields.io/badge/AISec-2024-24292F?style=flat-square) [Neural Exec: Learning (and Learning from) Execution Triggers for Prompt Injection Attacks](https://doi.org/10.1145/3689932.3694764)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Does Vec2Text Pose a New Corpus Poisoning Threat?](https://arxiv.org/abs/2410.06628)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Black-Box Opinion Manipulation Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2407.13757)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [TrojanRAG: Retrieval-Augmented Generation Can Be Backdoor Driver in Large Language Models](https://arxiv.org/abs/2405.13401)

#### Fairness Attacks

* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [Your RAG Is Unfair: Exposing Fairness Vulnerabilities in Retrieval-Augmented Generation via Backdoor Attacks](https://aclanthology.org/2025.emnlp-main.804/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Bias Amplification in RAG: Poisoning Knowledge Retrieval to Steer LLMs](https://arxiv.org/abs/2506.11415)

---

### Defense Taxonomy

#### Retrieval-Stage Defenses

##### Robust Retrieval

* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [Micro-Macro Retrieval: Reducing Long-Form Hallucination in Large Language Models](https://arxiv.org/abs/2605.28828)
* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [DeFuzzRAG: Handling Fuzzy Time Expressions for Temporal Robustness in Retrieval-Augmented Generation](https://ojs.aaai.org/index.php/AAAI/article/view/40276)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Re3: Relevance & Recency Retrieval for Mitigating Temporal Hallucination](https://aclanthology.org/2026.acl-long.1180/)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Exposing Citation Vulnerabilities in Generative Engines](https://arxiv.org/abs/2510.06823)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [Collapse of Dense Retrievers: Short, Early, and Literal Biases Outranking Factual Evidence](https://arxiv.org/abs/2503.05037)
* ![EMNLP Workshop 2025](https://img.shields.io/badge/EMNLP_Workshop-2025-F08C00?style=flat-square) [Enhancing Financial RAG with Agentic AI and Multi-HyDE: A Novel Approach to Knowledge Retrieval and Hallucination Reduction](https://aclanthology.org/2025.finnlp-2.3/)
* ![OPTIM-ACEMP 2025](https://img.shields.io/badge/OPTIM--ACEMP-2025-6E7781?style=flat-square) [Disrupting Large Language Models with Hidden Prompt Injection Attacks Embedded in HTML Pages](https://doi.org/10.1109/OPTIM-ACEMP62776.2025.11075247)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [What External Knowledge Is Preferred by LLMs? Characterizing and Exploring Chain of Evidence in Imperfect Context for Multi-Hop QA](https://arxiv.org/abs/2412.12632)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [RAGRank: Using PageRank to Counter Poisoning in CTI LLM Pipelines](https://arxiv.org/abs/2510.20768)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [SeCon-RAG: A Two-Stage Semantic Filtering and Conflict-Free Framework for Trustworthy RAG](https://arxiv.org/abs/2510.09710)
* ![UC Berkeley Tech Report 2024](https://img.shields.io/badge/UC_Berkeley_Tech_Report-2024-6E7781?style=flat-square) [Advancing Robust and Aligned Measures of Semantic Similarity in Large Language Models](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2024/EECS-2024-84.html)
* ![IEEE 2024](https://img.shields.io/badge/IEEE-2024-6E7781?style=flat-square) [DeRAG: Decentralized Multi-Source RAG System with Optimized Pyth Network](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=DeRAG%20Decentralized%20Multi-Source%20RAG%20System)

##### Robust Training for Retrievers

* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [Hard Negatives, Hard Lessons: Revisiting Training Data Quality for Robust Information Retrieval with LLMs](https://aclanthology.org/2025.findings-emnlp.481/)
* ![Arxiv 2023](https://img.shields.io/badge/Arxiv-2023-B31B1B?style=flat-square) [Typo-Robust Representation Learning for Dense Retrieval](https://arxiv.org/abs/2306.10348)
* ![NAACL 2021](https://img.shields.io/badge/NAACL-2021-0CA678?style=flat-square) [RocketQA: An Optimized Training Approach to Dense Passage Retrieval for Open-Domain Question Answering](https://aclanthology.org/2021.naacl-main.466/)

#### Reranking-Stage Defenses

* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Rethinking the Reranker: Boundary-Aware Evidence Selection for Robust Retrieval-Augmented Generation](https://arxiv.org/abs/2602.03689)
* ![WWW 2026](https://img.shields.io/badge/WWW-2026-D6336C?style=flat-square) [SeaRAG: Reducing Hallucination in Retrieval-Augmented Generation via Statement-Entity Adaptive Ranking](https://doi.org/10.1145/3774904.3792598)
* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [GRADA: Graph-Based Reranking Against Adversarial Documents Attack](https://aclanthology.org/2025.emnlp-main.1132/)

#### Generation-Stage Defenses

##### Proactive Defenses: Filtering

* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [LLM-Generated Text May Harm Your Retrieval! A Robust Detection Strategy for Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.1475/)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [ReliabilityRAG: Effective and Provably Robust Defense for RAG-Based Web Search](https://openreview.net/search?term=ReliabilityRAG)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Provence: Efficient and Robust Context Pruning for Retrieval-Augmented Generation](https://arxiv.org/abs/2501.16214)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Safeguarding RAG Pipelines with GMTP: A Gradient-Based Masked Token Probability Method for Poisoned Document Detection](https://aclanthology.org/2025.findings-acl.1263/)
* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [Retrieval-Augmented Generation with Estimation of Source Reliability](https://aclanthology.org/2025.emnlp-main.1738/)
* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [ParetoRAG: Leveraging Sentence-Context Attention for Robust and Efficient Retrieval-Augmented Generation](https://aclanthology.org/2025.findings-emnlp.220/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [TrustRAG: Enhancing Robustness and Trustworthiness in Retrieval-Augmented Generation](https://arxiv.org/abs/2501.00879)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Rescuing the Unpoisoned: Efficient Defense Against Knowledge Corruption Attacks on RAG Systems](https://arxiv.org/abs/2511.01268)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Secure Retrieval-Augmented Generation Against Poisoning Attacks](https://arxiv.org/abs/2510.25025)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Through the Stealth Lens: Rethinking Attacks and Defenses in RAG](https://arxiv.org/abs/2506.04390)

##### Proactive Defenses: Detection

* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [LUMINA: Detecting Hallucinations in RAG System with Context–Knowledge Signals](https://arxiv.org/abs/2509.21875)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Logic Matters in Lightweight Hallucination Classification for RAG System](https://aclanthology.org/2026.acl-long.73/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Detecting RAG Extraction Attack via Dual-Path Runtime Integrity Game](https://aclanthology.org/2026.acl-long.385/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [RLSeek: Evidence-Grounded Reasoning for RAG Hallucination Detection](https://aclanthology.org/2026.acl-long.1492/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [Detecting Hallucinations in Retrieval-Augmented Generation via Semantic-level Internal Reasoning Graph](https://aclanthology.org/2026.findings-acl.1385/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [Evidence-Aligned Entity Verification for Hallucination Detection in Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-acl.1477/)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability](https://arxiv.org/abs/2410.11414)
* ![AAAI 2025](https://img.shields.io/badge/AAAI-2025-3B5BDB?style=flat-square) [RaDIO: Real-Time Hallucination Detection with Contextual Index Optimized Query Formulation for Dynamic Retrieval Augmented Generation](https://ojs.aaai.org/index.php/AAAI/article/view/34809)
* ![ACL Workshop 2025](https://img.shields.io/badge/ACL_Workshop-2025-D9480F?style=flat-square) [From RAG to Reality: Coarse-Grained Hallucination Detection via NLI Fine-Tuning](https://aclanthology.org/2025.sdp-1.34/)
* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [RevPRAG: Revealing Poisoning Attacks in Retrieval-Augmented Generation Through LLM Activation Analysis](https://aclanthology.org/2025.findings-emnlp.698/)
* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [Safeguarding Privacy of Retrieval Data against Membership Inference Attacks: Is This Query Too Close to Home?](https://aclanthology.org/2025.findings-emnlp.438/)
* ![SaTML 2025](https://img.shields.io/badge/SaTML-2025-24292F?style=flat-square) [Get My Drift? Catching LLM Task Drift with Activation Deltas](https://doi.org/10.1109/SaTML64287.2025.00011)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PIShield: Detecting Prompt Injection Attacks via Intrinsic LLM Features](https://arxiv.org/abs/2510.14005)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PromptArmor: Simple Yet Effective Prompt Injection Defenses](https://arxiv.org/abs/2507.15219)
* ![Findings of NAACL 2024](https://img.shields.io/badge/Findings_of_NAACL-2024-0CA678?style=flat-square) [Why So Gullible? Enhancing the Robustness of Retrieval-Augmented Models Against Counterfactual Noise](https://aclanthology.org/2024.findings-naacl.159/)
* ![Arxiv 2023](https://img.shields.io/badge/Arxiv-2023-B31B1B?style=flat-square) [Detecting Language Model Attacks with Perplexity](https://arxiv.org/abs/2308.14132)

##### Passive Defenses: Robust Reasoning and Generation

* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [RAGFort: Dual-Path Defense Against Proprietary Knowledge Base Extraction in Retrieval-Augmented Generation](https://arxiv.org/abs/2511.10128)
* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [Accommodate Knowledge Conflicts in Retrieval-augmented LLMs: Towards Robust Response Generation in the Wild](https://arxiv.org/abs/2504.12982)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Efficient Prior-Guided Reasoning for Robust Retrieval-Augmented Generation under Conflicts](https://aclanthology.org/2026.acl-long.1013/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Stable-RAG: Mitigating Retrieval-Permutation-Induced Hallucinations in Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.1188/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Retrieval-Augmented Defense: Adaptive and Controllable Jailbreak Prevention for Large Language Models](https://aclanthology.org/2026.acl-long.1895/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [CoDA: Restoring Contextual Dominance via Copy-Encouraged Attention Intervention for Mitigating RAG Hallucinations](https://aclanthology.org/2026.findings-acl.576/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [PRA-RAG: Provably Robust Aggregation in Retrieval-Augmented Generation against Retrieval Corruption](https://aclanthology.org/2026.findings-acl.1794/)
* ![Neurocomputing 2026](https://img.shields.io/badge/Neurocomputing-2026-6E7781?style=flat-square) [ICR: A Framework for Resolving Knowledge Conflicts in Retrieval-Augmented Generation](https://doi.org/10.1016/j.neucom.2025.132139)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Certifiably Robust RAG Against Retrieval Corruption](https://arxiv.org/abs/2405.15556)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [After Retrieval, Before Generation: Enhancing the Trustworthiness of Large Language Models in Retrieval-Augmented Generation](https://arxiv.org/abs/2505.17118)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [SPARK: Adaptive Parametric Knowledge Participation for Faithful Retrieval-Augmented Generation](https://arxiv.org/abs/2606.27786)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation](https://openreview.net/forum?id=CyUq9D99vE)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [Astute RAG: Overcoming Imperfect Retrieval Augmentation and Knowledge Conflicts for Large Language Models](https://aclanthology.org/2025.acl-long.1476/)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Making RALM Robust to Irrelevant Contexts via Layer Knowledge-Guided Attention](https://aclanthology.org/2025.findings-acl.188/)
* ![ACL Workshop 2025](https://img.shields.io/badge/ACL_Workshop-2025-D9480F?style=flat-square) [VeReaFine: Iterative Verification Reasoning Refinement RAG for Hallucination-Resistant on Open-Ended Clinical QA](https://aclanthology.org/2025.bionlp-share.34/)
* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [DeCoRe: Decoding by Contrasting Retrieval Heads to Mitigate Hallucinations](https://aclanthology.org/2025.findings-emnlp.531/)
* ![EMNLP Workshop 2025](https://img.shields.io/badge/EMNLP_Workshop-2025-F08C00?style=flat-square) [BurhanAI at IslamicEval 2025 Shared Task: Combating Hallucinations in LLMs for Islamic Content; Evaluation, Correction, and Retrieval-Based Solution](https://aclanthology.org/2025.arabicnlp-sharedtasks.69/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Retrieval Is Not Enough: Enhancing RAG Through Test-Time Critique and Optimization](https://openreview.net/search?term=Retrieval%20Is%20Not%20Enough%20Enhancing%20RAG)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Rethinking All Evidence: Enhancing Trustworthy Retrieval-Augmented Generation via Conflict-Driven Summarization](https://arxiv.org/abs/2507.01281)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [ControlNet: A Firewall for RAG-Based LLM Systems](https://arxiv.org/abs/2504.09593)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Scalable Defense Against In-the-Wild Jailbreaking Attacks with Safety Context Retrieval](https://arxiv.org/abs/2505.15753)

##### Passive Defenses: Robust Training for Generators

* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Train for Truth, Keep the Skills: Binary Retrieval-Augmented Reward Mitigates Hallucinations](https://arxiv.org/abs/2510.17733)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Compete to Complete: Co-opetition Adversarial Learning for Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.258/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [HalluGuard: Evidence-Grounded Small Reasoning Models to Mitigate Hallucinations in Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-acl.835/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [Context-attended Adversarial Reinforcement Learning for Robust Multi-step Retrieval Augmented Generation](https://aclanthology.org/2026.findings-acl.856/)
* ![WWW 2026](https://img.shields.io/badge/WWW-2026-D6336C?style=flat-square) [Conflict-Aware RAG: Multi-Stage Learning with Conflict Signals for Robust Retrieval-Augmented Generation](https://doi.org/10.1145/3774904.3792289)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [To Trust or Not to Trust? Enhancing Large Language Models' Situated Faithfulness to External Contexts](https://openreview.net/search?term=To%20Trust%20or%20Not%20to%20Trust)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [InstructRAG: Instructing Retrieval-Augmented Generation via Self-Synthesized Rationales](https://openreview.net/forum?id=4at3O4z8dB)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [RPO: Retrieval Preference Optimization for Robust Retrieval-Augmented Generation](https://aclanthology.org/2025.acl-long.261/)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [DRAG: Distilling RAG for SLMs from LLMs to Transfer Knowledge and Mitigate Hallucination via Evidence and Graph-based Distillation](https://aclanthology.org/2025.acl-long.358/)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [All That Glitters is Not Gold: Improving Robust Retrieval-Augmented Language Models with Fact-Centric Preference Alignment](https://aclanthology.org/2025.findings-acl.588/)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [RoseRAG: Robust Retrieval-augmented Generation with Small-scale LLMs via Margin-aware Preference Optimization](https://aclanthology.org/2025.findings-acl.676/)
* ![SIGIR 2025](https://img.shields.io/badge/SIGIR-2025-D6336C?style=flat-square) [Robust Fine-Tuning for Retrieval-Augmented Generation Against Retrieval Defects](https://doi.org/10.1145/3726302.3730078)
* ![ICLR 2024](https://img.shields.io/badge/ICLR-2024-2DA44E?style=flat-square) [Making Retrieval-Augmented Language Models Robust to Irrelevant Context](https://openreview.net/forum?id=ZS4m74kZpH)
* ![ACL 2024](https://img.shields.io/badge/ACL-2024-D9480F?style=flat-square) [Enhancing Noise Robustness of Retrieval-Augmented Language Models with Adaptive Adversarial Training](https://aclanthology.org/2024.acl-long.540/)

#### Traceback / Attribution Defenses

* ![IEEE S&P 2026](https://img.shields.io/badge/IEEE_S%26P-2026-24292F?style=flat-square) [Who Taught the Lie? Responsibility Attribution for Poisoned Knowledge in Retrieval-Augmented Generation](https://arxiv.org/abs/2509.13772)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [AttnTrace: Contextual Attribution of Prompt Injection and Knowledge Corruption](https://arxiv.org/abs/2508.03793)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [WARD: Provable RAG Dataset Inference via LLM Watermarks](https://arxiv.org/abs/2410.03537)
* ![USENIX Security 2025](https://img.shields.io/badge/USENIX_Security-2025-24292F?style=flat-square) [TracLLM: A Generic Framework for Attributing Long-Context LLMs](https://arxiv.org/abs/2506.04202)
* ![WWW 2025](https://img.shields.io/badge/WWW-2025-D6336C?style=flat-square) [Traceback of Poisoning Attacks to Retrieval-Augmented Generation](https://doi.org/10.1145/3696410.3714756)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [ContextCite: Attributing Model Generation to Context](https://openreview.net/forum?id=RSrB03W6XK)

---

### Benchmarking and Evaluation

* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [PRGB Benchmark: A Robust Placeholder-Assisted Algorithm for Benchmarking Retrieval-Augmented Generation](https://ojs.aaai.org/index.php/AAAI/article/view/40602)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Rethinking Evaluation for LLM Hallucination Detection: A Desiderata, A New RAG-based Benchmark, New Insights](https://aclanthology.org/2026.acl-long.680/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Quantifying and Improving the Robustness of Retrieval-Augmented Language Models Against Spurious Features in Grounding Data](https://aclanthology.org/2026.acl-long.1545/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [StruNRAG: Evaluation of OCR-Induced Structural Noise on RAG Robustness](https://aclanthology.org/2026.findings-acl.955/)
* ![ACL (Industry) 2026](https://img.shields.io/badge/ACL_%28Industry%29-2026-D9480F?style=flat-square) [When Good OCR Is Not Enough: Benchmarking OCR Robustness for Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-industry.60/)
* ![KDD 2026](https://img.shields.io/badge/KDD-2026-D6336C?style=flat-square) [EmoRAG: Evaluating RAG Robustness to Symbolic Perturbations](https://arxiv.org/abs/2512.01335)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [URAG: A Benchmark for Uncertainty Quantification in Retrieval-Augmented Large Language Models](https://arxiv.org/abs/2603.19281)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [Worse than Zero-shot? A Fact-Checking Dataset for Evaluating the Robustness of RAG Against Misleading Retrievals](https://arxiv.org/abs/2502.16101)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [SafeRAG: Benchmarking Security in Retrieval-Augmented Generation of Large Language Model](https://aclanthology.org/2025.acl-long.230/)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [KnowShiftQA: How Robust Are RAG Systems When Textbook Knowledge Shifts in K-12 Education?](https://aclanthology.org/2025.acl-short.16/)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Multilingual Retrieval Augmented Generation for Culturally-Sensitive Tasks: A Benchmark for Cross-lingual Robustness](https://aclanthology.org/2025.findings-acl.219/)
* ![ACL Workshop 2025](https://img.shields.io/badge/ACL_Workshop-2025-D9480F?style=flat-square) [Investigating the Robustness of Retrieval-Augmented Generation at the Query Level](https://aclanthology.org/2025.gem-1.38/)
* ![COLING 2025](https://img.shields.io/badge/COLING-2025-5C940D?style=flat-square) [Does RAG Introduce Unfairness in LLMs? Evaluating Fairness in Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.coling-main.669/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Benchmarking Poisoning Attacks Against Retrieval-Augmented Generation](https://arxiv.org/abs/2505.18543)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PoisonArena: Uncovering Competing Poisoning Attacks in Retrieval-Augmented Generation](https://arxiv.org/abs/2505.12574)

---

### Explainability for RAG Robustness

#### Attribution Explanations

* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [ContextCite: Attributing Model Generation to Context](https://openreview.net/forum?id=RSrB03W6XK)
* ![ACL 2024](https://img.shields.io/badge/ACL-2024-D9480F?style=flat-square) [Blinded by Generated Contexts: How Language Models Merge Generated and Retrieved Contexts When Knowledge Conflicts?](https://aclanthology.org/2024.acl-long.337/)

#### Mechanistic Explanations

* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability](https://arxiv.org/abs/2410.11414)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Analysing the Residual Stream of Language Models Under Knowledge Conflicts](https://arxiv.org/abs/2410.16090)

#### Structural Explanations

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [What External Knowledge Is Preferred by LLMs? Characterizing and Exploring Chain of Evidence in Imperfect Context for Multi-Hop QA](https://arxiv.org/abs/2412.12632)
* ![ACL 2024](https://img.shields.io/badge/ACL-2024-D9480F?style=flat-square) [Blinded by Generated Contexts: How Language Models Merge Generated and Retrieved Contexts When Knowledge Conflicts?](https://aclanthology.org/2024.acl-long.337/)

#### System-Level Explanations

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Information Retrieval Induced Safety Degradation in AI Agents](https://arxiv.org/abs/2505.14215)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Safety Devolution in AI Agents](https://openreview.net/search?term=Safety%20Devolution%20in%20AI%20Agents)

---

### Emerging RAG Architectures and Applications

#### GraphRAG

* ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-8250DF?style=flat-square) [When Poison Meets Structure: Topology-based Defense against Poisoning Attack on Graph-based Retrieval-Augmented Generation](https://neurips.cc/virtual/2026/poster/152350)
* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [ProgRAG: Hallucination-Resistant Progressive Retrieval and Reasoning over Knowledge Graphs](https://ojs.aaai.org/index.php/AAAI/article/view/40545)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Query-Efficient Agentic Graph Extraction Attacks on GraphRAG Systems](https://aclanthology.org/2026.acl-long.727/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [LogicPoison: Logical Attacks on Graph Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.252/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [TH-RAG : Topic-Based Hierarchical Knowledge Graphs for Robust Multi-hop Reasoning in Graph-based RAG Systems](https://aclanthology.org/2026.acl-long.1740/)
* ![WWW 2026](https://img.shields.io/badge/WWW-2026-D6336C?style=flat-square) [KEPo: Knowledge Evolution Poison on Graph-based Retrieval-Augmented Generation](https://arxiv.org/abs/2603.11501)
* ![ACL (Demo) 2025](https://img.shields.io/badge/ACL_%28Demo%29-2025-D9480F?style=flat-square) [ROGRAG: A Robustly Optimized GraphRAG Framework](https://aclanthology.org/2025.acl-demo.58/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [GraphRAG Under Fire](https://arxiv.org/abs/2501.14050)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [RAG Safety: Exploring Knowledge Poisoning Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2507.08862)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [A Few Words Can Distort Graphs: Knowledge Poisoning Attacks on Graph-Based Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2508.04276)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Exposing Privacy Risks in Graph Retrieval-Augmented Generation](https://arxiv.org/abs/2508.17222)

#### Multimodal RAG

* ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-8250DF?style=flat-square) [Train-free Data Poisoning Attack against Retrieval-augmented Diffusion Models](https://neurips.cc/virtual/2026/poster/153591)
* ![AAAI 2026](https://img.shields.io/badge/AAAI-2026-3B5BDB?style=flat-square) [MrM: Black-Box Membership Inference Attacks Against Multimodal RAG Systems](https://arxiv.org/abs/2506.07399)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [Knowledge Poisoning Attacks on Medical Multi-Modal Retrieval-Augmented Generation](https://aclanthology.org/2026.acl-long.892/)
* ![ACL 2026](https://img.shields.io/badge/ACL-2026-D9480F?style=flat-square) [MM-PoisonRAG: Disrupting Multimodal RAG with Local and Global Knowledge Poisoning Attacks](https://aclanthology.org/2026.acl-long.1558/)
* ![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL-2026-D9480F?style=flat-square) [Do Multimodal RAG Systems Leak Data? A Comprehensive Evaluation of Membership Inference and Image Caption Retrieval Attacks](https://aclanthology.org/2026.findings-acl.444/)
* ![IEEE S&P 2026](https://img.shields.io/badge/IEEE_S%26P-2026-24292F?style=flat-square) [Mental Damage: Caption Poisoning Attacks on Retrieval-Augmented Text-to-Music Generation](https://arxiv.org/abs/2605.30365)
* ![KDD 2026](https://img.shields.io/badge/KDD-2026-D6336C?style=flat-square) [Medusa: Cross-Modal Transferable Adversarial Attacks on Multimodal Medical Retrieval-Augmented Generation](https://arxiv.org/abs/2511.19257)
* ![WWW 2026](https://img.shields.io/badge/WWW-2026-D6336C?style=flat-square) [IRAG: Robust Multimodal Retrieval-Augmented Generation via Hazard Separation](https://doi.org/10.1145/3774904.3792319)
* ![ICML 2025](https://img.shields.io/badge/ICML-2025-1F6FEB?style=flat-square) [PoisonedEye: Knowledge Poisoning Attack on Retrieval-Augmented Generation based Large Vision-Language Models](https://proceedings.mlr.press/v267/zhang25da.html)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Retrieval Visual Contrastive Decoding to Mitigate Object Hallucinations in Large Vision-Language Models](https://aclanthology.org/2025.findings-acl.430/)
* ![ACL Workshop 2025](https://img.shields.io/badge/ACL_Workshop-2025-D9480F?style=flat-square) [Cross-modal Clustering-based Retrieval for Scalable and Robust Image Captioning](https://aclanthology.org/2025.magmar-1.4/)
* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [Robust Adaptation of Large Multimodal Models for Retrieval Augmented Hateful Meme Detection](https://aclanthology.org/2025.emnlp-main.1215/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Spa-VLM: Stealthy Poisoning Attacks on RAG-Based VLM](https://arxiv.org/abs/2505.23828)

#### Agentic and Tool-Augmented RAG

* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Relevance as a Vulnerability: How Web Retrieval Degrades Safety Alignment in LLM Agents](https://arxiv.org/abs/2605.29224)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Can We Trust Embodied Agents? Exploring Backdoor Attacks Against Embodied LLM-Based Decision-Making Systems](https://openreview.net/forum?id=S1Bv3068Xt)
* ![EMNLP (Demo) 2025](https://img.shields.io/badge/EMNLP_%28Demo%29-2025-F08C00?style=flat-square) [The Dangers of Indirect Prompt Injection Attacks on LLM-Based Autonomous Web Navigation Agents: A Demonstration](https://aclanthology.org/2025.emnlp-demos.55/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Memory Injection Attacks on LLM Agents via Query-Only Interaction](https://openreview.net/search?term=Memory%20Injection%20Attacks%20on%20LLM%20Agents)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Prompt Injection Attack to Tool Selection in LLM Agents](https://arxiv.org/abs/2504.19793)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [AgentPoison: Red-Teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://openreview.net/forum?id=Y841BRW9rY)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://openreview.net/forum?id=bKf6TiJ8L4)
* ![Findings of ACL 2024](https://img.shields.io/badge/Findings_of_ACL-2024-D9480F?style=flat-square) [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://aclanthology.org/2024.findings-acl.624/)

---

## Contribution

### Contributors

<p align="left">
  <a href="https://github.com/coutMinh"><img src="https://github.com/coutMinh.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="coutMinh" /></a>
  <a href="https://github.com/CaptainCuong"><img src="https://github.com/CaptainCuong.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="CaptainCuong" /></a>
  <a href="https://github.com/nguyentuc"><img src="https://github.com/nguyentuc.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="nguyentuc" /></a>
  <a href="https://github.com/suzhentxt"><img src="https://github.com/suzhentxt.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="suzhentxt" /></a>
  <a href="https://github.com/minngh"><img src="https://github.com/minngh.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="minngh" /></a>
  <a href="https://github.com/kien206"><img src="https://github.com/kien206.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="kien206" /></a>
</p>

### How to Contribute

If you’re working on RAG robustness—attacks, defenses, evaluation, or anything that makes retrieval-augmented systems more reliable—we’d love to hear from you. Share your papers, point out what we missed, or suggest new directions. To add a paper, open an [Issue](https://github.com/coutMinh/A-Survey-on-RAG-Robustness/issues) or send a [Pull Request](https://github.com/coutMinh/A-Survey-on-RAG-Robustness/pulls); we’re happy to grow this list with the community.

Please use this format, placing the entry in the most relevant section:

```markdown
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Paper Title](https://link-to-paper)
```

---

## Citation

If you find this repository useful, please cite our survey:

```bibtex
@inproceedings{minh-etal-2026-retrieved,
    title = "Retrieved But Not Reliable: A Survey on Attacks, and Defenses in Retrieval-Augmented Generation",
    author = "Minh, Tran Ta Quang  and
      Dang, Cuong  and
      Nguyen, Tuc  and
      Tran, Khanh-Tung  and
      Huynh Nguyen, Minh  and
      Trinh, Chau Nguyen To  and
      Le, Kien  and
      Long, Do Xuan  and
      Zhang, Jiahao  and
      Wang, Fali  and
      Nguyen, Hoang D.  and
      Le, Thanh  and
      Wang, Suhang",
    editor = "Lee, Hung-Yi  and
      Dev, Sunipa  and
      Li, Jessy  and
      Elliott, Desmond",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {EMNLP} 2026",
    month = oct,
    year = "2026",
    address = "Budapest, Hungary",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.findings-emnlp.1269/",
    doi = "10.18653/2026.findings-emnlp.1269",
    pages = "26832--26855",
    ISBN = "979-8-89176-462-0",
    abstract = "Retrieval-Augmented Generation (RAG) enhances large language models by grounding outputs in external knowledge, improving factuality and reducing hallucinations. At the same time, the retrieval-augmented pipeline introduces new robustness and security risks, including corpus poisoning, backdoor attacks, privacy leakage, and fairness violations. Despite rapid progress in this area, existing surveys remain limited in their treatment of attacker objectives, threat models, and stage-specific defenses across the full RAG pipeline. This survey presents a unified and pipeline-aware overview of RAG robustness. We formalize threat models over the corpus, retriever, and generator, and organize attacks into three main objectives: accuracy, privacy, and fairness. We further review defenses from a pipeline-aware perspective, covering the retrieval, rerank, generation, and traceback stages. In addition, we summarize robustness benchmarks and explainability methods for more deeply evaluating and explaining RAG robustness. Finally, we highlight open challenges and future directions for building trustworthy RAG systems. To continuously track developments in this rapidly evolving field, we will also actively update a public repository at \url{https://github.com/coutMinh/A-Survey-on-RAG-Robustness}."
}
```

---

## License

This repository is intended for academic and research use. Please check the paper and code licenses of the original works referenced here.
