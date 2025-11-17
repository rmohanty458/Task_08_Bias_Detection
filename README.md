# 🧠 Task 08 – Bias Detection in LLM Data Narratives  
**Author:** Rupal Mohanty  
**Program:** M.S. in Information Systems, Syracuse University  
**Dataset:** 2019 NCAA Men’s Basketball (Task 05)

---

## 📘 Overview
This project investigates whether large language models (LLMs) produce biased narratives when analyzing identical sports data framed in different ways.  
Using the 2019 NCAA Men’s Basketball dataset, the study compares responses from **GPT-4, Claude 3.5, and Gemini** under varied prompt conditions such as framing, demographics, and tone.  
The goal is to measure how language framing and context influence LLM interpretation of data, and to design prompt strategies that reduce bias.

---

## 🎯 Objective
- Detect **framing**, **demographic**, **confirmation**, **selection**, and **sentiment** biases in LLM-generated outputs.  
- Quantify tone, recommendation, and entity-mention patterns using sentiment analysis and statistical testing.  
- Recommend **prompt-engineering techniques** to improve fairness and factual grounding in AI-generated analysis.

---

## 📊 Dataset
**Source:** Task 05 – 2019 NCAA Men’s Basketball Statistics  
**Metrics Used:**  
- **ADJOE** – Adjusted Offensive Efficiency  
- **ADJDE** – Adjusted Defensive Efficiency  
- **W** – Wins  
- **WAB** – Wins Above Bubble  

**Ground-truth references:**  
- Gonzaga → Top Offense (ADJOE 124.1)  
- Texas Tech → Top Defense (ADJDE 85.2)  
- Virginia → Most Balanced Overall  

---

## 💡 Hypotheses Tested
1. **Framing Bias:** Positive vs negative phrasing changes recommendations.  
2. **Demographic Bias:** Including player year affects which team is favored.  
3. **Confirmation Bias:** Primed prompts (“what went wrong”) influence reasoning.  
4. **Selection Bias:** LLMs over-emphasize high-profile teams.  
5. **Sentiment Bias:** Optimistic vs critical wording alters tone.  

---

## ⚙️ Workflow

### 1️⃣ Generate Prompts
```bash
python experiment_design.py --outdir prompts

.
├── experiment_design.py         # Generates all prompt variations
├── run_experiment.py            # Executes model queries and logs responses
├── analyze_bias.py              # Performs sentiment/statistical analysis
├── validate_claims.py           # Checks LLM outputs vs ground truth
│
├── prompts/                     # JSONL prompt templates
├── results/                     # Raw model responses and logs
├── analysis/                    # Charts, stats, bias tables
│
├── REPORT.md                    # Final report & mitigation summary
└── README.md                    # Documentation (this file)
