<div align="center">

<!-- Futuristic Animated Data Science HUD Banner -->
<img src="./assets/hero-banner.svg" alt="Paskalis Farel Nata — Future Data Scientist" width="100%" />

<br />

<!-- Dynamic Animated Typing Tagline -->
<a href="https://github.com/paskalisfarelnata">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1100&color=38BDF8&center=true&vCenter=true&multiline=false&repeat=true&width=760&height=42&lines=Turning+Raw+Data+into+Future+Intelligence+%E2%9C%A8;Building+Automated+EDA+%26+Interactive+Streamlit+Apps+%F0%9F%93%8A;Statistical+Modeling+%E2%80%A2+Machine+Learning+%E2%80%A2+Visualization+%F0%9F%94%AC;Data+Science+%26+Analytics+Enthusiast+%40+ITSB+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br />

<!-- Quick Navigation & Status Badges -->
<p>
  <a href="#-interactive-lab-console"><img src="https://img.shields.io/badge/LAB_CONSOLE-EXPLORE-0EA5E9?style=for-the-badge&logo=python&logoColor=white" alt="Lab Console" /></a>
  <a href="#-featured-research--projects"><img src="https://img.shields.io/badge/PROJECTS-FEATURED-6366F1?style=for-the-badge&logo=streamlit&logoColor=white" alt="Projects" /></a>
  <a href="#-data-science-toolkit"><img src="https://img.shields.io/badge/TECH_STACK-MATRIX-F59E0B?style=for-the-badge&logo=plotly&logoColor=white" alt="Tech Stack" /></a>
  <a href="#-live-github-telemetry"><img src="https://img.shields.io/badge/TELEMETRY-LIVE-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Live Telemetry" /></a>
</p>

</div>

---

## 🧪 Interactive Lab Console

> 💡 *Klik panel di bawah ini untuk membuka konsol interaktif & detail riset saya.*

<details open>
<summary><b>⚡ <code>$ python about_farel.py</code> — Executive Profile & Vision</b></summary>
<br />

```python
from dataclasses import dataclass, field
from typing import List


@dataclass
class FutureDataScientist:
    name: str = "Paskalis Farel Nata"
    handle: str = "@paskalisfarelnata"
    campus: str = "Institut Teknologi Sains Bandung (ITSB)"
    mission: str = "Transforming noisy datasets into automated, human-centric intelligence."
    core_focus: List[str] = field(default_factory=lambda: [
        "Automated Exploratory Data Analysis (Auto-EDA)",
        "Statistical Sampling, Survey & Quantitative Research",
        "Interactive Data Applications (Streamlit & Plotly)",
        "Predictive Modeling & Machine Learning Pipelines",
    ])
    currently_leveling_up: List[str] = field(default_factory=lambda: [
        "End-to-End Machine Learning & Feature Engineering",
        "AI-Powered Analytics & Modern Data Apps",
        "Data Storytelling & Executive BI Dashboards",
    ])

    def status(self) -> str:
        return "🟢 Open for Data Science Collaborations, Research & Analytics Projects"


if __name__ == "__main__":
    farel = FutureDataScientist()
    print(farel.status())
```

</details>

<details>
<summary><b>🗺️ <code>$ cat future_roadmap.md</code> — Future Data Scientist Trajectory</b></summary>
<br />

| Phase | Domain | Key Focus & Milestones | Status |
| :---: | :--- | :--- | :---: |
| **01** | **Statistical Foundations** | Sampling Techniques, Quantitative Survey Research, Hypothesis Testing (`SciPy`, `Statsmodels`) | `██████████` **Active** |
| **02** | **Automated Analytics & BI** | Auto-EDA Systems, Dynamic Dashboards, Automated PDF/Excel Reports (`Streamlit`, `Plotly`, `Tableau`) | `█████████░` **Building** |
| **03** | **Applied Machine Learning** | Supervised/Unsupervised Pipelines, Model Evaluation & Feature Engineering (`Scikit-learn`) | `███████░░░` **Scaling** |
| **04** | **Future AI & Data Systems** | LLM-Augmented Analytics, Intelligent Data Agents & Production Data Apps | `█████░░░░░` **Exploring** |

</details>

---

## ⚙️ End-to-End Data Science Pipeline

<div align="center">
  <img src="./assets/data-pipeline.svg" alt="Data Science Pipeline Architecture" width="100%" />
</div>

---

## 🚀 Featured Research & Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/paskalisfarelnata/EDA-Auto-Dashboard-">EDA-Auto-Dashboard</a></h3>
      <p><b>Automated Exploratory Data Analysis & Interactive Analytics Platform</b></p>
      <p>Aplikasi analitik otomatis berbasis <b>Python & Streamlit</b> yang mempercepat proses eksplorasi dataset—lengkap dengan visualisasi interaktif, analisis statistik, pemodelan dasar, hingga ekspor laporan otomatis ke <b>PDF & Excel</b>.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=38BDF8" />
        <img src="https://img.shields.io/badge/Streamlit-0F172A?style=flat-square&logo=streamlit&logoColor=FF4B4B" />
        <img src="https://img.shields.io/badge/Plotly-0F172A?style=flat-square&logo=plotly&logoColor=818CF8" />
        <img src="https://img.shields.io/badge/Scikit--Learn-0F172A?style=flat-square&logo=scikitlearn&logoColor=FBBF24" />
        <img src="https://img.shields.io/badge/Statsmodels-0F172A?style=flat-square&logo=scipy&logoColor=34D399" />
      </p>
      <details>
        <summary>🔎 <i>Inspect Architecture</i></summary>
        <ul>
          <li>Modular structure: <code>backend/</code>, <code>frontend/</code>, <code>data/</code>, <code>outputs/</code></li>
          <li>Interactive grids via <code>streamlit-aggrid</code> & static export via <code>kaleido</code></li>
          <li>Automated report generation with <code>fpdf2</code>, <code>reportlab</code>, <code>xlsxwriter</code> & <code>jinja2</code></li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>🔬 <a href="https://github.com/paskalisfarelnata/Teknik-Sampling-dan-Survei-">Teknik Sampling & Survei (ITSB)</a></h3>
      <p><b>Quantitative Research: Social Media Impact on Academic Focus</b></p>
      <p>Penelitian kuantitatif terhadap <b>79 responden mahasiswa ITSB</b> untuk mengukur pengaruh penggunaan media sosial terhadap konsentrasi belajar—mulai dari desain kuesioner, <i>data cleaning</i>, analisis statistik di <b>Google Colab</b>, hingga visualisasi di <b>Tableau Public</b>.</p>
      <p>
        <img src="https://img.shields.io/badge/Statistics-0F172A?style=flat-square&logo=googlescholar&logoColor=38BDF8" />
        <img src="https://img.shields.io/badge/Google_Colab-0F172A?style=flat-square&logo=googlecolab&logoColor=FBBF24" />
        <img src="https://img.shields.io/badge/Tableau-0F172A?style=flat-square&logo=tableau&logoColor=818CF8" />
        <img src="https://img.shields.io/badge/Survey_Research-0F172A?style=flat-square&logo=databricks&logoColor=34D399" />
      </p>
      <details>
        <summary>🔎 <i>Inspect Methodology</i></summary>
        <ul>
          <li>Structured raw & cleaned survey datasets (<code>kuesioner_medsos_CLEAN.csv</code>)</li>
          <li>Reproducible statistical workflow linked to Google Colab & Tableau Public</li>
          <li>Executive slide presentation summarizing academic impact findings</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## 🧠 Data Science Toolkit

<div align="center">

<p>
  <img src="https://skillicons.dev/icons?i=py,html,css,git,github,vscode&theme=dark" alt="Core Languages & Tools" />
</p>

</div>

<details open>
<summary><b>📦 Click to Toggle Full Stack Matrix (Libraries & Platforms)</b></summary>
<br />

<div align="center">

| Category | Technologies & Libraries |
| :--- | :--- |
| **Data Manipulation & Math** | ![Python](https://img.shields.io/badge/Python-0B132B?style=for-the-badge&logo=python&logoColor=38BDF8) ![Pandas](https://img.shields.io/badge/Pandas-0B132B?style=for-the-badge&logo=pandas&logoColor=A5B4FC) ![NumPy](https://img.shields.io/badge/NumPy-0B132B?style=for-the-badge&logo=numpy&logoColor=67E8F9) ![SciPy](https://img.shields.io/badge/SciPy-0B132B?style=for-the-badge&logo=scipy&logoColor=60A5FA) |
| **Machine Learning & Stats** | ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-0B132B?style=for-the-badge&logo=scikitlearn&logoColor=FBBF24) ![Statsmodels](https://img.shields.io/badge/Statsmodels-0B132B?style=for-the-badge&logo=python&logoColor=34D399) ![Google Colab](https://img.shields.io/badge/Google_Colab-0B132B?style=for-the-badge&logo=googlecolab&logoColor=F59E0B) |
| **Visualization & Data Apps** | ![Streamlit](https://img.shields.io/badge/Streamlit-0B132B?style=for-the-badge&logo=streamlit&logoColor=FF4B4B) ![Plotly](https://img.shields.io/badge/Plotly-0B132B?style=for-the-badge&logo=plotly&logoColor=818CF8) ![Tableau](https://img.shields.io/badge/Tableau-0B132B?style=for-the-badge&logo=tableau&logoColor=38BDF8) ![Matplotlib](https://img.shields.io/badge/Matplotlib_%26_Seaborn-0B132B?style=for-the-badge&logo=python&logoColor=FDE68A) |
| **Reporting & Automation** | ![Jinja2](https://img.shields.io/badge/Jinja2-0B132B?style=for-the-badge&logo=jinja&logoColor=F87171) ![PDF Reports](https://img.shields.io/badge/ReportLab_%2F_FPDF2-0B132B?style=for-the-badge&logo=adobeacrobatreader&logoColor=FB7185) ![Excel Automation](https://img.shields.io/badge/OpenPyXL_%2F_XlsxWriter-0B132B?style=for-the-badge&logo=microsoftexcel&logoColor=34D399) |

</div>

</details>

---

## 📡 Live GitHub Telemetry

<div align="center">

<!-- Live Contribution Time-Series Graph -->
<a href="https://github.com/paskalisfarelnata">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=paskalisfarelnata&bg_color=070c1a&color=38bdf8&line=fbbf24&point=22d3ee&area=true&area_color=1e3a8a&hide_border=true&custom_title=Paskalis%20Farel%20Nata%20%E2%80%94%20Contribution%20Time-Series" alt="Contribution Activity Graph" width="100%" />
</a>

<br /><br />

<!-- Animated Contribution Snake (auto-updated daily by GitHub Actions) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/paskalisfarelnata/paskalisfarelnata/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/paskalisfarelnata/paskalisfarelnata/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub Contribution Grid Snake Animation" src="https://raw.githubusercontent.com/paskalisfarelnata/paskalisfarelnata/output/github-contribution-grid-snake-dark.svg" />
</picture>

<br /><br />

<!-- Futuristic Animated Footer Wave -->
<img src="./assets/footer-wave.svg" alt="Footer Wave" width="100%" />

</div>
