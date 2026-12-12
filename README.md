<p align="center">
  <img src="banner.svg" alt="Dan Fotsing – Data & AI Engineering Student" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3500&pause=900&color=38BDF8&center=true&vCenter=true&width=720&lines=Data+analysis+%C2%B7+SQL+%C2%B7+Power+BI+%C2%B7+Dashboards;Machine+Learning+%C2%B7+CatBoost+%C2%B7+SHAP+interpretation;LLM+pipelines+%C2%B7+RAG+assistants+%C2%B7+AI+Agents" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dan-katel-fotsing-tankou-17b722253/"><img src="https://img.shields.io/badge/LinkedIn-Dan%20Fotsing-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="https://huggingface.co/dan-fotsing"><img src="https://img.shields.io/badge/Hugging%20Face-dan--fotsing-0b1626?style=flat-square&logo=huggingface&logoColor=FFD21E"/></a>
  <a href="mailto:fotsingkatel@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-0b1626?style=flat-square&logo=gmail&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Internship-April%202027-22c55e?style=flat-square"/>
  <img src="https://img.shields.io/badge/Work--study-Sept%202027-22c55e?style=flat-square"/>
</p>

## About me

- 🎓 Data & AI engineering student at **ESILV**
- 📊 **Data**: I clean, join and analyse large datasets with **SQL and Python**, build **dashboards** (Power BI certified) and turn results into clear recommendations
- 🧠 **AI**: I train and interpret **ML models**, and build **LLM pipelines, RAG assistants and AI agents**
- 💼 **AI intern at TRUST SARL** since May 2026, in a Scrum team: data extraction, RAG assistant and AI content generation shipped in **live products**
- 🎯 Looking for a **4–6 month Data / AI internship starting April 2027** and a **work-study position from September 2027**

<p align="center"><img src="stats.svg" width="100%"/></p>

## 📊 Data analysis & Machine Learning

<table>
<tr>
<td width="50%" valign="top">

<img src="card-ml.svg" width="100%"/>

Predicting which people involved in French road accidents are **killed or seriously injured**, from **871,115 people** in official ONISR records (2019–2025), to show road authorities where to act first.

**Result:** final **CatBoost** reaches **PR-AUC 0.630** on unseen years 2024–2025, **+0.055** over a logistic baseline, with 88% of severe cases detected.

Independent CatBoost check, **SHAP** interpretation, a ranked **risk map** and **5 recommendations** for road-safety authorities.

📊 [Deep dive with charts](#-deep-dive-road-accident-severity-prediction) · 🔗 [Repository](https://github.com/Sharankohli/road-accident-severity) · ESILV team project

`Machine Learning` `CatBoost` `SHAP` `scikit-learn` `Imbalanced data`

</td>
<td width="50%" valign="top">

<img src="card-chicago.svg" width="100%"/>

Five years of crimes reported in Chicago (**1.2 million records**) analysed with the **KDD process**: cleaning, indicators, frequent pattern mining, forecasting, spatial hotspots, weather vs. crime, all gathered in an **interactive dashboard**.

🔗 [View the repository](https://github.com/Sharankohli/chicago-crimes-project) · ESILV team project

`Data analysis` `Pandas` `Apriori` `Prophet` `OPTICS` `K-means` `Dash`

</td>
</tr>
</table>

## 🚦 Deep dive: road-accident severity prediction

**Question:** among the people involved in an injury road accident in France, who will be **killed or seriously injured (KSI)**, and which situations should road authorities treat first?
**Data:** official ONISR police records 2019–2025, 28 open CSV files joined into **871,115 people** in 382,721 accidents. Only **18%** are KSI, so the target is imbalanced and models are scored with **PR-AUC**.

### Method
- **Train on 2019–2023, test once on 2024–2025**, as in real use: the test years were never used to choose a model or a threshold
- **5-fold cross-validation grouped by accident**, so people from the same crash never sit on both sides
- Preprocessing (394 columns) fitted **inside each fold**, with leakage demonstrations
- Baselines → AutoML grid search → bagging, boosting, voting, nested stacking → **CatBoost** (NeurIPS 2018, native handling of 32 categorical columns)
- **95% confidence intervals** by bootstrapping whole accidents, and paired comparisons between models

### Results on the unseen years 2024–2025

| Model | PR-AUC (95% CI) | Recall |
|---|---|---|
| No-skill level | 0.18 | – |
| Logistic baseline | 0.575 (0.570–0.580) | 0.88 |
| Random forest | 0.604 | 0.88 |
| Gradient boosting | 0.617 | 0.88 |
| **CatBoost (final)** | **0.630 (0.626–0.635)** | **0.88** |

Paired gain of CatBoost over the baseline: **+0.055** (0.052–0.058). Stable across years: 0.636 in 2024, 0.625 in 2025.

<p align="center">
  <img src="road-pr-curves.png" width="49%"/>
  <img src="road-risk-factors.png" width="49%"/>
</p>

### Model check, interpretation and recommendations
- **Independent CatBoost rebuild** with a 17-setting two-stage search: PR-AUC **0.6471** vs **0.6469** for the team's final model. Two separate implementations agree, so the result does not depend on one codebase or one lucky setting
- Found that both models ran CatBoost in **Plain**, not **Ordered**, boosting (only one of the paper's two ideas), checked on the fitted model and documented as a limitation
- **Permutation importance and SHAP** measured on accidents the model never saw: road-user type, safety equipment, obstacles, age and speed limit drive severity; time of day adds little once the place is known

<p align="center">
  <img src="road-importance.png" width="70%"/>
</p>

**Risk map** (road user × speed limit × obstacle, situations with ≥ 300 people, 95% Wilson intervals). On 80 km/h rural roads, about **2 in 3** people involved are killed or seriously injured, almost 4 times the average:

| Road user | Speed limit | Obstacle hit | People | KSI rate |
|---|---|---|---:|---:|
| Pedestrian | 90–110 km/h | none | 565 | **81%** |
| Motorcycle | 80 km/h | obstacle | 2,375 | **78%** |
| Pedestrian | 80 km/h | none | 892 | **76%** |
| Motorcycle | 80 km/h | none | 7,933 | **68%** |
| Bicycle | 80 km/h | none | 2,519 | **67%** |
| Car | 80 km/h | tree | 4,502 | **65%** |

**5 recommendations for road-safety authorities:** treat trees and roadside obstacles on 80 km/h roads · protect motorcyclists on rural roads · separate pedestrians and cyclists from fast traffic · in towns, focus on pedestrians at 50 km/h because of their volume (≈ 9,900 severe cases in 5 years) · use the model to rank situations, never to blame a place or a person.

**Demo:** the final model scores real people from the test years and shows the 3 factors that raise each score most.

<img src="road-demo.png" width="100%"/>

`Python` `CatBoost` `scikit-learn` `SHAP` `Bootstrap CIs` `Grouped CV` `Imbalanced classification` · 🔗 [Repository](https://github.com/Sharankohli/road-accident-severity) · 📄 [Report (PDF)](https://github.com/Sharankohli/road-accident-severity/blob/main/report/Report_Group_DIA1.pdf)

## 🧠 Generative AI & agents

<table>
<tr>
<td width="50%" valign="top">

<img src="card-trustworthy.svg" width="100%"/>

Companies want AI to answer data questions, without overpaying and without sending a customer a wrong figure. This project **routes** each question to the cheapest reliable LLM, makes three models **vote** when the figure matters, and calls a person when they disagree.

**Results on 20 questions:**
- **−24%** cost of calls with routing, still 20/20 right
- **3 → 0** wrong answers with a 2-of-3 vote, against the cheapest model alone
- **15/20** right and none wrong when the best model is withdrawn

🔗 [See the presentation](https://github.com/FOTSING-HUB/trustworthy-ai) · [Repository](https://github.com/TPautras/Next-Gen-AI) · ESILV team project

`LLM evaluation` `Text-to-SQL` `Model routing` `Python` `SQLite` `Groq` `OpenRouter`

</td>
<td width="50%" valign="top">

<a href="https://github.com/FOTSING-HUB/trustworthy-ai"><img src="https://raw.githubusercontent.com/FOTSING-HUB/trustworthy-ai/main/assets/hero.svg" alt="One of these two figures is wrong: two AI models answered 1,194.10 euros, the correct figure is 5,589.80 euros" width="100%"/></a>

<img src="https://raw.githubusercontent.com/FOTSING-HUB/trustworthy-ai/main/assets/benefits.svg" alt="24% lower cost, wrong answers from 3 to 0 out of 20, 15 of 20 still right when the best model is gone" width="100%"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="card-cipcre.svg" width="100%"/>

Documentation center of an NGO working in Cameroon, Togo and Benin, with an **AI assistant that answers questions on each report** and cites the page it found the answer on.

Documentation center fed by the annual reports (structured extraction of categories, countries, partners, themes) and a **RAG assistant** now live in production.

<img src="cipcre-assistant.png" width="100%"/>

🌐 [cipcre.org](https://cipcre.org/documentation) · in production

`RAG` `LLM` `Semantic search` `PDF processing`

</td>
<td width="50%" valign="top">

<img src="card-trustfolio.svg" width="100%"/>

Platform that turns a pupil's draft story (scanned or typed) into a **personalized illustrated book** with a printable PDF.

Full LLM generation pipeline (**Qwen3 14B via Ollama**, **FastAPI**) that turns the child's profile and draft into a **structured book JSON** (pages, characters, settings, image prompts with IDs that keep the illustrations consistent), which drives the image generation and the PDF layout.

<img src="trustfolio-editor.png" width="100%"/>

🌐 [trustfoliokids.com](https://trustfoliokids.com) · in production

`LLM` `Ollama` `FastAPI` `OCR` `Prompt engineering`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="card-agent.svg" width="100%"/>

Autonomous agent for the **GAIA benchmark** (Hugging Face AI Agents Course): it plans, calls tools (web search, files, code execution) and answers real-world questions.

**Result:** **60%** on the final evaluation (certificate threshold: 30%).

🤗 [Hugging Face Space](https://huggingface.co/spaces/dan-fotsing/SMOLAGENT) · personal project

`AI agents` `smolagents` `Tool use` `Python`

</td>
<td width="50%" valign="top">

<img src="card-trustbusiness.svg" width="100%"/>

Learning platform for small businesses: courses, financing, mentoring, forum and an AI assistant.

Main features:

- **AI course generator**: 5-step workflow (context, objectives, structure, content & evaluations, video script) where generative AI drafts each step
- **Search engine** across courses, mentors, forum and knowledge base
- **AI moderation** of the forum (Gemini + local fallback filter)
- **PostgreSQL migration to production** (26+ tables, Drizzle) and Dokploy deployment

<img src="tb-generator.png" width="100%"/>

🌐 [business.trustprototype.cloud](https://business.trustprototype.cloud) · internship project

`Generative AI` `Gemini` `Search` `TypeScript` `PostgreSQL`

</td>
</tr>
</table>

## 🛠️ Data infrastructure & deployment

<table>
<tr>
<td width="50%" valign="top">

<img src="card-storage.svg" width="100%"/>

Self-hosted **S3-compatible object storage (RustFS)** behind the three platforms: book illustrations, generated PDFs and the CIPCRE document library (about **3,500 files / 1.5 GB**, private access policies).

<img src="storage.png" width="100%"/>

`RustFS` `S3` `Docker`

</td>
<td width="50%" valign="top">

<img src="card-cloud.svg" width="100%"/>

Personal cloud (**Nextcloud**) containerized and deployed on **AWS** with CI/CD, then migrated to a fully local stack (MinIO, Gitea, private registry) with monitoring and a WAF.

🔗 [View the repository](https://github.com/FOTSING-HUB/nextcloud-project) · personal project

`Docker` `GitHub Actions` `AWS` `Nginx` `Loki`

</td>
</tr>
</table>

## Tech stack

- **Data** · SQL · PostgreSQL · Python (Pandas) · Power BI · Google Analytics · Excel
- **Machine Learning** · scikit-learn · CatBoost · SHAP · Prophet
- **Generative AI** · LLM (GPT, Claude, Gemini, Ollama) · RAG · embeddings · smolagents · LangGraph
- **Deployment** · FastAPI · Docker · GitHub Actions · AWS

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sklearn,pytorch,postgres,mongodb,fastapi,docker,githubactions,aws,linux&perline=10&theme=dark" />
</p>

## Certifications

| | Certification | Issuer |
|---|---|---|
| 📊 | Power BI | Microsoft |
| 📊 | Google Analytics Certification | Google Skillshop |
| 📈 | Google Analytics 4: Course & Certification | Enablers |
| 🤗 | AI Agents Course: *Fundamentals of Agents* + final GAIA agent (60%) | Hugging Face |
| 🔄 | Scrum: Agile methodology | Enablers |
| ⏳ | *In progress:* Databricks Generative AI Engineer Associate | Databricks |

## Contribution activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FOTSING-HUB/FOTSING-HUB/output/github-snake-dark.svg"/>
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/FOTSING-HUB/FOTSING-HUB/output/github-snake.svg" width="100%"/>
  </picture>
</p>
