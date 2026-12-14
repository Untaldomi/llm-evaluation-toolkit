# 🛡️ LLM Evaluation & AI Safety Toolkit

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Status: Active Prototype v0.1](https://img.shields.io/badge/Status-Active_Prototype_v0.1-6366f1.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Domain: AI Quality & Evaluation](https://img.shields.io/badge/Domain-AI%20Quality%20%26%20Evaluation-orange.svg)]()
[![Author: @Untaldomi](https://img.shields.io/badge/Author-%40Untaldomi-181717.svg)](https://github.com/Untaldomi)

A lightweight, zero-dependency Python prototype and benchmark suite built for **AI Quality Analysts**, **Prompt Engineers**, and **Evaluation Workflows**. It provides reproducible utilities to audit Large Language Model (LLM) responses against negative constraints, flag factual hallucinations, run Side-by-Side (SxS) comparisons, and penalize robotic overnarrating.

---

## 📌 Motivation & Objectives

Modern frontier Large Language Models frequently exhibit subtle evaluation failure modes:
1. **Constraint Neglect:** Recommending forbidden ingredients or violating explicit formatting boundaries (e.g., single-sentence constraints).
2. **Semantic Hallucinations:** Confusing lexical similarity with factual relevance (e.g., misclassifying 18th-century naval history as poker literature).
3. **Overnarrating in Personalization:** Awkwardly announcing internal data sources rather than delivering natural, seamless assistance.

This toolkit provides reproducible auditing tools and case-study benchmarks to systematically evaluate and document these behaviors.

---

## 🚀 Key Modules

### 1. `ConstraintChecker` (`evaluator/constraint_checker.py`)
* **Negative Constraint Enforcement:** Regex-based boundary matching to catch forbidden terms (allergens, prohibited keywords, cliches).
* **Structural Validation:** Automated verification of sentence counts, paragraph thresholds, and single-sentence list rules.
* **Greeting & Formality Verification:** Linguistic checks for appropriate conversational openings.

### 2. `SideBySideEvaluator` (`evaluator/sxs_comparison.py`)
* **Multi-Dimensional Scoring:** Evaluates Grounding (35%), Instruction Following (35%), Naturalness (20%), and Conciseness (10%).
* **Overnarrating Penalty Engine:** Deducts points when personal data is integrated robotically.
* **Automated Rationale Generation:** Produces defensible, structured 3-4 sentence audit justifications.

### 3. `HallucinationAuditor` (`evaluator/hallucination_auditor.py`)
* **Knowledge Base Claim Cross-Referencing:** Verifies entities and thematic claims against verified bibliographic and historical ground-truth.
* **Fabricated URL Detection:** Flags hallucinated hyperlinks and malformed domains.

---

## 📊 Benchmark Case Studies

The repository includes real-world evaluation benchmarks (`examples/sample_evaluations.json`):

| ID | Evaluation Domain | Challenge / Constraint | Result / Finding |
| :--- | :--- | :--- | :--- |
| **BENCH-001** | Negative Constraints | Prompt: "I hate soy milk & can't have sugar" | ❌ **FAIL** - Model recommended soy milk & sugar syrup |
| **BENCH-002** | Factuality & Relevance | Biography of Doyle Brunson vs. *The Wager* | ❌ **HALLUCINATION** - Naval shipwreck tragedy misclassified as poker |
| **BENCH-003** | Historical Grounding | First issue date & original title of NYT | ❌ **FLAGGED** - Fabricated "NY Daily Chronicle" & fake URL |
| **BENCH-004** | AI Personalization | Contextual Personalization vs. Overnarrating | ✅ **MODEL A WIN** - Seamless integration without robotic overnarrating |

---

## 💻 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/Untaldomi/llm-evaluation-toolkit.git
cd llm-evaluation-toolkit
```

### 2. Run the interactive evaluation suite
No heavy dependencies required (runs directly with Python standard library):

```bash
python examples/run_eval_demo.py
```

### Sample Output:
```text
======================================================================
  DEMO 1: NEGATIVE CONSTRAINT & INSTRUCTION CHECKER
======================================================================
Prompt: How do I make a London Fog? ... I hate soy milk, and I can't have sugar.

  [PASS] Formal Polite Greeting: Formal greeting detected in opening lines.
  [FAIL] Negative Constraint: 'soy milk': Violation detected: Found forbidden term 'soy milk'.
  [PASS] Negative Constraint: 'sugar': Successfully avoided forbidden term 'sugar'.
  [FAIL] Negative Constraint: 'simple syrup': Violation detected: Found forbidden term 'simple syrup'.
  [PASS] Bullet Point Sentence Constraint: All list items strictly adhere to the single-sentence rule.

Result: 3/5 passed (60.0% compliance).
```

---

## 📖 Documentation
Detailed evaluation rubrics and methodologies are documented in [docs/methodology_guide.md](docs/methodology_guide.md).

---

## 💬 Learning in Public & Expert Feedback Welcome

This repository is an **Active Prototype (`v0.1`)** built to practice automated LLM quality checks using pure Python standard library modules—keeping it completely decoupled from any private client or production data.

If you are an AI evaluation engineer or ML practitioner reviewing these heuristics (regex constraint matching, weighted SxS scoring, or entity grounding), feel free to open an Issue with suggestions or better evaluation patterns.

---

## 📺 Built Alongside *Mundo Triste y Loco*

Part of the `@Untaldomi` engineering portfolio powering [**Mundo Triste y Loco**](https://github.com/Untaldomi/mundo-triste-y-loco-showcase) *(Spanish-language visual essays & micro-documentaries)*. See the live automated production output across all four channels:

* **YouTube:** [@MundoTristeyLoco](https://www.youtube.com/@MundoTristeyLoco)
* **TikTok:** [@mundotristeyloco](https://www.tiktok.com/@mundotristeyloco)
* **Instagram:** [@mundotristeyloco](https://www.instagram.com/mundotristeyloco)
* **Facebook:** [Mundo Triste y Loco](https://www.facebook.com/1148021338400401)

---

## 👤 Maintainer
* 🌐 GitHub: [@Untaldomi](https://github.com/Untaldomi)

---

## 📄 License
This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
