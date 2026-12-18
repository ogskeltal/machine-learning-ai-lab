# Machine Learning & AI Lab

Welcome! This repository is a hands-on learning path through machine learning,
natural language processing, and practical AI evaluation. It is designed for
students who know a little Python and want to learn by running, changing, and
discussing notebooks.

The examples use small synthetic datasets or local files. Most notebooks work
without internet access, an AI service, or an API key.

## Get started

You need Python 3.10 or later. From the repository folder, create and activate
a virtual environment.

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the notebook and Python libraries, then launch Jupyter:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m notebook
```

Open the local URL printed by Jupyter and start with notebook 01. If you use
VS Code, install its Python and Jupyter extensions, open a notebook, and select
the `.venv` Python interpreter as the kernel.

## Learning path

The numbered filenames are in learning order. Work through each theme from
foundations to more specialized projects; later notebooks build on earlier
ideas.

### Machine-learning foundations

1. `notebooks/01_ai_and_ml_concepts.ipynb` — AI, ML, deep learning,
    generative AI, and common learning setups.
2. `notebooks/02_python_for_ml.ipynb` — a Python, NumPy, and pandas refresher.
3. `notebooks/03_exploratory_data_analysis.ipynb` — inspect data quality,
    summaries, distributions, and relationships.
4. `notebooks/04_data_preparation.ipynb` — missing values, categorical
   encoding, feature scaling, and leakage-safe pipelines.
5. `notebooks/05_regression.ipynb` — predict a number with baselines,
    train/test splits, and regression metrics.
6. `notebooks/06_classification.ipynb` — logistic regression, decision
    thresholds, cross-validation, and model selection.
7. `notebooks/07_model_evaluation.ipynb` — compare precision, recall,
    confusion matrices, and threshold tradeoffs.
8. `notebooks/08_decision_trees_and_ensembles.ipynb` — compare tree depth,
    generalization, and random forests.
9. `notebooks/09_clustering.ipynb` — scaling, K-means, silhouette scores, and
    PCA visualization.
10. `notebooks/10_neural_networks.ipynb` — neural-network layers and nonlinear
     decision boundaries.

### Text and language models

11. `notebooks/11_text_classification.ipynb` — introduce NLP with TF-IDF and
     text classification.
12. `notebooks/12_train_text_model.ipynb` — train a text classifier from a
     local CSV.

### Build tiny language models from scratch

13. `notebooks/13_llm_tokenization.ipynb` — create a character vocabulary,
     tokenizer, and separate validation text.
14. `notebooks/14_ngram_language_model.ipynb` — build a count-based next-token
     baseline with smoothing and sampling.
15. `notebooks/15_neural_language_model.ipynb` — train a small neural
     next-character model from random initialization.
16. `notebooks/16_mini_transformer.ipynb` — assemble and train a tiny
     decoder-only Transformer with causal self-attention.

These are educational, character-level models trained from scratch on a small
original corpus. They do not download pretrained weights and are not capable
general-purpose LLMs; the Transformer lab is designed to run on CPU.

### Text retrieval and AI evaluation

17. `notebooks/17_pdf_text_processing.ipynb` — extract, clean, and chunk text
     from local PDFs while keeping page metadata.
18. `notebooks/18_rag_basics.ipynb` — retrieve document passages and assemble
     a grounded prompt.
19. `notebooks/19_evaluate_rag.ipynb` — measure retrieval with Precision@k,
     Recall@k, Hit@k, MRR, and source-aware checks.
20. `notebooks/20_memory_hijacking_evaluation.ipynb` — defensively test
     untrusted or stale memory records and Incognito, Forget, and Withhold
     controls using synthetic examples.

### Practical model skills and applications

21. `notebooks/21_explainability_and_fairness.ipynb` — inspect feature
    importance and compare error rates across synthetic groups.
22. `notebooks/22_active_learning.ipynb` — compare random labeling with
    uncertainty-based example selection.
23. `notebooks/23_model_monitoring_and_drift.ipynb` — detect feature drift and
    monitor model quality when the data changes.
24. `notebooks/24_time_series_forecasting.ipynb` — build lag features and
    compare forecasts using time-ordered validation.
25. `notebooks/25_recommender_systems.ipynb` — compare popular-item
    recommendations with a low-rank collaborative-filtering model.
26. `notebooks/26_prediction_powered_labeling.ipynb` — estimate corpus-level
     statistics from model labels and a small audit sample, with uncertainty.

### Defensive ML and AI security

27. `notebooks/27_secure_rag_boundaries.ipynb` — test source provenance,
    document trust, and user-scoped retrieval in a synthetic RAG corpus.
28. `notebooks/28_security_event_triage.ipynb` — rank synthetic security
    events and study alert thresholds for rare events.
29. `notebooks/29_differential_privacy_tradeoffs.ipynb` — explore the
    privacy-utility tradeoff for a differentially private aggregate.
30. `notebooks/30_model_artifact_integrity.ipynb` — verify local model/data
    hashes and a simple artifact manifest.
31. `notebooks/31_agent_permission_evaluation.ipynb` — evaluate allow/deny
    decisions and audit logs using mocked tools and scenarios.

Security exercises use synthetic records and local simulations. They do not
connect to networks, scan hosts, exploit services, or require real accounts.

## Reading list

You do not need to read everything before starting the notebooks. Begin with
the introductory resources, then use the other books and papers alongside the
matching notebook. Free online access is noted where available.

### Books and courses

- **[Elements of AI](https://www.elementsofai.com/)** — a free, beginner-level
  course introducing AI ideas and terminology without requiring programming
  or advanced math.
- **[Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu/),
  4th edition, Stuart Russell and Peter Norvig** — a broad reference covering
  search, reasoning, machine learning, language, robotics, and AI safety. The
  site includes the contents, exercises, and code; the full textbook is a
  published book.
- **[An Introduction to Statistical Learning with Applications in Python](https://www.statlearning.com/),
  Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani** — a
  gentle, practical introduction to regression, classification, resampling,
  trees, deep learning, and unsupervised learning. The Python book and labs
  are available free online.
- **[Mathematics for Machine Learning](https://mml-book.github.io/),
  Marc Peter Deisenroth, A. Aldo Faisal, and Cheng Soon Ong** — a free book
  covering the linear algebra, calculus, probability, and optimization used
  in ML. Read relevant chapters as needed; you do not have to master all the
  math before beginning.
- **[Dive into Deep Learning](https://d2l.ai/)** — a free, interactive book
  with explanations and runnable notebooks. Start with its Basics section
  after the first few labs here; the Advanced section covers Transformers,
  language models, reinforcement learning, and generative models.
- **[Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/),
  3rd-edition draft, Daniel Jurafsky and James H. Martin** — a free, actively
  updated introduction to NLP, language models, Transformers, and related
  topics. It is a draft manuscript, so expect revisions.
- **[Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)**
  — a free, hands-on course for NLP and LLM tooling. It is most useful after
  you understand basic Python and classification.
- **[Forecasting: Principles and Practice](https://otexts.com/fpp3/)** —
  Hyndman and Athanasopoulos. A free online introduction to time-series
  forecasting; examples use R, while notebook 24 uses Python.
- **[The Algorithmic Foundations of Differential Privacy](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf)**
  — Cynthia Dwork and Aaron Roth. A free, mathematical reference for the
  privacy concepts introduced in notebook 29.

### Selected research papers

These papers connect to topics in the notebooks. Research papers are more
technical than textbooks; try the abstract, introduction, figures, and
limitations first, then read the methods in detail.

- **[Attention Is All You Need](https://arxiv.org/abs/1706.03762)** — Vaswani
  et al. (2017). Introduces the Transformer architecture; a useful follow-up
  to the neural language model and tiny Transformer in notebooks 15–16.
- **[Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)**
  — Lewis et al. (2020). A foundational RAG paper to read alongside notebooks
  18 and 19.
- **[Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](https://arxiv.org/abs/2612.27149)**
  — Wang et al. (2026, ICDM 2026). Uses a small expert-labeled sample to
  correct model-generated labels and estimate corpus-level statistics;
  notebook 26 is a simplified synthetic example.
- **[MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory](https://arxiv.org/abs/2611.09721)**
  — Yang et al. (2026). Studies how information can travel through an agent
  memory lifecycle; related to notebook 20.
- **[MemCtrl: Do users have control over their agent's memory?](https://arxiv.org/abs/2612.16892)**
  — Tong et al. (2026). Evaluates Incognito, Forget, and Withhold controls,
  which are explored in notebook 20.
- **[Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](https://arxiv.org/abs/2612.21492)**
  — Al Farisi and Tan (2026). Argues that deletion should be checked for
  reconstructability, not only direct retrieval; notebook 20 includes a
  small, labeled example.
- **[A Unified Approach to Interpreting Model Predictions](https://arxiv.org/abs/1705.07874)**
  — Lundberg and Lee (2017). Introduces SHAP feature explanations; notebook 21
  uses permutation importance as a simpler, dependency-free starting point.
- **[Equality of Opportunity in Supervised Learning](https://arxiv.org/abs/1610.02413)**
  — Hardt, Price, and Srebro (2016). A foundational discussion of comparing
  predictor error rates across groups; related to notebook 21.
- **[Active Learning Literature Survey](https://minds.wisc.edu/items/37538f44-36ae-413e-8967-e6c831e17a8e)**
  — Settles (2009). Surveys methods for selecting which unlabeled examples
  should receive human labels; notebook 22 compares random and uncertainty
  sampling.
- **[A Survey on Concept Drift Adaptation](https://doi.org/10.1145/2523813)**
  — Gama et al. (2014). Reviews methods for detecting and adapting to changing
  data; related to notebook 23.
- **[Matrix Factorization Techniques for Recommender Systems](https://doi.org/10.1109/MC.2009.263)**
  — Koren, Bell, and Volinsky (2009). A classic overview of collaborative
  filtering; notebook 25 provides a small implicit-feedback example.
- **[Universal Defenses for Tool-Integrated LLM Agents Against Adversarial Attacks](https://arxiv.org/abs/2609.16098)**
  — Li and Wang (2026). A recent research study of modular agent defenses;
  notebook 31 instead evaluates a simple local permission policy.
- **[NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)**
  — a practical framework for identifying, measuring, and managing AI risks
  across a system's lifecycle.

The 2026 papers are recent research; check their linked pages for publication
status and later versions. Their findings do not by themselves establish
general guarantees for other models or systems.

## How to use the notebooks

- Run cells in order, from top to bottom. Use **Restart Kernel and Run All** if
  results become confusing.
- Read the short explanations before running each section, then change a
  value or try an exercise. The goal is to understand what changes and why.
- Treat notebook outputs as examples, not guarantees. Small or synthetic
  datasets cannot establish how a model will perform in the real world.
- Research-inspired notebooks cite their papers and explain what is simplified
  compared with the original research.

## Use your own data

- **PDFs:** place PDFs you are authorized to process in `data/pdfs/` for
  notebook 17. The example runs with built-in text if the folder is empty.
  Scanned image-only PDFs need OCR, which is not included.
- **Labeled text:** notebook 12 reads `data/labeled_messages.csv` with `text`
  and `label` columns. It uses a small sample dataset if that file is absent.
- **Privacy:** keep personal, confidential, or otherwise restricted data out
  of public repositories. Review files before committing or sharing them.

## Troubleshooting

- If a library is missing, activate `.venv` and run
  `python -m pip install -r requirements.txt` again.
- If Jupyter is using the wrong Python, select the interpreter inside `.venv`
  as the notebook kernel.
- If a notebook seems stuck, interrupt its kernel, then restart and run cells
  from the top.

Have fun experimenting, and write down what you expected to happen before
changing a model or dataset. Comparing the expectation with the result is part
of learning machine learning.
