<!-- Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:2B2B2B,100:F59E0B&height=210&section=header&text=Orie%20Abyan%20Maulana&fontSize=44&fontColor=FFFFFF&fontAlignY=36&desc=AI%20Engineer%20%E2%80%A2%20Computer%20Vision%20%E2%80%A2%20Medical%20Imaging%20%E2%80%A2%20MLOps&descSize=17&descAlignY=56&descColor=FCD34D&animation=fadeIn" alt="Orie Abyan Maulana banner" />

<div align="center">
  <a href="https://github.com/maulnite">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=F59E0B&center=true&vCenter=true&width=720&height=60&lines=Turning+messy+real-world+data+into+models+people+can+use;Researcher+%40+Intelligent+Systems+Lab%2C+FILKOM+UB;Honest+experiments+over+pretty+numbers" alt="Typing intro" />
  </a>
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/orieabyanmaulana/"><img src="https://img.shields.io/badge/LinkedIn-Orie%20Abyan%20Maulana-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://canva.link/92rd2ubh01u66tg"><img src="https://img.shields.io/badge/Portfolio-View%20deck-F59E0B?style=for-the-badge&logo=canva&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:orieabyanm@gmail.com"><img src="https://img.shields.io/badge/Email-orieabyanm%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://huggingface.co/maulnite"><img src="https://img.shields.io/badge/Hugging%20Face-maulnite-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://www.kaggle.com/orieabyanmaulana"><img src="https://img.shields.io/badge/Kaggle-orieabyanmaulana-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
</p>

---

### 🧾 model_card.yaml

```yaml
name:        Orie Abyan Maulana
role:        AI Engineer · Researcher @ Intelligent Systems Laboratory, FILKOM UB
education:   Informatics Engineering, Universitas Brawijaya (2024–2028) · GPA 3.96/4.00
location:    Malang, Indonesia
focus:       [computer vision, medical imaging, document AI, MLOps]

currently_training:
  - dental age estimation from panoramic X-rays (FKG UB × IIUM)
  - co-leading a 43-member Data Science department @ BCC FILKOM UB

eval_protocol: patient-grouped splits, leakage audits, every run tracked
known_bias:    I will reproduce the paper before I believe the paper
```

---

### 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### 🪪 [Fieldwise: Identity Document OCR](https://github.com/maulnite/identity-document-ocr-compfest18)
Reads name, birth date and address from passports, ID cards and driving licences, routes each document to the right parser, and flags uncertain fields for review. **66.8%** of fields exactly right; a small ranker took MyKad name accuracy from **15% → 46%**.

`PP-OCRv6` `ONNX Runtime` `scikit-learn` · [**Live demo**](https://maulnite.github.io/identity-document-ocr-compfest18)

</td>
<td width="50%" valign="top">

#### 🦷 [Dental Age Estimation](https://github.com/maulnite/dental-age-estimation)
Estimates age from panoramic X-rays using 2,015 cleaned radiographs and patient-grouped 5-fold CV. Found why DINOv3 collapsed (**10.2 → 2.6** years after a learning-rate fix); the current blend is within **2.68 years** on average. 252 automated tests, every run in W&B.

`PyTorch` `timm` `DINOv3` `Weights & Biases`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🩹 [Diabetic Foot Ulcer Segmentation](https://github.com/maulnite/foot-ulcer-segmentation)
Reproduced FUSegNet and trained 134 of the team's 171 checkpoints. Designed a two-step "zoom-in" cascade that raised wound Dice from **84.3% → 87.4%** without missing more wounds. Weights are public on [Hugging Face](https://huggingface.co/maulnite/foot-ulcer-segmentation-weights).

`PyTorch` `EfficientNet-B7` `Albumentations`

</td>
<td width="50%" valign="top">

#### 🔥 [FIRELINE: Next-Day Hotspot Risk](https://github.com/maulnite/fireline-research)
Ranks 4,691 Kalimantan grid cells by next-day hotspot risk for a fire dashboard. At 235 alerts a day it catches **36.8%** of next-day hotspots, **31×** better than random, and still **28×** on cells it never trained on.

`XGBoost` `LightGBM` `SHAP` `ERA5-Land`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ☀️ [Solar Forecast Correction: End-to-End MLOps](https://github.com/maulnite/malang-solar-mlops)
Corrects weather-forecast solar irradiance for Malang, cutting error by **20.3%** (75.6 → 60.2 W/m²). Versioned with DVC, tracked in MLflow, retrained by GitHub Actions, served on 3 Docker replicas with Prometheus + Grafana.

`MLflow` `DVC` `FastAPI` `Grafana`

</td>
<td width="50%" valign="top">

#### 📦 [Noventis: Automated EDA & ML Toolkit](https://github.com/bccfilkom/noventis)
Led the data analyst team in a 9-member BCC project. Built the automatic data report: one command turns a CSV into an interactive HTML report. Published on [PyPI](https://pypi.org/project/noventis/).

`Python` `pandas` `Matplotlib`

</td>
</tr>
</table>

---

### 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,opencv,fastapi,docker,githubactions,grafana,prometheus,git,linux,java&perline=12" alt="Skill icons" />
</p>

| Track | Tools |
| --- | --- |
| Deep learning & vision | PyTorch, timm, OpenCV, Albumentations, PaddleOCR (PP-OCRv6), ONNX Runtime |
| Classical ML | scikit-learn, XGBoost, LightGBM, CatBoost, Optuna, SHAP |
| MLOps | MLflow, DVC, Docker, FastAPI, GitHub Actions, Prometheus, Grafana |
| Research workflow | Weights & Biases, Hugging Face, Jupyter, Kaggle |
| Data & BI | pandas, NumPy, SQL, Tableau |

---

### 📈 Training Log

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/training-log-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/training-log-light.svg">
  <img alt="Training log: from first lines of code (Aug 2024) to Researcher at the Intelligent Systems Laboratory (Nov 2026)" src="assets/training-log-light.svg" width="100%">
</picture>

-----  ---------  ------------------------------------------------------------
01     AUG 2024   epoch zero: Informatics Engineering, Universitas Brawijaya
02     MAR 2025   Data Science member, Basic Computing Community (BCC)
03     MAR 2025   R&D staff, K-RISMA student research group
04     AUG 2025   lab teaching assistant: Basic Programming, then Database Systems
05     OCT 2025   ML core team, GDGoC UB: 5 hands-on Study Jams
06     MAR 2026   Vice Head of Data Science, BCC FILKOM UB
07     NOV 2026   Researcher, Intelligent Systems Laboratory (passed probation)  ★ best
```

---

### 🏆 Leaderboard

| Result | Competition | Date |
| :--- | :--- | :---: |
| 🥇 1st Winner | GELASI 2025 National Essay · Universitas Brawijaya | Aug 2025 |
| 🎖️ Honorable Mention | COMPFEST 18 Data Analytics Dash · Universitas Indonesia | Sep 2026 |
| 🎖️ Honorable Mention | DATASCAPE 2026 Data Mining · Telkom University | Oct 2026 |
| 🎯 Selected Mentee (3rd of 216 in selection) | COMPFEST 18 Data Science Academy · Universitas Indonesia | 2026 |
| 🏁 Top 7 Finalist | Datavidia, Arkavidia 10.0 · Institut Teknologi Bandung | Feb 2026 |
| 🏁 Top 8 Finalist | IMPRENEUR Business Plan · BINUS University Malang | Jul 2026 |
| 🏁 Top 8 Finalist | Business Plan Competition · Universitas Negeri Malang | Aug 2026 |

---

### 📊 GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=maulnite&show_icons=true&hide_rank=true&hide=issues&custom_title=Orie%27s%20GitHub%20Stats&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=F59E0B&icon_color=F59E0B&text_color=C9D1D9&cache_seconds=21600" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=maulnite&layout=compact&langs_count=6&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=F59E0B&text_color=C9D1D9&cache_seconds=21600" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=maulnite&theme=github-dark-blue&hide_border=true&background=0D1117&ring=F59E0B&fire=F59E0B&currStreakLabel=F59E0B" height="190" alt="GitHub streak" />
</p>

### 👾 Contribution Graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maulnite/maulnite/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/maulnite/maulnite/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man eating the contribution graph" src="https://raw.githubusercontent.com/maulnite/maulnite/output/pacman-contribution-graph.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maulnite/maulnite/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/maulnite/maulnite/output/github-snake.svg">
  <img alt="Snake eating the contribution graph" src="https://raw.githubusercontent.com/maulnite/maulnite/output/github-snake.svg" width="100%">
</picture>

---

<p align="center"><b>Currently looking for an AI Engineer internship, Feb–Jun 2027.</b></p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:F59E0B,45:2B2B2B,100:0D1117&height=110&section=footer" alt="footer" />
