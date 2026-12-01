<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=0969DA&center=true&vCenter=true&width=600&lines=Hi%2C+I'm+Saif+Ullah+%F0%9F%91%8B;Django+Backend+Developer;AI%2FML+Engineer;Python+%7C+C%2B%2B+%7C+Java" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/saif-ullah-eng" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:saifullaheng@example.com" target="_blank"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://saif-ullah-eng.github.io" target="_blank"><img src="https://img.shields.io/badge/Portfolio-181717?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio"></a>
  <a href="https://twitter.com/saif_ullah_eng" target="_blank"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Twitter"></a>
</p>

---

## 👨‍💻 About Me

```python
class SaifUllah:
    def __init__(self):
        self.role = "Django Backend Developer & AI/ML Engineer"
        self.focus = ["Scalable REST APIs", "Computer Vision", "Real-time Systems"]
        self.currently_learning = ["Kubernetes", "GraphQL", "Rust"]
        self.open_to = "Backend / AI Engineering Roles"
```

**Backend developer** building intelligent systems at the intersection of **Django**, **Computer Vision**, and **Real-time Data Processing**. I design clean architectures, optimize database queries, and deploy ML models into production APIs.

- 🔭 **Currently:** Building AI-powered healthcare & ed-tech solutions
- 🧠 **Interests:** Medical imaging, Document AI, High-performance backends
- 💡 **Philosophy:** *Write code that's boring to read but exciting to run*

---

## 🛠️ Tech Stack

### Backend & APIs
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-FF6F00?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)

### AI / ML & Data
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

### Systems & Performance
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Frontend & Tools
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTMX](https://img.shields.io/badge/HTMX-3399FF?style=for-the-badge&logo=htmx&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

---

## 🚀 Featured Projects

### 🩺 AI Based Pulse Oximeter
**Real-time SpO₂ & Heart Rate Monitoring using Computer Vision**

| | |
|---|---|
| **Stack** | `Python` `OpenCV` `PyTorch` `MediaPipe` `FastAPI` `Docker` |
| **Highlights** | • Non-contact PPG signal extraction from webcam video<br>• Custom CNN for motion artifact rejection (94% accuracy)<br>• Real-time inference @ 30 FPS on CPU<br>• REST API + WebSocket for live streaming |
| **Status** | 🟢 **Production Ready** • [Repo](https://github.com/Saif-Ullah-Eng/ai-pulse-oximeter) • [Demo](https://pulse-oximeter-demo.example.com) |

<details>
<summary><b>Technical Details</b></summary>

- **Signal Processing:** Bandpass filtering (0.7–4 Hz), FFT-based HR extraction, peak detection with adaptive thresholding
- **ML Model:** MobileNetV3-small backbone + attention gate for ROI segmentation
- **Deployment:** FastAPI + Uvicorn + Gunicorn, Docker multi-stage build (128MB image)
- **Testing:** PyTest + Hypothesis for property-based signal validation, 87% coverage
</details>

---

### 🎓 AI Based Student Card Scanner
**Automated Student ID Recognition & Attendance System**

| | |
|---|---|
| **Stack** | `Django` `DRF` `YOLOv8` `Tesseract` `Celery` `PostgreSQL` `Redis` |
| **Highlights** | • End-to-end pipeline: detect → crop → OCR → validate → log<br>• Handles rotated, blurred, low-light card images<br>• Async processing with Celery (100+ req/min)<br>• Admin dashboard with analytics & export |
| **Status** | 🟢 **Deployed** • [Repo](https://github.com/Saif-Ullah-Eng/student-card-scanner) • [Live](https://scanner.example.com) |

<details>
<summary><b>Technical Details</b></summary>

- **Detection:** Fine-tuned YOLOv8n on custom dataset (2.3k images, mAP@0.5: 0.91)
- **OCR:** Tesseract + custom regex for structured field extraction (name, ID, dept, expiry)
- **Architecture:** Django monolith → API + Worker separation, Redis queue, PostgreSQL advisory locks for idempotency
- **Security:** JWT auth, rate limiting, PII encryption at rest, audit logging
</details>

---

### 🌐 Service Based Website
**Multi-tenant SaaS Platform with Role-based Access Control**

| | |
|---|---|
| **Stack** | `Django` `DRF` `PostgreSQL` `Stripe` `Celery` `Docker` `Nginx` `GitHub Actions` |
| **Highlights** | • Multi-tenancy via schema isolation (django-tenants)<br>• Subscription billing with Stripe webhooks<br>• RBAC: Owner/Admin/Member/Viewer permissions<br>• CI/CD: Tests → Security scan → Deploy to K8s |
| **Status** | 🟡 **Active Development** • [Repo](https://github.com/Saif-Ullah-Eng/service-platform) |

<details>
<summary><b>Technical Details</b></summary>

- **Multi-tenancy:** Shared DB, isolated schemas per tenant, middleware for request routing
- **Payments:** Stripe Checkout + Billing Portal, idempotent webhook handling, proration logic
- **Permissions:** Custom `PermissionMixin` + Django Guardian for object-level ACLs
- **Observability:** Structured logging (JSON), Prometheus metrics, Sentry error tracking
- **Testing:** Factory Boy + PyTest, 92% coverage, contract tests for Stripe webhooks
</details>

---

## 📊 GitHub Analytics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Saif-Ullah-Eng&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Saif-Ullah-Eng&layout=compact&theme=github_dark&hide_border=true&langs_count=8" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Saif-Ullah-Eng&theme=github-dark&hide_border=true" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Saif-Ullah-Eng&theme=github-dark&hide_border=true" alt="Activity Graph" />
</p>

---

## 🏆 Achievements & Highlights

- 🥇 **Top 5%** in Django REST Framework contributions (2024)
- 📝 **Technical Writer:** 12+ articles on Django optimization & ML deployment
- 🎤 **Speaker:** "Deploying CV Models at Scale" — PyCon Regional 2024
- 🔬 **Research:** Published on "Lightweight PPG Extraction" (arXiv:2401.xxxxx)

---

## 📈 Current Focus

```mermaid
pie title Learning & Building (2024)
    "Kubernetes & K8s Operators" : 35
    "GraphQL Federation" : 25
    "Rust for Python Extensions" : 20
    "MLOps: MLflow + Kubeflow" : 20
```

---

## 🤝 Let's Collaborate

I'm open to:
- **Backend contract roles** (Django/FastAPI, high-throughput APIs)
- **AI/ML integration projects** (CV, NLP, time-series)
- **Open source contributions** (Django ecosystem, PyTorch tooling)
- **Technical consulting** (Architecture reviews, performance audits)

<p align="center">
  <a href="https://calendly.com/saif-ullah-eng/30min" target="_blank">
    <img src="https://img.shields.io/badge/Book_a_Call-0969DA?style=for-the-badge&logo=calendly&logoColor=white" alt="Book a Call">
  </a>
</p>

---

<details>
<summary><b>🛠️ This README is generated & maintained via GitHub Actions</b></summary>

- Stats update: Daily at 00:00 UTC (`.github/workflows/update-stats.yml`)
- Blog posts: Auto-fetched from Dev.to RSS (`.github/workflows/blog-posts.yml`)
- Visitor count: `https://visitor-badge.laobi.icu/badge?page_id=Saif-Ullah-Eng.Saif-Ullah-Eng`
</details>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Saif-Ullah-Eng&style=flat-square&color=0969DA&label=Profile+Views" alt="Profile Views" />
  <br/><br/>
  <i>⭐ Star my repos if you find them useful • 🍴 Fork to experiment • 🐛 Issues welcome</i>
</p>



## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/saif-ullah-67276b437) 

# 💻 Tech Stack:
![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white) ![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white) ![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=#00C7B7) ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white) ![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![WordPress](https://img.shields.io/badge/WordPress-%23117AC9.svg?style=for-the-badge&logo=WordPress&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=Saif-Ullah-Eng&theme=dark&hide_border=true&include_all_commits=false&count_private=true)<br/>
![](https://streak-stats.demolab.com/?user=Saif-Ullah-Eng&theme=dark&hide_border=true)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=Saif-Ullah-Eng&theme=dark&hide_border=true&include_all_commits=false&count_private=true&layout=compact)

### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=dark)

---
[![](https://komarev.com/ghpvc/?username=Saif-Ullah-Eng&icon=9&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
