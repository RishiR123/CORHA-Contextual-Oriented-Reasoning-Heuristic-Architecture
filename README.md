# 🧠 CORHA — Contextual Oriented Reasoning & Heuristic Architecture

**Author:** Rishi Ravikumar
**Version:** 1.0 (Heuristic Contextual IPAR Framework)
**License:** MIT
**Keywords:** AI Agents, Reasoning Systems, Heuristics, Memory-Augmented LLM, LangGraph, Redis, VectorDB

---

## 📘 Overview

**CORHA** is a modular, memory-augmented framework for building intelligent, tool-integrated LLM agents, integrating **heuristics** with contextual reasoning.

It extends the **IPAR** reasoning loop (*Intent → Plan → Act → Reflect*) with:

* Dynamic **context retrieval** and **summarization**
* **Heuristic-guided decision making**
* **Intent confirmation** for safety
* **Reflection and self-evaluation**
* Hierarchical memory using **Redis (STM)** and **Vector DB (LTM)**
* Modular graph execution via **LangGraph**

CORHA aims to make reasoning agents **contextually aware, heuristic-driven, safe, efficient**, and **ready for production**.

---

## 🧩 Architecture Overview

### 🔹 Node Flow

```
Context Manager
   ↓
Intent Parser
   ↓
Planner
   ↓
Heuristic Evaluator
   ↓
Intent Confirmer
   ↓
Tool Executor
   ↓
Reflector
   ↓
Context Enricher
   ↓
Agent (Final Output)
```

### 🧠 Memory Hierarchy

| Layer                 | Purpose                               | Store                                  |
| --------------------- | ------------------------------------- | -------------------------------------- |
| **Short-Term (STM)**  | Working memory for recent turns       | Redis                                  |
| **Medium-Term (MTM)** | Episodic summaries                    | Redis Streams / JSON                   |
| **Long-Term (LTM)**   | Semantic recall & heuristic reasoning | Vector DB (Chroma / Milvus / Weaviate) |

---

## ⚙️ Features

✅ Modular LangGraph node design
✅ Context-aware retrieval using semantic embeddings
✅ Heuristic-guided reasoning & self-checks
✅ Intent confirmation before action execution
✅ Context summarization for efficiency
✅ Dual memory: Redis + VectorDB hybrid
✅ Ready for multi-agent extension (CORHA-MA)

---

## 🧭 CORHA Node Summary

| Node                    | Function                                           |
| ----------------------- | -------------------------------------------------- |
| **Context Manager**     | Retrieves and summarizes relevant context          |
| **Intent Parser**       | Detects user intent (email, meeting, search, etc.) |
| **Planner**             | Decides tone, steps, and tools                     |
| **Heuristic Evaluator** | Applies heuristic logic for optimal decisions      |
| **Intent Confirmer**    | Verifies understanding before executing            |
| **Tool Executor**       | Performs the requested task                        |
| **Reflector**           | Evaluates and validates results                    |
| **Context Enricher**    | Updates long-term memory                           |
| **Agent**               | Produces the final, user-facing output             |

---

## 🧩 Implementation Example

**File:** `app.py`

```python
# Example Node: Heuristic Evaluator
def call_heuristic_evaluator(state):
    context = state["context"]
    plan = state["plan"]
    # Apply heuristic rules or scoring
    heuristic_score = heuristic_module.evaluate(context, plan)
    state["heuristic_score"] = heuristic_score
    return {"state": state, "messages": [AIMessage(content=f"Heuristic score: {heuristic_score}")]}
```

Graph assembly remains similar to CARA, with `heuristic_evaluator` inserted before `intent_confirmer`.

---

## 🧠 Architecture Diagram

*(Replace CARA diagram with CORHA-specific diagram including Heuristic Evaluator node)*

---

## 📊 Benchmarks (Example)

| Architecture         | Token Efficiency (↓) | Task Accuracy (↑) | User Satisfaction (↑) |
| -------------------- | -------------------- | ----------------- | --------------------- |
| ReAct                | 100%                 | 81%               | 3.8                   |
| Reflexion            | 112%                 | 86%               | 4.1                   |
| **CORHA (Proposed)** | **55%**              | **95%**           | **4.8**               |

---

## 🧰 Tech Stack

| Component           | Technology                 |
| ------------------- | -------------------------- |
| Framework           | LangGraph                  |
| LLM Interface       | OpenAI / Qwen / Claude API |
| Memory (Short-Term) | Redis                      |
| Memory (Long-Term)  | Chroma / Milvus / Weaviate |
| Database Interface  | LangChain VectorStore      |
| Backend             | Python 3.10+               |
| Deployment          | FastAPI / Flask            |

---

## 🔬 Research Basis

CORHA builds upon ideas from:

* **ReAct** — Yao et al., 2022
* **Reflexion** — Shinn et al., 2023
* **RAISE** — Liu et al., 2024
* **Think-in-Memory** — Liu et al., 2023
* **Heuristic LLM Reasoning** — Chang, 2025

> CORHA unifies **contextual reasoning, heuristics, reflection, and retrieval** in one production-ready architecture.

---

## 🧩 Example Use Cases

* Tool-integrated task orchestrators (CRM, email, scheduling)
* Research assistants with persistent memory
* Multi-agent coordination with heuristics
* Knowledge-based reasoning agents

---

## 🧱 Installation

```bash
git clone https://github.com/<your-username>/CORHA.git
cd CORHA
pip install -r requirements.txt
python app.py
```

---

## 🧩 Citation

```
@article{ravikumar2025corha,
  title={CORHA: Contextual Oriented Reasoning & Heuristic Architecture for Memory-Augmented LLM Systems},
  author={Ravikumar, Rishi},
  year={2025},
  journal={Theta Research Group},
  note={Version 1.0}
}
```

---

**CORHA — Think contextually, act heuristically, reason effectively.**
