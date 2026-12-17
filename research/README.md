# Dia Eddine Bakhi

Research portfolio · TU Delft · Human–Building Coordination

## Profile

**Master 2 in Machine Learning for Data Science** · Université Paris Cité, France · 2026

**Discipline** · Data science and artificial intelligence

**Master’s thesis** · PROC·INT — Procurement Intelligence Platform

*Recherche sémantique, extraction et évaluation explicable de fournisseurs pour l’approvisionnement aéronautique & défense*

**Earliest start** · Immediately, subject to relocation and administrative arrangements.

## Motivation

When one person in a meeting room asks for fresh air and another is already cold, what should a building do? I want to study how agents can explain the trade-offs, recognise missing evidence and ask occupants a useful question before acting.

At ALTEN, I worked on making supplier recommendations understandable to people who needed to judge the evidence for themselves. Buildings add a challenge I find particularly interesting. Each decision changes the conditions people experience, and their feedback can change the next decision. TU Delft’s Human–Building Coordination project would let me investigate that feedback loop with building scientists and occupants.

I would start by testing whether asking for clarification when occupancy estimates are uncertain reduces repeated manual overrides. I would compare this with a fixed control policy, tracking comfort ratings, energy use and the number of interruptions per occupant.

## Technical skills

| Language, framework or tool | Past project | Evidence |
| --- | --- | --- |
| Python · Git | Built a command-line workflow for indexing product data and answering questions across two domains. | [Routing ↗](https://github.com/diaeddinebakhi/Multi-Domain-RAG-System/blob/main/main.py) |
| scikit-learn · TF-IDF | Combined text vectorisation and classification in reusable pipelines for a benchmark of five classifiers. | [Pipelines ↗](https://github.com/diaeddinebakhi/ML-classification-Benchmark/blob/main/models.py) |
| LangChain | Built a document assistant that retrieves passages from PDFs and web pages and returns source references. | [Agent ↗](https://github.com/diaeddinebakhi/RAG-Document-Agent/blob/main/agent.py) |
| LlamaIndex · ChromaDB | Implemented a public version of my product search project with separate domain indexes. | [Routing ↗](https://github.com/diaeddinebakhi/Multi-Domain-RAG-System/blob/main/main.py) |
| BERTScore · ROUGE · BLEU | Compared generated responses against references across several language tasks. | [Benchmark ↗](https://github.com/diaeddinebakhi/LLM-Benchmarking-Suite/blob/main/benchmark.py) |
| BM25 · Sentence Transformers | Compared lexical and semantic retrieval for supplier discovery at ALTEN. | Industrial report, unpublished |

## Experience and fit

| Research activity | Why it matters | My experience and proposed contribution | Evidence |
| --- | --- | --- | --- |
| Explainable recommendations and knowledge graphs | Occupants need to know which observation or preference prompted a recommendation. | At ALTEN I linked supplier information in a knowledge graph and compared retrieval methods. I would connect building proposals to specific observations, preferences and timestamps. | PROC·INT, private industrial work |
| Learning from incomplete observations | A missing occupancy signal can be mistaken for an empty room. | I built classification pipelines and compared models across datasets. I would test sensitivity to missing sensor readings by masking inputs at different rates. | [Pipelines ↗](https://github.com/diaeddinebakhi/ML-classification-Benchmark/blob/main/models.py) |
| Coordination between specialised agents | Ventilation can improve air quality while increasing heating demand. | I built a single document agent with source attribution. Multi-agent negotiation and reinforcement learning are new research areas for me. I would begin with explicit rules for resolving conflicting proposals. | [Agent ↗](https://github.com/diaeddinebakhi/RAG-Document-Agent/blob/main/agent.py) |
| Experimental design and evaluation | A persuasive explanation can still cite irrelevant evidence. | I compared two language models on four tasks. For building recommendations I would evaluate evidence accuracy separately from occupant satisfaction and energy use. | [Benchmark ↗](https://github.com/diaeddinebakhi/LLM-Benchmarking-Suite/blob/main/benchmark.py) |
| Cognitive digital twins and structural sensing | A proposed action must be physically plausible and reflect how a space is used. | I have yet to work with building simulators, structural sensing or physics-informed graph models. I would begin by validating occupancy estimates with sensing researchers before using them in control experiments. | Proposed work |
| Software prototyping | Replaying a decision helps isolate which component caused a change. | I separated retrieval, routing and response generation in a Python prototype. I would add replay tests for agent decisions before a living-lab trial. | [Routing ↗](https://github.com/diaeddinebakhi/Multi-Domain-RAG-System/blob/main/main.py) |

## Selected work and code

| Project | Individual contribution | Work or code |
| --- | --- | --- |
| PROC·INT · Université Paris Cité and ALTEN | I developed a supplier search workflow, compared keyword and embedding retrieval, and worked on explaining why suppliers matched a request. The industrial implementation is private. The linked project illustrates related retrieval techniques on public product data. | [Routing ↗](https://github.com/diaeddinebakhi/Multi-Domain-RAG-System/blob/main/main.py) (alternative) |
| Multi-domain product search · École Nationale Polytechnique | I combined lexical and vector retrieval for vehicle and appliance questions and evaluated answers against a language-model baseline. The linked implementation uses domain routing and a vector store. | [Routing ↗](https://github.com/diaeddinebakhi/Multi-Domain-RAG-System/blob/main/main.py) |
| LLM Benchmarking Suite | I structured extraction, question answering, comparison and summarisation tasks for LLaMA 4 and DeepSeek R1 and automated the evaluation workflow. | [Benchmark ↗](https://github.com/diaeddinebakhi/LLM-Benchmarking-Suite/blob/main/benchmark.py) |
| RAG Document Agent | I integrated PDF and web ingestion, conversation history and source citations so readers can inspect the basis of an answer. | [Agent ↗](https://github.com/diaeddinebakhi/RAG-Document-Agent/blob/main/agent.py) |
| Classification benchmark | I implemented comparable pipelines for tabular and text inputs, pairing preprocessing with each classifier for consistent evaluation. | [Pipelines ↗](https://github.com/diaeddinebakhi/ML-classification-Benchmark/blob/main/models.py) |

[GitHub profile ↗](https://github.com/diaeddinebakhi)