<div align="center">

# A Survey on RAG Robustness

**Retrieved But Not Reliable: A Survey on Attacks, and Defenses in Retrieval-Augmented Generation**

*Findings of EMNLP 2026*

[![Paper](https://img.shields.io/badge/Paper-EMNLP_Findings_2026-F08C00?style=flat-square)](https://aclanthology.org/2026.findings-emnlp.1269/)
[![Awesome](https://awesome.re/badge-flat2.svg)](https://github.com/sindresorhus/awesome)
[![Papers](https://img.shields.io/badge/Papers-146-blue?style=flat-square)](#paper-list)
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

**Venue tags:** <img src="https://img.shields.io/badge/ICML-1F6FEB?style=flat-square" alt="ICML"> <img src="https://img.shields.io/badge/NeurIPS-8250DF?style=flat-square" alt="NeurIPS"> <img src="https://img.shields.io/badge/ICLR-2DA44E?style=flat-square" alt="ICLR"> <img src="https://img.shields.io/badge/ACL-D9480F?style=flat-square" alt="ACL"> <img src="https://img.shields.io/badge/EMNLP-F08C00?style=flat-square" alt="EMNLP"> <img src="https://img.shields.io/badge/NAACL-0CA678?style=flat-square" alt="NAACL"> <img src="https://img.shields.io/badge/COLING-5C940D?style=flat-square" alt="COLING"> <img src="https://img.shields.io/badge/Security-24292F?style=flat-square" alt="Security"> <img src="https://img.shields.io/badge/Web_&_IR-D6336C?style=flat-square" alt="Web & IR"> <img src="https://img.shields.io/badge/Arxiv-B31B1B?style=flat-square" alt="Arxiv"> <img src="https://img.shields.io/badge/Other-6E7781?style=flat-square" alt="Other">

---

## Paper List

### Other Surveys

* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Trustworthiness in Retrieval-Augmented Generation Systems: A Survey](https://arxiv.org/abs/2409.10102)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Towards Trustworthy Retrieval Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2502.06872)
* ![PCDS 2025](https://img.shields.io/badge/PCDS-2025-6E7781?style=flat-square) [Retrieval-Augmented Generation: A Survey of Security Challenges and Countermeasures](https://doi.org/10.1109/PCDS65695.2025.00037)
* ![AITest 2025](https://img.shields.io/badge/AITest-2025-6E7781?style=flat-square) [Surveying the RAG Attack Surface and Defenses: Protecting Sensitive Company Data](https://doi.org/10.1109/AITest66680.2025.00015)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Recent Advances in Attack and Defense Approaches of Large Language Models](https://arxiv.org/abs/2409.03274)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG](https://arxiv.org/abs/2501.09136)

### Attack Taxonomy

#### Privacy Attacks

* ![ICISSP 2025](https://img.shields.io/badge/ICISSP-2025-6E7781?style=flat-square) [Is My Data in Your Retrieval Database? Membership Inference Attacks Against Retrieval Augmented Generation](https://doi.org/10.5220/0013108300003899)
* ![WWW 2025](https://img.shields.io/badge/WWW-2025-D6336C?style=flat-square) [Mask-Based Membership Inference Attacks for Retrieval-Augmented Generation](https://doi.org/10.1145/3696410.3714771)
* ![ICASSP 2025](https://img.shields.io/badge/ICASSP-2025-6E7781?style=flat-square) [Generating Is Believing: Membership Inference Attacks Against Retrieval-Augmented Generation](https://doi.org/10.1109/ICASSP49660.2025.10889013)
* ![Science China Information Sciences 2025](https://img.shields.io/badge/Science_China_Information_Sciences-2025-6E7781?style=flat-square) [RAG-Leaks: Difficulty-Calibrated Membership Inference Attacks on Retrieval-Augmented Generation](https://doi.org/10.1007/s11432-024-4441-4)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Feedback-Guided Extraction of Knowledge Base from Retrieval-Augmented LLM Applications](https://arxiv.org/abs/2411.14110)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Follow My Instruction and Spill the Beans: Scalable Data Extraction from Retrieval-Augmented Generation Systems](https://openreview.net/search?term=Follow%20My%20Instruction%20and%20Spill%20the%20Beans)
* ![Findings of ACL 2024](https://img.shields.io/badge/Findings_of_ACL-2024-D9480F?style=flat-square) [The Good and the Bad: Exploring Privacy Issues in Retrieval-Augmented Generation (RAG)](https://aclanthology.org/2024.findings-acl.267/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Fine-Grained Privacy Extraction from Retrieval-Augmented Generation Systems via Knowledge Asymmetry Exploitation](https://arxiv.org/abs/2507.23229)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Data Extraction Attacks in Retrieval-Augmented Generation via Backdoors](https://arxiv.org/abs/2411.01705)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [ConfusedPilot: Confused Deputy Risks in RAG-Based LLMs](https://arxiv.org/abs/2408.04870)
* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems](https://openreview.net/search?term=Silent%20Leaks%3A%20Implicit%20Knowledge%20Extraction%20Attack%20on%20RAG%20Systems)

#### Accuracy Attacks

* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [The RAG Paradox: A Black-Box Attack Exploiting Unintentional Vulnerabilities in Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.findings-emnlp.1291/)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [RIPRAG: Hack a Black-Box Retrieval-Augmented Generation Question-Answering System with Reinforcement Learning](https://arxiv.org/abs/2510.10008)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [One Shot Dominance: Knowledge Poisoning Attack on Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2505.11548)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Does Vec2Text Pose a New Corpus Poisoning Threat?](https://arxiv.org/abs/2410.06628)
* ![USENIX Security 2025](https://img.shields.io/badge/USENIX_Security-2025-24292F?style=flat-square) [Topic-FlipRAG: Topic-Orientated Adversarial Opinion Manipulation Attacks to Retrieval-Augmented Generation Models](https://arxiv.org/abs/2502.01386)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [CPA-RAG: Covert Poisoning Attacks on Retrieval-Augmented Generation in Large Language Models](https://arxiv.org/abs/2505.19864)
* ![Findings of EMNLP 2024](https://img.shields.io/badge/Findings_of_EMNLP-2024-F08C00?style=flat-square) [Typos that Broke the RAG's Back: Genetic Attack on RAG Pipeline by Simulating Documents in the Wild via Low-Level Perturbations](https://aclanthology.org/2024.findings-emnlp.161/)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [The Silent Saboteur: Imperceptible Adversarial Attacks Against Black-Box Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.findings-acl.717/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact Checking](https://arxiv.org/abs/2510.13842)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [Black-Box Opinion Manipulation Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2407.13757)
* ![ECIR 2025](https://img.shields.io/badge/ECIR-2025-D6336C?style=flat-square) [Poison-RAG: Adversarial Data Poisoning Attacks on Retrieval-Augmented Generation in Recommender Systems](https://doi.org/10.1007/978-3-031-88717-8_18)
* ![USENIX Security 2025](https://img.shields.io/badge/USENIX_Security-2025-24292F?style=flat-square) [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2402.07867)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Corpus Poisoning via Approximate Greedy Gradient Descent](https://aclanthology.org/2025.findings-acl.222/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PoisonCraft: Practical Poisoning of Retrieval-Augmented Generation for Large Language Models](https://arxiv.org/abs/2505.06579)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Eyes-on-Me: Scalable RAG Poisoning Through Transferable Attention-Steering Attractors](https://arxiv.org/abs/2510.00586)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Token-Level Precise Attack on RAG: Searching for the Best Alternatives to Mislead Generation](https://arxiv.org/abs/2508.03110)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Joint-GCG: Unified Gradient-Based Poisoning Attacks on Retrieval-Augmented Generation Systems](https://arxiv.org/abs/2506.06151)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Hoist with His Own Petard: Inducing Guardrails to Facilitate Denial-of-Service Attacks on Retrieval-Augmented Generation of LLMs](https://arxiv.org/abs/2504.21680)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [On the Vulnerability of Applying Retrieval-Augmented Generation Within Knowledge-Intensive Application Domains](https://arxiv.org/abs/2409.17275)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Adversarial Decoding: Generating Readable Documents for Adversarial Objectives](https://arxiv.org/abs/2410.02163)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Phantom: General Backdoor Attacks on Retrieval Augmented Language Generation](https://arxiv.org/abs/2405.20485)
* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [AIP: Subverting Retrieval-Augmented Generation via Adversarial Instructional Prompt](https://aclanthology.org/2025.emnlp-main.801/)
* ![SIGIR 2025](https://img.shields.io/badge/SIGIR-2025-D6336C?style=flat-square) [PR-Attack: Coordinated Prompt-RAG Attacks on Retrieval-Augmented Generation in Large Language Models via Bilevel Optimization](https://doi.org/10.1145/3726302.3730058)
* ![Arxiv 2024](https://img.shields.io/badge/Arxiv-2024-B31B1B?style=flat-square) [TrojanRAG: Retrieval-Augmented Generation Can Be Backdoor Driver in Large Language Models](https://arxiv.org/abs/2405.13401)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Can We Trust Embodied Agents? Exploring Backdoor Attacks Against Embodied LLM-Based Decision-Making Systems](https://openreview.net/forum?id=S1Bv3068Xt)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [AgentPoison: Red-Teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://openreview.net/forum?id=Y841BRW9rY)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents](https://arxiv.org/abs/2503.16248)
* ![AISec 2024](https://img.shields.io/badge/AISec-2024-24292F?style=flat-square) [Neural Exec: Learning (and Learning from) Execution Triggers for Prompt Injection Attacks](https://doi.org/10.1145/3689932.3694764)
* ![Findings of IJCNLP-AACL 2025](https://img.shields.io/badge/Findings_of_IJCNLP--AACL-2025-0B7285?style=flat-square) [Illusions of Relevance: Arbitrary Content Injection Attacks Deceive Retrievers, Rerankers, and LLM Judges](https://aclanthology.org/2025.findings-ijcnlp.66/)
* ![EMNLP 2024](https://img.shields.io/badge/EMNLP-2024-F08C00?style=flat-square) [Glue Pizza and Eat Rocks—Exploiting Vulnerabilities in Retrieval-Augmented Generative Models](https://aclanthology.org/2024.emnlp-main.96/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [UniC-RAG: Universal Knowledge Corruption Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2508.18652)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Tricking Retrievers with Influential Tokens: An Efficient Black-Box Corpus Poisoning Attack](https://arxiv.org/abs/2503.21315)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [NeuroGenPoisoning: Neuron-Guided Attacks on Retrieval-Augmented Generation of LLM via Genetic Optimization of External Knowledge](https://openreview.net/search?term=NeuroGenPoisoning%3A%20Neuron-Guided%20Attacks%20on%20Retrieval-Augmented%20Generation%20of%20LLM%20via%20Genetic%20Optimization%20of%20External%20Knowledge)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation](https://openreview.net/search?term=Reranker%20Helps%2C%20but%20Not%20Enough%3A%20Towards%20Strong%20Poisoning%20Attacks%20Against%20Retrieval-Augmented%20Generation)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) ["Someone Hid It!": Query-Agnostic Black-Box Attacks on LLM-Based Retrieval](https://openreview.net/search?term=Someone%20Hid%20It%21%3A%20Query-Agnostic%20Black-Box%20Attacks%20on%20LLM-Based%20Retrieval)

#### Fairness Attacks

* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [Your RAG Is Unfair: Exposing Fairness Vulnerabilities in Retrieval-Augmented Generation via Backdoor Attacks](https://aclanthology.org/2025.emnlp-main.804/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Bias Amplification in RAG: Poisoning Knowledge Retrieval to Steer LLMs](https://arxiv.org/abs/2506.11415)

---

### Defense Taxonomy

#### Retrieval-Stage Defenses

##### Robust Retrieval

* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [Collapse of Dense Retrievers: Short, Early, and Literal Biases Outranking Factual Evidence](https://arxiv.org/abs/2503.05037)
* ![UC Berkeley Tech Report 2024](https://img.shields.io/badge/UC_Berkeley_Tech_Report-2024-6E7781?style=flat-square) [Advancing Robust and Aligned Measures of Semantic Similarity in Large Language Models](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2024/EECS-2024-84.html)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [What External Knowledge Is Preferred by LLMs? Characterizing and Exploring Chain of Evidence in Imperfect Context for Multi-Hop QA](https://arxiv.org/abs/2412.12632)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [RAGRank: Using PageRank to Counter Poisoning in CTI LLM Pipelines](https://arxiv.org/abs/2510.20768)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [SeCon-RAG: A Two-Stage Semantic Filtering and Conflict-Free Framework for Trustworthy RAG](https://arxiv.org/abs/2510.09710)
* ![OPTIM-ACEMP 2025](https://img.shields.io/badge/OPTIM--ACEMP-2025-6E7781?style=flat-square) [Disrupting Large Language Models with Hidden Prompt Injection Attacks Embedded in HTML Pages](https://doi.org/10.1109/OPTIM-ACEMP62776.2025.11075247)
* ![IEEE 2024](https://img.shields.io/badge/IEEE-2024-6E7781?style=flat-square) [DeRAG: Decentralized Multi-Source RAG System with Optimized Pyth Network](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=DeRAG%20Decentralized%20Multi-Source%20RAG%20System)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Exposing Citation Vulnerabilities in Generative Engines](https://arxiv.org/abs/2510.06823)
* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [Micro-Macro Retrieval: Reducing Long-Form Hallucination in Large Language Models](https://openreview.net/search?term=Micro-Macro%20Retrieval%3A%20Reducing%20Long-Form%20Hallucination%20in%20Large%20Language%20Models)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [ParisKV: Fast and Drift-Robust KV-Cache Retrieval for Long-Context LLMs](https://openreview.net/search?term=ParisKV%3A%20Fast%20and%20Drift-Robust%20KV-Cache%20Retrieval%20for%20Long-Context%20LLMs)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [Towards Robust Uncertainty Calibration for Composed Image Retrieval](https://openreview.net/search?term=Towards%20Robust%20Uncertainty%20Calibration%20for%20Composed%20Image%20Retrieval)
* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [Robust Test-time Video-Text Retrieval: Benchmarking and Adapting for Query Shifts](https://openreview.net/search?term=Robust%20Test-time%20Video-Text%20Retrieval%3A%20Benchmarking%20and%20Adapting%20for%20Query%20Shifts)

##### Robust Training for Retrievers

* ![NAACL 2021](https://img.shields.io/badge/NAACL-2021-0CA678?style=flat-square) [RocketQA: An Optimized Training Approach to Dense Passage Retrieval for Open-Domain Question Answering](https://aclanthology.org/2021.naacl-main.466/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Hard Negatives, Hard Lessons: Revisiting Training Data Quality for Robust Information Retrieval with LLMs](https://arxiv.org/abs/2505.16967)
* ![Arxiv 2023](https://img.shields.io/badge/Arxiv-2023-B31B1B?style=flat-square) [Typo-Robust Representation Learning for Dense Retrieval](https://arxiv.org/abs/2306.10348)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Learning with Admissibility: Robust Fuzzy Hashing for Cross-Modal Retrieval with Noisy Labels](https://openreview.net/search?term=Learning%20with%20Admissibility%3A%20Robust%20Fuzzy%20Hashing%20for%20Cross-Modal%20Retrieval%20with%20Noisy%20Labels)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Robust Self-reflective Hashing for Cross-modal Retrieval with Noisy Label](https://openreview.net/search?term=Robust%20Self-reflective%20Hashing%20for%20Cross-modal%20Retrieval%20with%20Noisy%20Label)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Robust Cross-Modal Retrieval via Generative Semantic Refinement and Exclusion-Guided Adaptation](https://openreview.net/search?term=Robust%20Cross-Modal%20Retrieval%20via%20Generative%20Semantic%20Refinement%20and%20Exclusion-Guided%20Adaptation)

#### Reranking-Stage Defenses

* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [GRADA: Graph-Based Reranking Against Adversarial Documents Attack](https://aclanthology.org/2025.emnlp-main.1132/)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Rethinking the Reranker: Boundary-Aware Evidence Selection for Robust Retrieval-Augmented Generation](https://openreview.net/search?term=Rethinking%20the%20Reranker%3A%20Boundary-Aware%20Evidence%20Selection%20for%20Robust%20Retrieval-Augmented%20Generation)

#### Generation-Stage Defenses

##### Proactive Defenses: Filtering

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [TrustRAG: Enhancing Robustness and Trustworthiness in Retrieval-Augmented Generation](https://arxiv.org/abs/2501.00879)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Rescuing the Unpoisoned: Efficient Defense Against Knowledge Corruption Attacks on RAG Systems](https://arxiv.org/abs/2511.01268)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Secure Retrieval-Augmented Generation Against Poisoning Attacks](https://arxiv.org/abs/2510.25025)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [ReliabilityRAG: Effective and Provably Robust Defense for RAG-Based Web Search](https://openreview.net/search?term=ReliabilityRAG)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Through the Stealth Lens: Rethinking Attacks and Defenses in RAG](https://arxiv.org/abs/2506.04390)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Safeguarding RAG Pipelines with GMTP: A Gradient-Based Masked Token Probability Method for Poisoned Document Detection](https://aclanthology.org/2025.findings-acl.1263/)
* ![EMNLP 2025](https://img.shields.io/badge/EMNLP-2025-F08C00?style=flat-square) [Retrieval-Augmented Generation with Estimation of Source Reliability](https://aclanthology.org/2025.emnlp-main.1738/)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Provence: Efficient and Robust Context Pruning for Retrieval-Augmented Generation](https://openreview.net/search?term=Provence%3A%20Efficient%20and%20Robust%20Context%20Pruning%20for%20Retrieval-Augmented%20Generation)

##### Proactive Defenses: Detection

* ![Findings of EMNLP 2025](https://img.shields.io/badge/Findings_of_EMNLP-2025-F08C00?style=flat-square) [RevPRAG: Revealing Poisoning Attacks in Retrieval-Augmented Generation Through LLM Activation Analysis](https://aclanthology.org/2025.findings-emnlp.698/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PIShield: Detecting Prompt Injection Attacks via Intrinsic LLM Features](https://arxiv.org/abs/2510.14005)
* ![SaTML 2025](https://img.shields.io/badge/SaTML-2025-24292F?style=flat-square) [Get My Drift? Catching LLM Task Drift with Activation Deltas](https://doi.org/10.1109/SaTML64287.2025.00011)
* ![Findings of NAACL 2024](https://img.shields.io/badge/Findings_of_NAACL-2024-0CA678?style=flat-square) [Why So Gullible? Enhancing the Robustness of Retrieval-Augmented Models Against Counterfactual Noise](https://aclanthology.org/2024.findings-naacl.159/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PromptArmor: Simple Yet Effective Prompt Injection Defenses](https://arxiv.org/abs/2507.15219)
* ![Arxiv 2023](https://img.shields.io/badge/Arxiv-2023-B31B1B?style=flat-square) [Detecting Language Model Attacks with Perplexity](https://arxiv.org/abs/2308.14132)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability](https://openreview.net/search?term=ReDeEP%3A%20Detecting%20Hallucination%20in%20Retrieval-Augmented%20Generation%20via%20Mechanistic%20Interpretability)
* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [LUMINA: Detecting Hallucinations in RAG System with Context–Knowledge Signals](https://openreview.net/search?term=LUMINA%3A%20Detecting%20Hallucinations%20in%20RAG%20System%20with%20Context%E2%80%93Knowledge%20Signals)

##### Passive Defenses: Robust Reasoning and Generation

* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Certifiably Robust RAG Against Retrieval Corruption](https://arxiv.org/abs/2405.15556)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Retrieval Is Not Enough: Enhancing RAG Through Test-Time Critique and Optimization](https://openreview.net/search?term=Retrieval%20Is%20Not%20Enough%20Enhancing%20RAG)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [Astute RAG: Overcoming Imperfect Retrieval Augmentation and Knowledge Conflicts for Large Language Models](https://aclanthology.org/2025.acl-long.1476/)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [After Retrieval, Before Generation: Enhancing the Trustworthiness of Large Language Models in Retrieval-Augmented Generation](https://arxiv.org/abs/2505.17118)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Rethinking All Evidence: Enhancing Trustworthy Retrieval-Augmented Generation via Conflict-Driven Summarization](https://arxiv.org/abs/2507.01281)
* ![Neurocomputing 2026](https://img.shields.io/badge/Neurocomputing-2026-6E7781?style=flat-square) [ICR: A Framework for Resolving Knowledge Conflicts in Retrieval-Augmented Generation](https://doi.org/10.1016/j.neucom.2025.132139)
* ![Findings of ACL 2025](https://img.shields.io/badge/Findings_of_ACL-2025-D9480F?style=flat-square) [Making RALM Robust to Irrelevant Contexts via Layer Knowledge-Guided Attention](https://aclanthology.org/2025.findings-acl.188/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [ControlNet: A Firewall for RAG-Based LLM Systems](https://arxiv.org/abs/2504.09593)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Scalable Defense Against In-the-Wild Jailbreaking Attacks with Safety Context Retrieval](https://arxiv.org/abs/2505.15753)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation](https://openreview.net/forum?id=CyUq9D99vE)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [SPARK: Adaptive Parametric Knowledge Participation for Faithful Retrieval-Augmented Generation](https://arxiv.org/abs/2606.27786)

##### Passive Defenses: Robust Training for Generators

* ![ICLR 2024](https://img.shields.io/badge/ICLR-2024-2DA44E?style=flat-square) [Making Retrieval-Augmented Language Models Robust to Irrelevant Context](https://openreview.net/forum?id=ZS4m74kZpH)
* ![ACL 2024](https://img.shields.io/badge/ACL-2024-D9480F?style=flat-square) [Enhancing Noise Robustness of Retrieval-Augmented Language Models with Adaptive Adversarial Training](https://aclanthology.org/2024.acl-long.540/)
* ![SIGIR 2025](https://img.shields.io/badge/SIGIR-2025-D6336C?style=flat-square) [Robust Fine-Tuning for Retrieval-Augmented Generation Against Retrieval Defects](https://doi.org/10.1145/3726302.3730078)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [RPO: Retrieval Preference Optimization for Robust Retrieval-Augmented Generation](https://aclanthology.org/2025.acl-long.261/)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [To Trust or Not to Trust? Enhancing Large Language Models' Situated Faithfulness to External Contexts](https://openreview.net/search?term=To%20Trust%20or%20Not%20to%20Trust)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [InstructRAG: Instructing Retrieval-Augmented Generation via Self-Synthesized Rationales](https://openreview.net/forum?id=4at3O4z8dB)
* ![ICML 2026](https://img.shields.io/badge/ICML-2026-1F6FEB?style=flat-square) [Train for Truth, Keep the Skills: Binary Retrieval-Augmented Reward Mitigates Hallucinations](https://openreview.net/search?term=Train%20for%20Truth%2C%20Keep%20the%20Skills%3A%20Binary%20Retrieval-Augmented%20Reward%20Mitigates%20Hallucinations)

#### Traceback / Attribution Defenses

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Who Taught the Lie? Responsibility Attribution for Poisoned Knowledge in Retrieval-Augmented Generation](https://arxiv.org/abs/2509.13772)
* ![WWW 2025](https://img.shields.io/badge/WWW-2025-D6336C?style=flat-square) [Traceback of Poisoning Attacks to Retrieval-Augmented Generation](https://doi.org/10.1145/3696410.3714756)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [ContextCite: Attributing Model Generation to Context](https://openreview.net/forum?id=RSrB03W6XK)
* ![USENIX Security 2025](https://img.shields.io/badge/USENIX_Security-2025-24292F?style=flat-square) [TracLLM: A Generic Framework for Attributing Long-Context LLMs](https://arxiv.org/abs/2506.04202)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [AttnTrace: Contextual Attribution of Prompt Injection and Knowledge Corruption](https://arxiv.org/abs/2508.03793)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [WARD: Provable RAG Dataset Inference via LLM Watermarks](https://arxiv.org/abs/2410.03537)

---

### Benchmarking and Evaluation

* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [SafeRAG: Benchmarking Security in Retrieval-Augmented Generation of Large Language Model](https://aclanthology.org/2025.acl-long.230/)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Benchmarking Poisoning Attacks Against Retrieval-Augmented Generation](https://arxiv.org/abs/2505.18543)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [PoisonArena: Uncovering Competing Poisoning Attacks in Retrieval-Augmented Generation](https://arxiv.org/abs/2505.12574)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [EmoRAG: Evaluating RAG Robustness to Symbolic Perturbations](https://arxiv.org/abs/2512.01335)
* ![ACL 2025](https://img.shields.io/badge/ACL-2025-D9480F?style=flat-square) [KnowShiftQA: How Robust Are RAG Systems When Textbook Knowledge Shifts in K-12 Education?](https://aclanthology.org/2025.acl-short.16/)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [URAG: A Benchmark for Uncertainty Quantification in Retrieval-Augmented Large Language Models](https://arxiv.org/abs/2603.19281)
* ![COLING 2025](https://img.shields.io/badge/COLING-2025-5C940D?style=flat-square) [Does RAG Introduce Unfairness in LLMs? Evaluating Fairness in Retrieval-Augmented Generation Systems](https://aclanthology.org/2025.coling-main.669/)
* ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-8250DF?style=flat-square) [Worse than Zero-shot? A Fact-Checking Dataset for Evaluating the Robustness of RAG Against Misleading Retrievals](https://openreview.net/search?term=Worse%20than%20Zero-shot%3F%20A%20Fact-Checking%20Dataset%20for%20Evaluating%20the%20Robustness%20of%20RAG%20Against%20Misleading%20Retrievals)

---

### Explainability for RAG Robustness

#### Attribution Explanations

* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [ContextCite: Attributing Model Generation to Context](https://openreview.net/forum?id=RSrB03W6XK)
* ![ACL 2024](https://img.shields.io/badge/ACL-2024-D9480F?style=flat-square) [Blinded by Generated Contexts: How Language Models Merge Generated and Retrieved Contexts When Knowledge Conflicts?](https://aclanthology.org/2024.acl-long.337/)

#### Mechanistic Explanations

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Analysing the Residual Stream of Language Models Under Knowledge Conflicts](https://arxiv.org/abs/2410.16090)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability](https://openreview.net/search?term=ReDeEP%3A%20Detecting%20Hallucination%20in%20Retrieval-Augmented%20Generation%20via%20Mechanistic%20Interpretability)

#### Structural Explanations

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [What External Knowledge Is Preferred by LLMs? Characterizing and Exploring Chain of Evidence in Imperfect Context for Multi-Hop QA](https://arxiv.org/abs/2412.12632)
* ![ACL 2024](https://img.shields.io/badge/ACL-2024-D9480F?style=flat-square) [Blinded by Generated Contexts: How Language Models Merge Generated and Retrieved Contexts When Knowledge Conflicts?](https://aclanthology.org/2024.acl-long.337/)

#### System-Level Explanations

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Information Retrieval Induced Safety Degradation in AI Agents](https://arxiv.org/abs/2505.14215)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Safety Devolution in AI Agents](https://openreview.net/search?term=Safety%20Devolution%20in%20AI%20Agents)

---

### Emerging RAG Architectures and Applications

#### GraphRAG

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [GraphRAG Under Fire](https://arxiv.org/abs/2501.14050)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [RAG Safety: Exploring Knowledge Poisoning Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2507.08862)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [A Few Words Can Distort Graphs: Knowledge Poisoning Attacks on Graph-Based Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2508.04276)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Exposing Privacy Risks in Graph Retrieval-Augmented Generation](https://arxiv.org/abs/2508.17222)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Query-Efficient Agentic Graph Extraction Attacks on GraphRAG Systems](https://arxiv.org/abs/2601.14662)
* ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-8250DF?style=flat-square) [When Poison Meets Structure: Topology-based Defense against Poisoning Attack on Graph-based Retrieval-Augmented Generation](https://openreview.net/search?term=When%20Poison%20Meets%20Structure%3A%20Topology-based%20Defense%20against%20Poisoning%20Attack%20on%20Graph-based%20Retrieval-Augmented%20Generation)

#### Multimodal RAG

* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Spa-VLM: Stealthy Poisoning Attacks on RAG-Based VLM](https://arxiv.org/abs/2505.23828)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [MM-PoisonRAG: Disrupting Multimodal RAG with Local and Global Poisoning Attacks](https://arxiv.org/abs/2502.17832)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Do Multimodal RAG Systems Leak Data? A Comprehensive Evaluation of Membership Inference and Image Caption Retrieval Attacks](https://arxiv.org/abs/2601.17644)
* ![ICML 2025](https://img.shields.io/badge/ICML-2025-1F6FEB?style=flat-square) [PoisonedEye: Knowledge Poisoning Attack on Retrieval-Augmented Generation based Large Vision-Language Models](https://openreview.net/search?term=PoisonedEye%3A%20Knowledge%20Poisoning%20Attack%20on%20Retrieval-Augmented%20Generation%20based%20Large%20Vision-Language%20Models)
* ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-8250DF?style=flat-square) [Train-free Data Poisoning Attack against Retrieval-augmented Diffusion Models](https://openreview.net/search?term=Train-free%20Data%20Poisoning%20Attack%20against%20Retrieval-augmented%20Diffusion%20Models)

#### Agentic and Tool-Augmented RAG

* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [AgentPoison: Red-Teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://openreview.net/forum?id=Y841BRW9rY)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Memory Injection Attacks on LLM Agents via Query-Only Interaction](https://openreview.net/search?term=Memory%20Injection%20Attacks%20on%20LLM%20Agents)
* ![Arxiv 2025](https://img.shields.io/badge/Arxiv-2025-B31B1B?style=flat-square) [Prompt Injection Attack to Tool Selection in LLM Agents](https://arxiv.org/abs/2504.19793)
* ![Findings of ACL 2024](https://img.shields.io/badge/Findings_of_ACL-2024-D9480F?style=flat-square) [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://aclanthology.org/2024.findings-acl.624/)
* ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-8250DF?style=flat-square) [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://openreview.net/forum?id=bKf6TiJ8L4)
* ![EMNLP (Demo) 2025](https://img.shields.io/badge/EMNLP_%28Demo%29-2025-F08C00?style=flat-square) [The Dangers of Indirect Prompt Injection Attacks on LLM-Based Autonomous Web Navigation Agents: A Demonstration](https://aclanthology.org/2025.emnlp-demos.55/)
* ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-2DA44E?style=flat-square) [Can We Trust Embodied Agents? Exploring Backdoor Attacks Against Embodied LLM-Based Decision-Making Systems](https://openreview.net/forum?id=S1Bv3068Xt)
* ![Arxiv 2026](https://img.shields.io/badge/Arxiv-2026-B31B1B?style=flat-square) [Relevance as a Vulnerability: How Web Retrieval Degrades Safety Alignment in LLM Agents](https://arxiv.org/abs/2605.29224)

#### Retrieval-Augmented Models Beyond Text Generation

* ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-2DA44E?style=flat-square) [RAEE: A Robust Retrieval-Augmented Early Exit Framework for Efficient Inference](https://openreview.net/search?term=RAEE%3A%20A%20Robust%20Retrieval-Augmented%20Early%20Exit%20Framework%20for%20Efficient%20Inference)
* ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-8250DF?style=flat-square) [RAGBoost: Robust Tabular Learning via Retrieval-Augmented and Ancillary-Guided Gradient Boosting](https://openreview.net/search?term=RAGBoost%3A%20Robust%20Tabular%20Learning%20via%20Retrieval-Augmented%20and%20Ancillary-Guided%20Gradient%20Boosting)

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
