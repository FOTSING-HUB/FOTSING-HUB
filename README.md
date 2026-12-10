<p align="center">
  <img src="banner.svg" alt="Dan Fotsing – Data & AI Engineering Student · Full-Stack Developer" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3500&pause=900&color=38BDF8&center=true&vCenter=true&width=720&lines=LLM+pipelines+and+RAG+assistants+in+production;Machine+Learning+%C2%B7+AI+Agents+%C2%B7+Data+Engineering;Full-stack%3A+Next.js+%C2%B7+FastAPI+%C2%B7+PostgreSQL+%C2%B7+Docker" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dan-katel-fotsing-tankou-17b722253/"><img src="https://img.shields.io/badge/LinkedIn-Dan%20Fotsing-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="https://huggingface.co/dan-fotsing"><img src="https://img.shields.io/badge/Hugging%20Face-dan--fotsing-0b1626?style=flat-square&logo=huggingface&logoColor=FFD21E"/></a>
  <a href="mailto:fotsingkatel@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-0b1626?style=flat-square&logo=gmail&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Internship-April%202027-22c55e?style=flat-square"/>
</p>

## About me

- 🎓 Data & AI engineering student at **ESILV**
- 💼 **AI / full-stack intern at TRUST SARL** since May 2026, in a Scrum team: LLM pipelines, RAG assistant, AI content generation and search shipped in **live products**
- 🧠 I build **AI agents** and train **ML models**, then put them into production with the full-stack application and infrastructure around them
- 🎯 Looking for a **4–6 month Data / AI internship starting April 2027**

<p align="center"><img src="stats.svg" width="100%"/></p>

## 🧠 AI & Machine Learning projects

<table>
<tr>
<td width="50%" valign="top">

<img src="card-trustfolio.svg" width="100%"/>

Platform that turns a pupil's draft story (scanned or typed) into a **personalized illustrated book** with a printable PDF.

Full LLM generation pipeline (**Qwen3 14B via Ollama**, **FastAPI**) that turns the child's profile and draft into a **structured book JSON** (pages, characters, settings, image prompts with IDs that keep the illustrations consistent), which drives the image generation and the PDF layout.

<img src="trustfolio-editor.png" width="100%"/>

🌐 [trustfoliokids.com](https://trustfoliokids.com) · in production

`LLM` `Ollama` `FastAPI` `OCR` `Prompt engineering`

</td>
<td width="50%" valign="top">

<img src="card-cipcre.svg" width="100%"/>

Documentation center of an NGO working in Cameroon, Togo and Benin, with an **AI assistant that answers questions on each report** and cites the page it found the answer on.

Documentation center fed by the annual reports (structured extraction of categories, countries, partners, themes) and a **RAG assistant** now live in production.

<img src="cipcre-assistant.png" width="100%"/>

🌐 [cipcre.org](https://cipcre.org/documentation) · in production

`RAG` `LLM` `Semantic search` `PDF processing`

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

<img src="card-ml.svg" width="100%"/>

Predicting which people involved in French road accidents are **killed or seriously injured**, from **871,115 people** in official ONISR records (2019–2025), to show road authorities where to act first.

**Result:** final **CatBoost** reaches **PR-AUC 0.630** on unseen years 2024–2025, **+0.055** over a logistic baseline, with 88% of severe cases detected.

- **Independent CatBoost** rebuild (17-setting search): PR-AUC 0.6471 vs 0.6469 for the team model, confirming the result
- **SHAP and permutation importance** turned into a ranked **risk map**: on 80 km/h roads, 2 in 3 people are killed or seriously injured
- **5 recommendations** for road-safety authorities and a demo explaining each prediction

<img src="road-final-test.png" width="100%"/>

🔗 [View the repository](https://github.com/Sharankohli/road-accident-severity) · ESILV team project

`Machine Learning` `CatBoost` `SHAP` `scikit-learn` `Imbalanced data`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="card-chicago.svg" width="100%"/>

Five years of crimes reported in Chicago (**1.2 million records**) analysed with the **KDD process**: cleaning, indicators, frequent pattern mining, forecasting, spatial hotspots, weather vs. crime, all gathered in an interactive dashboard.

🔗 [View the repository](https://github.com/Sharankohli/chicago-crimes-project) · ESILV team project

`Pandas` `Apriori` `Prophet` `OPTICS` `K-means` `Dash`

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

## 🛠️ Full-stack & infrastructure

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

<br/>

**StudyMatch**: peer-tutoring platform (MERN), backend in Express and MongoDB.
`Express` `MongoDB`


</td>
</tr>
</table>

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,fastapi,postgres,mongodb,nextjs,react,ts,nodejs,bun,docker,githubactions,aws,nginx,linux&perline=8&theme=dark" />
</p>

## Certifications

| | Certification | Issuer |
|---|---|---|
| 🤗 | AI Agents Course: *Fundamentals of Agents* + final GAIA agent (60%) | Hugging Face |
| 📊 | Google Analytics Certification | Google Skillshop |
| 📈 | Google Analytics 4: Course & Certification | Enablers |
| 🔄 | Scrum: Agile methodology | Enablers |
| ⏳ | *In progress:* Databricks Generative AI Engineer Associate | Databricks |

## Contribution activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FOTSING-HUB/FOTSING-HUB/output/github-snake-dark.svg"/>
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/FOTSING-HUB/FOTSING-HUB/output/github-snake.svg" width="100%"/>
  </picture>
</p>
