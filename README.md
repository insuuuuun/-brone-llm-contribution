# -brone-llm-contribution
BRONE Talk — LLM, RAG experiments, and research contributions

# BRONE — Brawijaya ONE

## About the Project

**BRONE (Brawijaya ONE)** is a robotics and artificial intelligence development project focused on building an intelligent robotic assistant. The project brings together several areas of engineering, including embedded systems, robotics, artificial intelligence, natural language processing, and human-computer interaction.

One of the main development initiatives within BRONE is **BRONE Talk**, which focuses on enabling natural language interaction between humans and the robot through speech recognition, language understanding, and speech synthesis.

The goal is to develop an interactive assistant capable of understanding user requests, retrieving relevant information, generating appropriate responses, and communicating through voice.

This repository documents my involvement in BRONE, particularly in the **Large Language Model (LLM) division**, including system exploration, Retrieval-Augmented Generation (RAG) development, experimental evaluation, and research-oriented activities.

---

## BRONE Talk

BRONE Talk is the conversational AI component of the BRONE ecosystem.

Its development involves several interconnected components:

- **Speech-to-Text (STT):** Converts spoken input into text.
- **Large Language Model (LLM):** Processes user requests and generates responses.
- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from a knowledge base to support response generation.
- **Text-to-Speech (TTS):** Converts generated responses into spoken output.

The development explores both local and hybrid deployment approaches, considering computational constraints, response latency, retrieval quality, and overall system performance.

### Areas of Development

- Conversational AI and LLM integration.
- Knowledge base preparation and FAQ management.
- Semantic search and information retrieval.
- RAG pipeline experimentation.
- Model benchmarking and optimization.
- Conversational evaluation, including multi-turn interactions.
- Performance evaluation on constrained computing environments.

---

## My Contributions

My primary involvement in BRONE has been within the LLM division, with an emphasis on developing, testing, and evaluating the retrieval and conversational components of BRONE Talk.

The following sections summarize my contributions and experimental work.

### 1. FAQ Knowledge Base Preparation

Worked on preparing and evaluating the FAQ knowledge base used by BRONE Talk.

Activities included:

- Reviewing and organizing existing FAQ data.
- Identifying duplicate, overlapping, and unclear questions.
- Grouping questions based on intent, topic, and category.
- Reviewing answer consistency and knowledge coverage.
- Identifying questions requiring revision or additional information.
- Preparing canonical questions and alternative question variations.

**BRONE FAQ 2.0 dataset:**
- 140 canonical FAQ entries.
- 654 alternative question variations.
- 794 total entries.

The work also involved manual classification, source auditing, and prioritization of FAQ improvements.

### 2. RAG Pipeline Development and Evaluation

Conducted a series of experiments to understand how different retrieval configurations affect the performance of BRONE Talk.

The experiments focused on retrieval accuracy, ranking quality, response reliability, and computational efficiency.

#### 2.1 Retrieval Strategy Comparison

Evaluated different information retrieval approaches using a BGE-M3 embedding model and a BM25 baseline.

The NAF-010 experiment used an 800-query FAQ Leave-One-Out (FAQ-LOO) evaluation setup.

| Retrieval Method | Hit@1 | Hit@5 | MRR@10 |
|---|---:|---:|---:|
| Dense Retrieval (BGE-M3) | 81.9% | 93.5% | 0.871 |
| BM25 | 58.6% | 85.6% | 0.690 |
| Hybrid Retrieval (RRF) | 74.3% | 90.7% | 0.817 |

**Key observation:** Dense retrieval achieved the strongest results in this particular evaluation. Combining dense and sparse retrieval through Reciprocal Rank Fusion (RRF) did not automatically improve retrieval performance.

#### 2.2 Chunking Strategy Evaluation

Investigated how different document segmentation strategies influence retrieval performance.

Compared structural chunking with fixed-size chunking configurations.

**Key observation:** Structural chunking achieved a Hit@1 score of 77.1%, outperforming the tested fixed-size configurations, which ranged from 55.7% to 65.6%.

This experiment highlighted the importance of preserving document structure and semantic context during knowledge preparation.

#### 2.3 Embedding Model Comparison

Compared BGE-M3 against EmbeddingGemma using different numerical precision configurations.

| Model | Hit@1 | Hit@5 | MRR@10 |
|---|---:|---:|---:|
| BGE-M3 F16 | 81.9% | 93.5% | 0.871 |
| EmbeddingGemma BF16 | 82.5% | 95.1% | 0.878 |
| EmbeddingGemma Q8_0 | 82.5% | 95.1% | 0.879 |

The evaluation also considered:
- Model size.
- Memory consumption.
- CPU inference time.
- Retrieval quality.
- Confidence threshold behavior.
- Coverage and precision trade-offs.

The results indicated that quantized EmbeddingGemma could provide a more resource-efficient alternative while maintaining comparable retrieval quality.

#### 2.4 Confidence Threshold Evaluation

Investigated the use of similarity thresholds to determine whether retrieved information was sufficiently relevant to answer a query.

The evaluation considered:
- Retrieval coverage.
- Precision.
- Out-of-scope false acceptance.
- The trade-off between answering more questions and avoiding unsupported responses.

This experiment explored how confidence-based filtering could improve the reliability of BRONE Talk.

#### 2.5 Reranker Evaluation

Investigated the contribution of reranking to the retrieval pipeline.

In one evaluation, removing the reranker resulted in the loss of 3 correct answers out of 23 evaluated cases.

This provided an initial indication that reranking could help recover relevant results in certain retrieval scenarios.

### 3. System Performance and Optimization

Explored the computational performance of BRONE Talk, particularly when running on resource-constrained hardware.

#### OpenBLAS Optimization

Conducted experiments involving OpenBLAS configuration and CPU thread management.

The evaluation focused on:
- Response and inference latency.
- CPU utilization.
- Computational efficiency.
- The effect of thread configuration on system performance.

The objective was to identify configurations that could improve execution efficiency without compromising the retrieval pipeline.

### 4. Conversational Evaluation

Beyond evaluating retrieval accuracy, I also explored whether BRONE Talk could maintain context and respond appropriately during conversations.

#### Single-turn and Multi-turn Evaluation

Investigated the differences between independent questions and follow-up questions that depend on previous conversational context.

The evaluation included:
- Single-turn question answering.
- Multi-turn follow-up questions.
- Context retention.
- Follow-up interpretation.
- Task success evaluation.

One multi-turn evaluation achieved:

- 14 follow-up cases.
- 12 successful follow-ups.
- 2 unsuccessful follow-ups.
- 85.7% follow-up success rate.

This experiment helped identify the importance of conversational context management beyond standalone retrieval accuracy.

### 5. Benchmarking and Research Analysis

Worked on connecting experimental findings with established research in information retrieval and RAG.

Activities included:

- Reviewing relevant research papers.
- Comparing experimental results against published benchmarks.
- Studying retrieval evaluation metrics.
- Interpreting ranking performance and retrieval effectiveness.
- Identifying limitations in the current experimental setup.
- Preparing research-oriented presentations.

Some of the evaluation concepts and references explored include:

- Hit@K.
- Mean Reciprocal Rank (MRR).
- nDCG.
- Mean Average Precision (MAP).
- Reciprocal Rank Fusion (RRF).
- BEIR benchmark.
- Retrieval and reranking evaluation.

The purpose of this work was not simply to report numerical results, but to understand why particular configurations performed differently and what those findings meant for BRONE Talk.

### 6. Research Proposal Development

Following the experimental work, I began developing a research direction based on the findings from BRONE Talk.

The current direction is to formulate an internal BRONE research proposal that can potentially be extended into a national conference paper and, in the longer term, an undergraduate thesis.

Activities include:

- Identifying research problems from experimental findings.
- Formulating research questions.
- Evaluating the scientific relevance of the experiments.
- Establishing a research justification based on experimental evidence.
- Reviewing related literature.
- Preparing a preliminary research proposal (pra-proposal).
- Developing Chapter 1 (Introduction).

The research direction aims to balance practical system development with measurable scientific contributions.

---

## Technology and Tools

The technologies explored during my involvement include:

| Category | Technology |
|---|---|
| Programming | Python |
| LLM | Qwen family, DeepSeek |
| Embedding | BGE-M3, EmbeddingGemma |
| Retrieval | Dense Retrieval, BM25, Hybrid RRF |
| RAG | Retrieval-Augmented Generation |
| Speech Recognition | Faster-Whisper |
| Text-to-Speech | Piper |
| Numerical Computing | OpenBLAS |
| Evaluation | Hit@K, MRR@10, Precision, Coverage |
| Development Environment | Linux / NUC |

*The technologies listed represent tools explored across different experiments and configurations, not necessarily one single production deployment.*

---

## Research and Development Philosophy

My involvement in BRONE is not limited to implementing features or integrating models.

I also focus on understanding how each component performs, identifying its limitations, and evaluating possible improvements through systematic experimentation.

The development process follows three main principles:

1. **Experiment before optimization** — understand the baseline and establish measurable results before making changes.
2. **Evaluate beyond accuracy** — consider latency, memory consumption, computational requirements, and conversational reliability.
3. **Connect engineering with research** — use experimental findings to identify meaningful research questions and potential scientific contributions.

---

## Current Focus and Future Direction

The ongoing development of BRONE Talk provides several opportunities for further investigation:

- Improving retrieval quality and knowledge coverage.
- Optimizing LLM and embedding models for constrained hardware.
- Improving confidence-based answer generation.
- Strengthening multi-turn conversational context.
- Evaluating end-to-end performance across STT, LLM, RAG, and TTS.
- Conducting more comprehensive evaluations with real users.
- Developing research outputs based on experimental findings.

The long-term objective is to contribute to a conversational AI system that is not only functional but also measurable, efficient, and reliable.

---

## About My Role

**Division:** Large Language Model (LLM)  
**Project:** BRONE — Brawijaya ONE  
**Main Development Area:** BRONE Talk  
**Primary Focus:** RAG, information retrieval, LLM evaluation, and research development.

This README serves as a living record of my contributions to BRONE. It will be updated as the project evolves and additional experiments, implementations, and research activities are completed.
