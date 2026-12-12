# Hi, I'm David CAKPOSSE

**Data Science Master's student · Machine Learning · Generative AI · Statistics**

MSc in Applied Mathematics and Statistics, Data Science track, at **Aix-Marseille University** (M1 2025-2026, M2 2026-2027).
Strong mathematical foundations (statistical inference, convex optimisation, MCMC, generative models) combined with hands-on development of AI applications that are evaluated rigorously and deployed (FastAPI, PostgreSQL, Docker, CI/CD, LLM agents, RAG).

What runs through the projects below: **careful evaluation** (baselines, test sets frozen before the results, negative results reported as they are), automated tests, and reproduction of published research.

---

## Featured projects

### [TimeGrad: probabilistic time-series forecasting with diffusion models](https://github.com/davidcakposse-create/timegrad-probabilistic-forecasting)
*M2 project, Aix-Marseille University · October 2026 to present (ongoing)*

Reproduction in PyTorch of TimeGrad (Rasul et al., ICML 2021): an LSTM conditions a denoising diffusion model that generates the future of hundreds of correlated series.
- Published results recovered: **CRPS-sum 0.047 on Traffic** (paper 0.044 ± 0.006) and **0.0068 on Exchange** (paper 0.006 ± 0.001).
- GRU and LSTM cells written from scratch, Gaussian output heads, CRPS metrics matching GluonTS, 40 unit tests.
- Simulation study separating edge effects from model bias, with calibration of a state-dependent variance.

`PyTorch` `CUDA` `diffusion models` `RNN / LSTM / GRU` `GluonTS` `CRPS`

### [Marseille Data Analyst: LLM agent that writes and verifies pandas code](https://github.com/davidcakposse-create/marseille-data-analyst)
*M2 course project, Aix-Marseille University · December 2026 · 2 days*

Answers quantitative questions on 200,000 real-estate transactions (French open data DVF) without invented numbers: generated code runs in an isolated process, and five independent checks validate the result before it is shown.
- Accuracy from **2/10 (LLM alone) to 8/10**, with no verified-but-wrong answer on the test set; compared against two baselines (accuracy, time, tokens).

`LLM agents` `code generation` `Gemini API` `pandas` `Streamlit` `evaluation`

### Marseille RAG chatbot: local LLM, retrieval and SQL tools, deployed with CI/CD
*M2 project, Aix-Marseille University · September to November 2026 (about 2 months)*

Tourism chatbot combining retrieval-augmented generation (839 chunks, bge-m3 embeddings, pgvector) with five SQL tools called by a local LLM (Ollama, qwen2.5:3b).
- FastAPI backend, Streamlit frontend, 4 Docker Compose services, automatic deployment to a cloud VM on every merge.
- Pydantic validation and parameterised queries against SQL injection; **93 tests**, 15/15 end-to-end scenarios.

*Private repository: access on request, by [email](mailto:davidcakposse@gmail.com) or [LinkedIn](https://www.linkedin.com/in/david-cakposse96/).*

`RAG` `Ollama` `FastAPI` `PostgreSQL / pgvector` `Docker` `CI/CD` `pytest`

### Campus Twin: verified LLM assistant for a university campus
*Hackathon · December 2026 · 1 day*

A tool-calling assistant that finds rooms, computes step-free walking routes (OpenStreetMap graph, Dijkstra) and reads the official timetable, with an independent checker that recomputes every fact of an answer.
- 3D campus map, masking of personal names, **127 tests**; evaluation against three baselines on a frozen test set, including a negative result on the value of the verification loop.

*Private repository: access on request, by [email](mailto:davidcakposse@gmail.com) or [LinkedIn](https://www.linkedin.com/in/david-cakposse96/).*

`tool calling` `guardrails` `Gemini API` `OpenStreetMap` `NetworkX` `Streamlit`

### Sampling the MGIG distribution in high dimension (research internship)
*Institut de Mathématiques de Marseille (I2M) · May to June 2026 (2 months)*

M1 research internship at the Institut de Mathématiques de Marseille (I2M): critical analysis of MCMC and importance-sampling methods for the Matrix Generalized Inverse Gaussian distribution on symmetric positive-definite matrices.
- Methodological limits identified in the literature; explicit approximation of the mode through an algebraic Riccati equation; simulations with ESS and Kernel Stein Discrepancy.

*Private repository: access on request, by [email](mailto:davidcakposse@gmail.com) or [LinkedIn](https://www.linkedin.com/in/david-cakposse96/).*

`Bayesian statistics` `MCMC` `importance sampling` `R / R Markdown`

### Nonlinear dimensionality reduction: PCA, t-SNE, UMAP, Diffusion Maps
*M1 research project (TER), Aix-Marseille University · January to April 2026 (4 months)*

Unsupervised comparison on the Digits dataset with label-free metrics (trustworthiness 0.995 for t-SNE, silhouette 0.796 for UMAP); t-SNE and Diffusion Maps implemented from scratch.

*Private repository: access on request, by [email](mailto:davidcakposse@gmail.com) or [LinkedIn](https://www.linkedin.com/in/david-cakposse96/).*

`manifold learning` `scikit-learn` `unsupervised learning` `clustering`

### Earlier projects
- **Titanic survival prediction:** classification with logistic regression, SVM and neural networks.
- **HR analytics dashboard:** dynamic KPIs in Excel.
- **Order management database:** SQL schema design and analytics.

---

## Experience

**Statistical Modeling Intern** · Caseg, Lomé (Togo) · July to August 2024
- Predictive modelling of inflation with neural networks (Keras)
- Time-series analysis in R

**Research Intern** · Institut de Mathématiques de Marseille (I2M), Aix-Marseille University · May to June 2026
- MCMC and importance sampling for the MGIG distribution in high dimension (see project above)

---

## Technical skills

| Area | Tools and methods |
|---|---|
| Languages | Python (advanced), R, SQL, LaTeX |
| Data / ML | pandas, NumPy, SciPy, scikit-learn; trees, random forests, boosting, SVM; cross-validation, calibration, conformal prediction; PCA, t-SNE, UMAP, clustering |
| Deep learning | PyTorch, Keras, CUDA; RNN (GRU, LSTM), CNN (DnCNN, U-Net), VAE, diffusion models (DDPM, TimeGrad) |
| Time series | probabilistic forecasting, CRPS / CRPS-sum, GluonTS |
| Statistics | inference, maximum likelihood, EM algorithm, missing data and multiple imputation, Bayesian statistics, MCMC, discrete-event simulation, queueing models |
| Optimisation | convex optimisation, KKT conditions, duality, proximal algorithms, inverse problems |
| Generative AI / LLM | Gemini API (tool calling, structured output), Ollama, Hugging Face, RAG, agents with independent verification, LLM evaluation (quality, latency, cost) |
| Back end / MLOps | FastAPI, Pydantic, PostgreSQL, pgvector, Docker, Docker Compose, GitLab CI/CD, GitHub Actions, Linux cloud VM |
| Visualisation | Matplotlib, Seaborn, Plotly, Streamlit |
| Tools | Git, GitHub, GitLab, Jupyter, Jira, pytest |

---

## Contact

[Email](mailto:davidcakposse@gmail.com) · [LinkedIn](https://www.linkedin.com/in/david-cakposse96/) · Marseille, France
