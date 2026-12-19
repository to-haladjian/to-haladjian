# Hi, I'm Thomas-Oshagan (he/him) 👋

**Data scientist** based in the Paris area, working on LLM-powered data products in the health insurance sector.

**Goal:** a permanent data scientist role in my current company, taking LLM products from prototype to production.

🗣️ French · English

**On this page:** [What I do](#what-i-do) · [Featured project](#featured-project-métro-malin) · [Training projects](#training-projects) · [How I run a data project](#how-i-run-a-data-project) · [Skills](#skills-assessment) · [Soft skills](#soft-skills) · [Contact](#get-in-touch)

## What I do

I build production-minded data and LLM pipelines. My day-to-day work includes:

- 🧠 **LLM-based classification**: a complaint classification pipeline with French-language prompts, prompt optimization (DSPy: MIPROv2, GEPA…) and cost/quality observability with Langfuse
- 🗄️ **Data pipelines**: SQL and Python in Snowflake and Dataiku DSS (email and form processing, deduplication, data quality)
- 📄 **Document AI**: OCR, document classification and data extraction on healthcare and dental documents (object detection, rules engines)
- 📊 **Internal tools**: Dash web apps for qualification workflows and data exposure

## Featured project: Métro Malin

**A Paris metro assistant that plans routes around live disruptions and expected crowding, and explains its advice in plain French.**

[Live demo](https://metromalin.streamlit.app/) · [Repository](https://github.com/to-haladjian/metro_malin) · [Project report (French)](https://github.com/to-haladjian/metro_malin/blob/main/docs/rapport/rapport.md)

- **Problem.** Route planners optimise travel time only and show traffic messages as raw text. When a line is cut, travellers find out on the platform.
- **What I built**, alone, end to end, with open data and free services only (€0):
  - a collector that stores every traffic message every 15 minutes, because no history exists in open data;
  - a crowding forecast per station (LightGBM quantile regression, chronological validation);
  - a graph of the network that routes around disrupted sections, with a time vs crowding trade-off;
  - message understanding: rules, a fine-tuned CamemBERT and an LLM compared on 60 hand-annotated messages, the LLM now feeding live routing;
  - a tool-using agent (Pydantic AI, Gemini), a FastAPI API, a Streamlit app, a Docker image published by CI, 323 tests.
- **Key findings.**
  - On 75 real disruptions, 40% of usual routes were cut; the planner avoids all of them. Avoiding dead ends matters more than avoiding crowds (−3 to −6% exposure).
  - The forecast beats naive baselines on validation and on special days, but loses the test fold on ordinary days because network growth slowed. That result is reported and explained, not hidden.
  - The LLM reads messages best and is kept, with the rules as fallback:

![Chart comparing three message-extraction approaches on 60 hand-annotated messages. Impacts F1: LLM 0.97, CamemBERT 0.85, rules 0.78. Segments F1: 0.89, 0.85, 0.77. Cause accuracy: 0.97, 0.67, 0.82. Each score is shown with its 95% confidence interval.](https://raw.githubusercontent.com/to-haladjian/metro_malin/main/docs/rapport/figures/nlp_comparison.png)

- **Method.** CRISP-DM in deliverable increments (branches, CI, a milestone each time), needs prioritised with MoSCoW and an impact/effort matrix, KPIs and a cost scenario for scaling up (≈ $70 to $460 a month on paid tiers). Details in the report.

## Training projects

OpenClassrooms *Data Scientist – Machine Learning*. Each project starts from a business brief and ends with a presentation to a stakeholder.

| Project | What I did | Tools | Result or recommendation |
|---|---|---|---|
| [**Education data**](https://github.com/to-haladjian/OC_projet_DS_2) | Assessed whether World Bank education data can guide an EdTech company's international expansion; built a weighted country score | pandas, missingno, Plotly | Recommended the United States, Finland and Norway; weights to validate with the business |
| [**Building energy**](https://github.com/to-haladjian/OC_projet_DS_3) | Predicted the energy use of Seattle's non-residential buildings from their characteristics only | scikit-learn, XGBoost, GridSearchCV | MAE 2.8 M kBtu vs 7.1 M for a naive baseline; data leakage ruled out explicitly |
| [**Employee attrition**](https://github.com/to-haladjian/OC_projet_DS_4) | Explained and predicted resignations from three HR sources, in four modelling phases | scikit-learn, SMOTE, Optuna, SHAP | Overtime, short tenure and frequent travel drive departures: concrete levers for HR |
| [**Attrition API**](https://github.com/to-haladjian/OC_projet_DS_5) | Served the attrition model through a secured, tested REST API | FastAPI, ONNX, PostgreSQL, GitHub Actions | [Live API](https://torphinator-deploy-churn-prediction-model.hf.space/), 94% test coverage |
| [**Credit scoring**](https://github.com/to-haladjian/OC_projet_DS_6) | Built a default-risk model with a business cost (a missed default costs 10× a wrongly refused loan) | MLflow, LightGBM, XGBoost, Optuna | Decision threshold set on business cost, not on AUC; champion model registered in MLflow |
| [**Brain imaging**](https://github.com/to-haladjian/OC_projet_DS_7) | Classified brain MRI scans with only 7% labelled images: clustering, pseudo-labels, fine-tuning | PyTorch, ResNet, scikit-learn | A €5,000 labelling plan for 4 million images, based on active learning |
| [**Credit scoring in production**](https://github.com/to-haladjian/OC_projet_DS_8) | Deployed and monitored the scoring model | Hugging Face Spaces, Evidently, ONNX, Streamlit | Profiling showed 98% of response time was preprocessing, not the model |
| [**Cultural events RAG**](https://github.com/to-haladjian/OC_projet_DS_9) | Built an assistant that answers questions about upcoming cultural events | Mistral, FAISS, LangChain, FastAPI, Ragas | Faithfulness 0.79, context recall 0.90; the assistant refuses when it has no answer |
| [**SportSee LLM evaluation**](https://github.com/to-haladjian/OC_projet_DS_10) | Audited a RAG assistant, added a SQL tool for numeric questions, evaluated it against thresholds | Pydantic AI, Ragas, Logfire | Context recall on numeric questions from 0.00 to 0.67; all 4 thresholds met |
| **AI project framing** | Framed an AI proof of concept for an executive committee: needs, Azure architecture, costs, planning, GDPR | Azure pricing API, PowerPoint | Scope, budget and risks presented and defended (deck, no repository) |
| [**Crop recommendation**](https://github.com/to-haladjian/OC_projet_DS_12) | Built an app that estimates crop yields and ranks the most productive crops for a farmer's conditions | MLflow, FastAPI, Streamlit, Docker | A linear model kept after measuring that more complex ones add nothing |

## How I run a data project

1. **Frame the need** with the stakeholders, and prioritise it (MoSCoW, impact/effort).
2. **Write the evaluation protocol before modelling**: a naive baseline, a validation that matches production (chronological when time matters), confidence intervals on small test sets.
3. **Deliver in increments**: a branch, tests and CI for each step, a milestone each time.
4. **Measure, then iterate.** Examples from my projects:
   - four modelling phases for employee attrition, each justified by the previous one's results;
   - an evaluation that went from failing 2 of 4 thresholds to passing all 4 (SportSee);
   - drift monitoring and profiling before optimising (credit scoring in production);
   - three message-reading approaches compared, then the best one plugged into production (Métro Malin).
5. **Report honestly**, including unfavourable results, with their explanation.

## Skills assessment

Self-assessed, 1 to 5.

| Domain | Level | Where |
|---|---|---|
| Data preparation and analysis (pandas, SQL, statistics) | ■■■■□ 4/5 | Work, education data, attrition, Métro Malin |
| Supervised machine learning | ■■■■□ 4/5 | Building energy, attrition, credit scoring |
| Generative AI: RAG, agents, LLM evaluation | ■■■■□ 4/5 | Work, cultural events RAG, SportSee, Métro Malin |
| APIs and software engineering | ■■■■□ 4/5 | Attrition API, credit scoring in production, Métro Malin |
| MLOps (MLflow, CI/CD, Docker, monitoring) | ■■■□□ 3/5 | Credit scoring, crop recommendation, Métro Malin |
| NLP (annotation, fine-tuning, extraction) | ■■■□□ 3/5 | Work, Métro Malin |
| Forecasting and time-based validation | ■■■□□ 3/5 | Crop recommendation, Métro Malin |
| Project framing, costs, GDPR | ■■■□□ 3/5 | AI project framing, Métro Malin |
| Deep learning and computer vision | ■■□□□ 2/5 | Brain imaging |
| Graph algorithms and optimisation | ■■□□□ 2/5 | Métro Malin |

**Working on next:** time-dependent routing, production monitoring with alerts, deep learning beyond transfer learning, public speaking.

## Soft skills

- **Analysis and problem solving**: finding the real cause (a measurement bug, data leakage, preprocessing as the bottleneck)
- **Scientific honesty**: reporting unfavourable results and the limits of small test sets
- **Autonomy and project management**: an end-to-end personal project, delivered in increments
- **Communication**: turning results into recommendations for HR, product or executive audiences
- **Adapting to constraints**: everything built on free services, providers made swappable

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![Dataiku](https://img.shields.io/badge/Dataiku-2AB1AC?logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

| Area | Tools |
|---|---|
| **LLM & GenAI** | DSPy, LiteLLM, Langfuse, LangChain, Pydantic AI, FAISS, Mistral, Gemini, Ragas |
| **ML / DL** | scikit-learn, LightGBM, XGBoost, PyTorch, Hugging Face Transformers, MLflow, Optuna, SHAP |
| **Data** | pandas, SQL, Snowflake, Dataiku DSS, Supabase, Label Studio |
| **Apps & APIs** | FastAPI, Streamlit, Dash |
| **Engineering** | Docker, GitHub Actions (CI/CD), pytest, REST APIs, Grafana, Jenkins |

## Beyond code

🧗 Bouldering · 🏙️ Urbanism and Paris development projects · 🪴 Houseplants

## Get in touch

- 💼 [LinkedIn](https://www.linkedin.com/in/tohaladjian)
- ✉️ thomas.haladjian@gmail.com
