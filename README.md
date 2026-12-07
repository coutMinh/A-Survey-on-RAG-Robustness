# A Survey on RAG Robustness [![Awesome](https://awesome.re/badge.svg)](https://github.com/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#license) ![](https://img.shields.io/badge/PRs-Welcome-red)

> This repository collects papers on the **robustness of Retrieval-Augmented Generation (RAG)** systems.

Welcome to recommend missing papers through **Issues** or **Pull Requests**.

---

## News

- **2026-08**: Paper accepted to **Findings of EMNLP 2026**.
- **2026-03**: Repository initialized for **A Survey on RAG Robustness**.

---

## Content

- [📖 About](#about)
- [📜 Paper list](#paper-list)
- [⚔️ Attack Taxonomy](#attack-taxonomy)
- [🛡️ Defense Taxonomy](#defense-taxonomy)
- [📊 Benchmarking and Evaluation](#benchmarking-and-evaluation)
- [🔍 Explainability for RAG Robustness](#explainability-for-rag-robustness)
- [🚀 Emerging RAG Architectures and Applications](#emerging-rag-architectures-and-applications)
- [🔗 Contribution](#contribution)
- [📎 Citation](#citation)
- [⚖️ License](#license)

---

## About

This repository maintains a paper list on **robustness of RAG**: attack objectives, attack surfaces, defenses, evaluation, and emerging settings.

---

## Paper list

### Other Surveys

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2409.10102)] Trustworthiness in Retrieval-Augmented Generation Systems: A Survey. *Arxiv 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2502.06872)] Towards Trustworthy Retrieval Augmented Generation for Large Language Models: A Survey. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1109/PCDS65695.2025.00037)] Retrieval-Augmented Generation: A Survey of Security Challenges and Countermeasures. *PCDS 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1109/AITest66680.2025.00015)] Surveying the RAG Attack Surface and Defenses: Protecting Sensitive Company Data. *AITest 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2409.03274)] Recent Advances in Attack and Defense Approaches of Large Language Models. *Arxiv 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2501.09136)] Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG. *Arxiv 2026*

### Attack Taxonomy

#### Privacy Attacks

* [[<ins>arxiv</ins>](https://doi.org/10.5220/0013108300003899)] Is My Data in Your Retrieval Database? Membership Inference Attacks Against Retrieval Augmented Generation. *ICISSP 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1145/3696410.3714771)] Mask-Based Membership Inference Attacks for Retrieval-Augmented Generation. *WWW 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1109/ICASSP49660.2025.10889013)] Generating Is Believing: Membership Inference Attacks Against Retrieval-Augmented Generation. *ICASSP 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1007/s11432-024-4441-4)] RAG-Leaks: Difficulty-Calibrated Membership Inference Attacks on Retrieval-Augmented Generation. *Science China Information Sciences 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2411.14110)] Feedback-Guided Extraction of Knowledge Base from Retrieval-Augmented LLM Applications. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://openreview.net/search?term=Follow%20My%20Instruction%20and%20Spill%20the%20Beans)] Follow My Instruction and Spill the Beans: Scalable Data Extraction from Retrieval-Augmented Generation Systems. *ICLR 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.findings-acl.267/)] The Good and the Bad: Exploring Privacy Issues in Retrieval-Augmented Generation (RAG). *Findings of ACL 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2507.23229)] Fine-Grained Privacy Extraction from Retrieval-Augmented Generation Systems via Knowledge Asymmetry Exploitation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2411.01705)] Data Extraction Attacks in Retrieval-Augmented Generation via Backdoors. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2408.04870)] ConfusedPilot: Confused Deputy Risks in RAG-Based LLMs. *Arxiv 2024*
* [[<ins>ICLR'26</ins>](https://openreview.net/search?term=Silent%20Leaks%3A%20Implicit%20Knowledge%20Extraction%20Attack%20on%20RAG%20Systems)] Silent Leaks: Implicit Knowledge Extraction Attack on RAG Systems. *ICLR 2026*

#### Accuracy Attacks

* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-emnlp.1291/)] The RAG Paradox: A Black-Box Attack Exploiting Unintentional Vulnerabilities in Retrieval-Augmented Generation Systems. *Findings of EMNLP 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.10008)] RIPRAG: Hack a Black-Box Retrieval-Augmented Generation Question-Answering System with Reinforcement Learning. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.11548)] One Shot Dominance: Knowledge Poisoning Attack on Retrieval-Augmented Generation Systems. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2410.06628)] Does Vec2Text Pose a New Corpus Poisoning Threat? *Arxiv 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2502.01386)] Topic-FlipRAG: Topic-Orientated Adversarial Opinion Manipulation Attacks to Retrieval-Augmented Generation Models. *USENIX Security 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.19864)] CPA-RAG: Covert Poisoning Attacks on Retrieval-Augmented Generation in Large Language Models. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.findings-emnlp.161/)] Typos that Broke the RAG's Back: Genetic Attack on RAG Pipeline by Simulating Documents in the Wild via Low-Level Perturbations. *Findings of EMNLP 2024*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-acl.717/)] The Silent Saboteur: Imperceptible Adversarial Attacks Against Black-Box Retrieval-Augmented Generation Systems. *Findings of ACL 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.13842)] ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact Checking. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2407.13757)] Black-Box Opinion Manipulation Attacks to Retrieval-Augmented Generation of Large Language Models. *Arxiv 2024*
* [[<ins>arxiv</ins>](https://doi.org/10.1007/978-3-031-88717-8_18)] Poison-RAG: Adversarial Data Poisoning Attacks on Retrieval-Augmented Generation in Recommender Systems. *ECIR 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2402.07867)] PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models. *USENIX Security 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-acl.222/)] Corpus Poisoning via Approximate Greedy Gradient Descent. *Findings of ACL 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.06579)] PoisonCraft: Practical Poisoning of Retrieval-Augmented Generation for Large Language Models. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.00586)] Eyes-on-Me: Scalable RAG Poisoning Through Transferable Attention-Steering Attractors. *ICML 2026*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2508.03110)] Token-Level Precise Attack on RAG: Searching for the Best Alternatives to Mislead Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2506.06151)] Joint-GCG: Unified Gradient-Based Poisoning Attacks on Retrieval-Augmented Generation Systems. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2504.21680)] Hoist with His Own Petard: Inducing Guardrails to Facilitate Denial-of-Service Attacks on Retrieval-Augmented Generation of LLMs. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2409.17275)] On the Vulnerability of Applying Retrieval-Augmented Generation Within Knowledge-Intensive Application Domains. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2410.02163)] Adversarial Decoding: Generating Readable Documents for Adversarial Objectives. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2405.20485)] Phantom: General Backdoor Attacks on Retrieval Augmented Language Generation. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.emnlp-main.801/)] AIP: Subverting Retrieval-Augmented Generation via Adversarial Instructional Prompt. *EMNLP 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1145/3726302.3730058)] PR-Attack: Coordinated Prompt-RAG Attacks on Retrieval-Augmented Generation in Large Language Models via Bilevel Optimization. *SIGIR 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2405.13401)] TrojanRAG: Retrieval-Augmented Generation Can Be Backdoor Driver in Large Language Models. *Arxiv 2024*
* [[<ins>arxiv</ins>](https://openreview.net/forum?id=S1Bv3068Xt)] Can We Trust Embodied Agents? Exploring Backdoor Attacks Against Embodied LLM-Based Decision-Making Systems. *ICLR 2025*
* [[<ins>arxiv</ins>](https://openreview.net/forum?id=Y841BRW9rY)] AgentPoison: Red-Teaming LLM Agents via Poisoning Memory or Knowledge Bases. *NeurIPS 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2503.16248)] Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1145/3689932.3694764)] Neural Exec: Learning (and Learning from) Execution Triggers for Prompt Injection Attacks. *AISec 2024*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-ijcnlp.66/)] Illusions of Relevance: Arbitrary Content Injection Attacks Deceive Retrievers, Rerankers, and LLM Judges. *Findings of IJCNLP-AACL 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.emnlp-main.96/)] Glue Pizza and Eat Rocks—Exploiting Vulnerabilities in Retrieval-Augmented Generative Models. *EMNLP 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2508.18652)] UniC-RAG: Universal Knowledge Corruption Attacks to Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2503.21315)] Tricking Retrievers with Influential Tokens: An Efficient Black-Box Corpus Poisoning Attack. *Arxiv 2025*
* [[<ins>NeurIPS'25</ins>](https://openreview.net/search?term=NeuroGenPoisoning%3A%20Neuron-Guided%20Attacks%20on%20Retrieval-Augmented%20Generation%20of%20LLM%20via%20Genetic%20Optimization%20of%20External%20Knowledge)] NeuroGenPoisoning: Neuron-Guided Attacks on Retrieval-Augmented Generation of LLM via Genetic Optimization of External Knowledge. *NeurIPS 2025*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Reranker%20Helps%2C%20but%20Not%20Enough%3A%20Towards%20Strong%20Poisoning%20Attacks%20Against%20Retrieval-Augmented%20Generation)] Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation. *ICML 2026*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Someone%20Hid%20It%21%3A%20Query-Agnostic%20Black-Box%20Attacks%20on%20LLM-Based%20Retrieval)] "Someone Hid It!": Query-Agnostic Black-Box Attacks on LLM-Based Retrieval. *ICML 2026*

#### Fairness Attacks

* [[<ins>arxiv</ins>](https://aclanthology.org/2025.emnlp-main.804/)] Your RAG Is Unfair: Exposing Fairness Vulnerabilities in Retrieval-Augmented Generation via Backdoor Attacks. *EMNLP 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2506.11415)] Bias Amplification in RAG: Poisoning Knowledge Retrieval to Steer LLMs. *Arxiv 2025*

---

### Defense Taxonomy

#### Retrieval-Stage Defenses

##### Robust Retrieval

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2503.05037)] Collapse of Dense Retrievers: Short, Early, and Literal Biases Outranking Factual Evidence. *ACL 2025*
* [[<ins>arxiv</ins>](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2024/EECS-2024-84.html)] Advancing Robust and Aligned Measures of Semantic Similarity in Large Language Models. *UC Berkeley Tech Report 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2412.12632)] What External Knowledge Is Preferred by LLMs? Characterizing and Exploring Chain of Evidence in Imperfect Context for Multi-Hop QA. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.20768)] RAGRank: Using PageRank to Counter Poisoning in CTI LLM Pipelines. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.09710)] SeCon-RAG: A Two-Stage Semantic Filtering and Conflict-Free Framework for Trustworthy RAG. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1109/OPTIM-ACEMP62776.2025.11075247)] Disrupting Large Language Models with Hidden Prompt Injection Attacks Embedded in HTML Pages. *OPTIM-ACEMP 2025*
* [[<ins>arxiv</ins>](https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=DeRAG%20Decentralized%20Multi-Source%20RAG%20System)] DeRAG: Decentralized Multi-Source RAG System with Optimized Pyth Network. *IEEE 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.06823)] Exposing Citation Vulnerabilities in Generative Engines. *Arxiv 2026*
* [[<ins>ICLR'26</ins>](https://openreview.net/search?term=Micro-Macro%20Retrieval%3A%20Reducing%20Long-Form%20Hallucination%20in%20Large%20Language%20Models)] Micro-Macro Retrieval: Reducing Long-Form Hallucination in Large Language Models. *ICLR 2026*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=ParisKV%3A%20Fast%20and%20Drift-Robust%20KV-Cache%20Retrieval%20for%20Long-Context%20LLMs)] ParisKV: Fast and Drift-Robust KV-Cache Retrieval for Long-Context LLMs. *ICML 2026*
* [[<ins>NeurIPS'25</ins>](https://openreview.net/search?term=Towards%20Robust%20Uncertainty%20Calibration%20for%20Composed%20Image%20Retrieval)] Towards Robust Uncertainty Calibration for Composed Image Retrieval. *NeurIPS 2025*
* [[<ins>ICLR'26</ins>](https://openreview.net/search?term=Robust%20Test-time%20Video-Text%20Retrieval%3A%20Benchmarking%20and%20Adapting%20for%20Query%20Shifts)] Robust Test-time Video-Text Retrieval: Benchmarking and Adapting for Query Shifts. *ICLR 2026*

##### Robust Training for Retrievers

* [[<ins>arxiv</ins>](https://aclanthology.org/2021.naacl-main.466/)] RocketQA: An Optimized Training Approach to Dense Passage Retrieval for Open-Domain Question Answering. *NAACL 2021*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.16967)] Hard Negatives, Hard Lessons: Revisiting Training Data Quality for Robust Information Retrieval with LLMs. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2306.10348)] Typo-Robust Representation Learning for Dense Retrieval. *Arxiv 2023*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Learning%20with%20Admissibility%3A%20Robust%20Fuzzy%20Hashing%20for%20Cross-Modal%20Retrieval%20with%20Noisy%20Labels)] Learning with Admissibility: Robust Fuzzy Hashing for Cross-Modal Retrieval with Noisy Labels. *ICML 2026*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Robust%20Self-reflective%20Hashing%20for%20Cross-modal%20Retrieval%20with%20Noisy%20Label)] Robust Self-reflective Hashing for Cross-modal Retrieval with Noisy Label. *ICML 2026*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Robust%20Cross-Modal%20Retrieval%20via%20Generative%20Semantic%20Refinement%20and%20Exclusion-Guided%20Adaptation)] Robust Cross-Modal Retrieval via Generative Semantic Refinement and Exclusion-Guided Adaptation. *ICML 2026*

#### Reranking-Stage Defenses

* [[<ins>arxiv</ins>](https://aclanthology.org/2025.emnlp-main.1132/)] GRADA: Graph-Based Reranking Against Adversarial Documents Attack. *EMNLP 2025*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Rethinking%20the%20Reranker%3A%20Boundary-Aware%20Evidence%20Selection%20for%20Robust%20Retrieval-Augmented%20Generation)] Rethinking the Reranker: Boundary-Aware Evidence Selection for Robust Retrieval-Augmented Generation. *ICML 2026*

#### Generation-Stage Defenses

##### Proactive Defenses: Filtering

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2501.00879)] TrustRAG: Enhancing Robustness and Trustworthiness in Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2511.01268)] Rescuing the Unpoisoned: Efficient Defense Against Knowledge Corruption Attacks on RAG Systems. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.25025)] Secure Retrieval-Augmented Generation Against Poisoning Attacks. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://openreview.net/search?term=ReliabilityRAG)] ReliabilityRAG: Effective and Provably Robust Defense for RAG-Based Web Search. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2506.04390)] Through the Stealth Lens: Rethinking Attacks and Defenses in RAG. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-acl.1263/)] Safeguarding RAG Pipelines with GMTP: A Gradient-Based Masked Token Probability Method for Poisoned Document Detection. *Findings of ACL 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.emnlp-main.1738/)] Retrieval-Augmented Generation with Estimation of Source Reliability. *EMNLP 2025*
* [[<ins>ICLR'25</ins>](https://openreview.net/search?term=Provence%3A%20Efficient%20and%20Robust%20Context%20Pruning%20for%20Retrieval-Augmented%20Generation)] Provence: Efficient and Robust Context Pruning for Retrieval-Augmented Generation. *ICLR 2025*

##### Proactive Defenses: Detection

* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-emnlp.698/)] RevPRAG: Revealing Poisoning Attacks in Retrieval-Augmented Generation Through LLM Activation Analysis. *Findings of EMNLP 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2510.14005)] PIShield: Detecting Prompt Injection Attacks via Intrinsic LLM Features. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1109/SaTML64287.2025.00011)] Get My Drift? Catching LLM Task Drift with Activation Deltas. *SaTML 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.findings-naacl.159/)] Why So Gullible? Enhancing the Robustness of Retrieval-Augmented Models Against Counterfactual Noise. *Findings of NAACL 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2507.15219)] PromptArmor: Simple Yet Effective Prompt Injection Defenses. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2308.14132)] Detecting Language Model Attacks with Perplexity. *Arxiv 2023*
* [[<ins>ICLR'25</ins>](https://openreview.net/search?term=ReDeEP%3A%20Detecting%20Hallucination%20in%20Retrieval-Augmented%20Generation%20via%20Mechanistic%20Interpretability)] ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability. *ICLR 2025*
* [[<ins>ICLR'26</ins>](https://openreview.net/search?term=LUMINA%3A%20Detecting%20Hallucinations%20in%20RAG%20System%20with%20Context%E2%80%93Knowledge%20Signals)] LUMINA: Detecting Hallucinations in RAG System with Context–Knowledge Signals. *ICLR 2026*

##### Passive Defenses: Robust Reasoning and Generation

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2405.15556)] Certifiably Robust RAG Against Retrieval Corruption. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://openreview.net/search?term=Retrieval%20Is%20Not%20Enough%20Enhancing%20RAG)] Retrieval Is Not Enough: Enhancing RAG Through Test-Time Critique and Optimization. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.acl-long.1476/)] Astute RAG: Overcoming Imperfect Retrieval Augmentation and Knowledge Conflicts for Large Language Models. *ACL 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.17118)] After Retrieval, Before Generation: Enhancing the Trustworthiness of Large Language Models in Retrieval-Augmented Generation. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2507.01281)] Rethinking All Evidence: Enhancing Trustworthy Retrieval-Augmented Generation via Conflict-Driven Summarization. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1016/j.neucom.2025.132139)] ICR: A Framework for Resolving Knowledge Conflicts in Retrieval-Augmented Generation. *Neurocomputing 2026*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.findings-acl.188/)] Making RALM Robust to Irrelevant Contexts via Layer Knowledge-Guided Attention. *Findings of ACL 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2504.09593)] ControlNet: A Firewall for RAG-Based LLM Systems. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.15753)] Scalable Defense Against In-the-Wild Jailbreaking Attacks with Safety Context Retrieval. *Arxiv 2025*
* [[<ins>NeurIPS'25</ins>](https://openreview.net/forum?id=CyUq9D99vE)] ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation. *NeurIPS 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2606.27786)] SPARK: Adaptive Parametric Knowledge Participation for Faithful Retrieval-Augmented Generation. *Arxiv 2026*

##### Passive Defenses: Robust Training for Generators

* [[<ins>arxiv</ins>](https://openreview.net/forum?id=ZS4m74kZpH)] Making Retrieval-Augmented Language Models Robust to Irrelevant Context. *ICLR 2024*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.acl-long.540/)] Enhancing Noise Robustness of Retrieval-Augmented Language Models with Adaptive Adversarial Training. *ACL 2024*
* [[<ins>arxiv</ins>](https://doi.org/10.1145/3726302.3730078)] Robust Fine-Tuning for Retrieval-Augmented Generation Against Retrieval Defects. *SIGIR 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.acl-long.261/)] RPO: Retrieval Preference Optimization for Robust Retrieval-Augmented Generation. *ACL 2025*
* [[<ins>arxiv</ins>](https://openreview.net/search?term=To%20Trust%20or%20Not%20to%20Trust)] To Trust or Not to Trust? Enhancing Large Language Models' Situated Faithfulness to External Contexts. *ICLR 2025*
* [[<ins>arxiv</ins>](https://openreview.net/forum?id=4at3O4z8dB)] InstructRAG: Instructing Retrieval-Augmented Generation via Self-Synthesized Rationales. *ICLR 2025*
* [[<ins>ICML'26</ins>](https://openreview.net/search?term=Train%20for%20Truth%2C%20Keep%20the%20Skills%3A%20Binary%20Retrieval-Augmented%20Reward%20Mitigates%20Hallucinations)] Train for Truth, Keep the Skills: Binary Retrieval-Augmented Reward Mitigates Hallucinations. *ICML 2026*

#### Traceback / Attribution Defenses

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2509.13772)] Who Taught the Lie? Responsibility Attribution for Poisoned Knowledge in Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://doi.org/10.1145/3696410.3714756)] Traceback of Poisoning Attacks to Retrieval-Augmented Generation. *WWW 2025*
* [[<ins>arxiv</ins>](https://openreview.net/forum?id=RSrB03W6XK)] ContextCite: Attributing Model Generation to Context. *NeurIPS 2024*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2506.04202)] TracLLM: A Generic Framework for Attributing Long-Context LLMs. *USENIX Security 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2508.03793)] AttnTrace: Contextual Attribution of Prompt Injection and Knowledge Corruption. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2410.03537)] WARD: Provable RAG Dataset Inference via LLM Watermarks. *ICLR 2025*

---

### Benchmarking and Evaluation

* [[<ins>arxiv</ins>](https://aclanthology.org/2025.acl-long.230/)] SafeRAG: Benchmarking Security in Retrieval-Augmented Generation of Large Language Model. *ACL 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.18543)] Benchmarking Poisoning Attacks Against Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.12574)] PoisonArena: Uncovering Competing Poisoning Attacks in Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2512.01335)] EmoRAG: Evaluating RAG Robustness to Symbolic Perturbations. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.acl-short.16/)] KnowShiftQA: How Robust Are RAG Systems When Textbook Knowledge Shifts in K-12 Education? *ACL 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2603.19281)] URAG: A Benchmark for Uncertainty Quantification in Retrieval-Augmented Large Language Models. *Arxiv 2026*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.coling-main.669/)] Does RAG Introduce Unfairness in LLMs? Evaluating Fairness in Retrieval-Augmented Generation Systems. *COLING 2025*
* [[<ins>NeurIPS'25</ins>](https://openreview.net/search?term=Worse%20than%20Zero-shot%3F%20A%20Fact-Checking%20Dataset%20for%20Evaluating%20the%20Robustness%20of%20RAG%20Against%20Misleading%20Retrievals)] Worse than Zero-shot? A Fact-Checking Dataset for Evaluating the Robustness of RAG Against Misleading Retrievals. *NeurIPS 2025*

---

### Explainability for RAG Robustness

#### Attribution Explanations

* [[<ins>arxiv</ins>](https://openreview.net/forum?id=RSrB03W6XK)] ContextCite: Attributing Model Generation to Context. *NeurIPS 2024*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.acl-long.337/)] Blinded by Generated Contexts: How Language Models Merge Generated and Retrieved Contexts When Knowledge Conflicts? *ACL 2024*

#### Mechanistic Explanations

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2410.16090)] Analysing the Residual Stream of Language Models Under Knowledge Conflicts. *Arxiv 2025*
* [[<ins>ICLR'25</ins>](https://openreview.net/search?term=ReDeEP%3A%20Detecting%20Hallucination%20in%20Retrieval-Augmented%20Generation%20via%20Mechanistic%20Interpretability)] ReDeEP: Detecting Hallucination in Retrieval-Augmented Generation via Mechanistic Interpretability. *ICLR 2025*

#### Structural Explanations

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2412.12632)] What External Knowledge Is Preferred by LLMs? Characterizing and Exploring Chain of Evidence in Imperfect Context for Multi-Hop QA. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.acl-long.337/)] Blinded by Generated Contexts: How Language Models Merge Generated and Retrieved Contexts When Knowledge Conflicts? *ACL 2024*

#### System-Level Explanations

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.14215)] Information Retrieval Induced Safety Degradation in AI Agents. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://openreview.net/search?term=Safety%20Devolution%20in%20AI%20Agents)] Safety Devolution in AI Agents. *Arxiv 2025*

---

### Emerging RAG Architectures and Applications

#### GraphRAG

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2501.14050)] GraphRAG Under Fire. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2507.08862)] RAG Safety: Exploring Knowledge Poisoning Attacks to Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2508.04276)] A Few Words Can Distort Graphs: Knowledge Poisoning Attacks on Graph-Based Retrieval-Augmented Generation of Large Language Models. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2508.17222)] Exposing Privacy Risks in Graph Retrieval-Augmented Generation. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2601.14662)] Query-Efficient Agentic Graph Extraction Attacks on GraphRAG Systems. *Arxiv 2026*
* [[<ins>NeurIPS'26</ins>](https://openreview.net/search?term=When%20Poison%20Meets%20Structure%3A%20Topology-based%20Defense%20against%20Poisoning%20Attack%20on%20Graph-based%20Retrieval-Augmented%20Generation)] When Poison Meets Structure: Topology-based Defense against Poisoning Attack on Graph-based Retrieval-Augmented Generation. *NeurIPS 2026*

#### Multimodal RAG

* [[<ins>arxiv</ins>](https://arxiv.org/abs/2505.23828)] Spa-VLM: Stealthy Poisoning Attacks on RAG-Based VLM. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2502.17832)] MM-PoisonRAG: Disrupting Multimodal RAG with Local and Global Poisoning Attacks. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2601.17644)] Do Multimodal RAG Systems Leak Data? A Comprehensive Evaluation of Membership Inference and Image Caption Retrieval Attacks. *Arxiv 2026*
* [[<ins>ICML'25</ins>](https://openreview.net/search?term=PoisonedEye%3A%20Knowledge%20Poisoning%20Attack%20on%20Retrieval-Augmented%20Generation%20based%20Large%20Vision-Language%20Models)] PoisonedEye: Knowledge Poisoning Attack on Retrieval-Augmented Generation based Large Vision-Language Models. *ICML 2025*
* [[<ins>NeurIPS'26</ins>](https://openreview.net/search?term=Train-free%20Data%20Poisoning%20Attack%20against%20Retrieval-augmented%20Diffusion%20Models)] Train-free Data Poisoning Attack against Retrieval-augmented Diffusion Models. *NeurIPS 2026*

#### Agentic and Tool-Augmented RAG

* [[<ins>arxiv</ins>](https://openreview.net/forum?id=Y841BRW9rY)] AgentPoison: Red-Teaming LLM Agents via Poisoning Memory or Knowledge Bases. *NeurIPS 2024*
* [[<ins>arxiv</ins>](https://openreview.net/search?term=Memory%20Injection%20Attacks%20on%20LLM%20Agents)] Memory Injection Attacks on LLM Agents via Query-Only Interaction. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2504.19793)] Prompt Injection Attack to Tool Selection in LLM Agents. *Arxiv 2025*
* [[<ins>arxiv</ins>](https://aclanthology.org/2024.findings-acl.624/)] InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents. *Findings of ACL 2024*
* [[<ins>arxiv</ins>](https://openreview.net/forum?id=bKf6TiJ8L4)] AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents. *NeurIPS 2024*
* [[<ins>arxiv</ins>](https://aclanthology.org/2025.emnlp-demos.55/)] The Dangers of Indirect Prompt Injection Attacks on LLM-Based Autonomous Web Navigation Agents: A Demonstration. *EMNLP (Demo) 2025*
* [[<ins>arxiv</ins>](https://openreview.net/forum?id=S1Bv3068Xt)] Can We Trust Embodied Agents? Exploring Backdoor Attacks Against Embodied LLM-Based Decision-Making Systems. *ICLR 2025*
* [[<ins>arxiv</ins>](https://arxiv.org/abs/2605.29224)] Relevance as a Vulnerability: How Web Retrieval Degrades Safety Alignment in LLM Agents. *Arxiv 2026*

#### Retrieval-Augmented Models Beyond Text Generation

* [[<ins>ICLR'26</ins>](https://openreview.net/search?term=RAEE%3A%20A%20Robust%20Retrieval-Augmented%20Early%20Exit%20Framework%20for%20Efficient%20Inference)] RAEE: A Robust Retrieval-Augmented Early Exit Framework for Efficient Inference. *ICLR 2026*
* [[<ins>NeurIPS'26</ins>](https://openreview.net/search?term=RAGBoost%3A%20Robust%20Tabular%20Learning%20via%20Retrieval-Augmented%20and%20Ancillary-Guided%20Gradient%20Boosting)] RAGBoost: Robust Tabular Learning via Retrieval-Augmented and Ancillary-Guided Gradient Boosting. *NeurIPS 2026*

---

## Contribution

### 👥 Contributors

<p align="left">
  <a href="https://github.com/coutMinh"><img src="https://github.com/coutMinh.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="coutMinh" /></a>
  <a href="https://github.com/CaptainCuong"><img src="https://github.com/CaptainCuong.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="CaptainCuong" /></a>
  <a href="https://github.com/nguyentuc"><img src="https://github.com/nguyentuc.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="nguyentuc" /></a>
  <a href="https://github.com/suzhentxt"><img src="https://github.com/suzhentxt.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="suzhentxt" /></a>
  <a href="https://github.com/minngh"><img src="https://github.com/minngh.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="minngh" /></a>
  <a href="https://github.com/kien206"><img src="https://github.com/kien206.png?size=64" width="64" height="64" style="border-radius: 50%; border: 2px solid #e1e4e8;" alt="kien206" /></a>
</p>

### 🎉 How to contribute

If you’re working on RAG robustness—attacks, defenses, evaluation, or anything that makes retrieval-augmented systems more reliable—we’d love to hear from you. Share your papers, point out what we missed, or suggest new directions. Open an [Issue](https://github.com/OWNER/REPO/issues) or send a [Pull Request](https://github.com/OWNER/REPO/pulls); we’re happy to grow this list with the community.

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
    ISBN = "979-8-89176-462-0"
}
```

---

## License

This repository is intended for academic and research use. Please check the paper and code licenses of the original works referenced here.
