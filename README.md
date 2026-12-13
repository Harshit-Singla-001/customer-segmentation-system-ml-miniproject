<a id="top"></a>

<div align="center">

<img src="assets/banner.png" alt="Customer Segmentation System Banner" width="760" />

# Customer Segmentation System

**Full-stack e-commerce storefront & executive ML analytics platform powered by Flask, SQLite/MySQL, and real-time K-Means clustering.**

<p>
  <a href="#-quickstart">Quickstart</a> &nbsp;&bull;&nbsp;
  <a href="#%EF%B8%8F-architecture">Architecture</a> &nbsp;&bull;&nbsp;
  <a href="#-key-features--capabilities">Features</a> &nbsp;&bull;&nbsp;
  <a href="#-usage--admin-credentials">Admin Credentials</a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/Harshit-Singla-001/customer-segmentation-system-ml-miniproject/issues/new">Report Bug</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/Flask-Web_App-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Scikit--Learn-K--Means-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/SQLite_%7C_MySQL-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite and MySQL" />
  <img src="https://img.shields.io/badge/License-Educational-10B981?style=for-the-badge" alt="Educational License" />
</p>

</div>

---

## 📑 Table of Contents

- [Problem & Solution](#-problem--solution)
- [Key Features & Capabilities](#-key-features--capabilities)
- [Architecture](#%EF%B8%8F-architecture)
- [Tech Stack](#-tech-stack)
- [Quickstart](#-quickstart)
- [Usage & Admin Credentials](#-usage--admin-credentials)
- [Project Structure & Roadmap](#-project-structure--roadmap)
- [License](#-license)

---

## 💡 Problem & Solution

Retail and e-commerce teams often struggle to turn raw transactional logs into actionable customer segments without building heavy data-engineering pipelines. Static spreadsheets quickly go stale as new orders arrive, leaving marketing and merchandising teams blind to shifting buyer behavior.

The **Customer Segmentation System** unifies a live customer storefront with an unsupervised **K-Means Clustering** engine (`n_clusters=3`). Every checkout automatically updates customer behavioral metrics and re-evaluates their cluster assignment in real time, giving administrators an always-current executive dashboard out of the box.

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <h4>⚠️ Stale Batch Reports</h4>
      <p>Traditional segmentation notebooks run offline and go out of date as soon as new orders are placed.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🧩 Complex Setup</h4>
      <p>Many ML demos require manual SQL imports, cloud DB provisioning, and multi-step model training before first launch.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>✅ Real-Time & Zero-Config</h4>
      <p>Self-seeds 750 customers &amp; 7,500 orders on startup, fits K-Means automatically, and classifies new checkouts live.</p>
    </td>
  </tr>
</table>

---

## ✨ Key Features & Capabilities

- **Instant 3-Cluster Behavioral Segmentation**: Partitions customers using `StandardScaler` + `KMeans(n_clusters=3)` across 4 features (`total_spent`, `income`, `order_count`, `avg_order_value`) and deterministically ranks clusters by mean spend:
  - 🌟 **High Paying Customer** — High annual income and high lifetime spending
  - 🔷 **Average Customer** — Moderate income with steady order frequency
  - 🏷️ **Budget Customer** — Value-conscious buyers with lower total spend
- **Real-Time Online Inference**: New customers are classified immediately upon checkout (`/customer/checkout`), and returning customers are dynamically re-evaluated whenever new orders shift their spending profile.
- **Zero-Config Self-Seeding & Background Warmup**: Automatically initializes `instance/customer_segmentation.db` (SQLite) on startup with **750 customers**, **7,500 purchases**, and **20 products**, while `AdminPreloadWorker` preloads DB indexes, the serialized model (`kmeans_3clusters.pkl`), and Jinja templates in RAM.
- **Executive Admin Dashboard (`/admin/dashboard`)**: Features 5 linked KPI cards, an interactive **Chart.js** 2D scatter plot (Annual Income vs. Total Spending), demographic age brackets (**Youth 18–29**, **Middle-Aged 30–49**, **Senior 50+**), and a one-click **Re-run K-Means** (`/admin/recluster`) trigger.
- **Multi-Factor Directory & Catalog Filtering**: Filter and sort `/admin/customers`, `/admin/products` (including a dedicated **Out of Stock** filter), and `/admin/purchases`.
- **Localized INR & IST Engine**: Built-in Jinja filters format currency in Indian Rupees (`₹1,25,000`) and convert timestamps dynamically to Indian Standard Time (`Asia/Kolkata`, UTC+5:30).

---

## 🏛️ Architecture

Customer interactions on the Flask storefront flow directly into the relational database (`SQLite` by default, or `MySQL` via `.env`). On startup or manual re-clustering, the ML pipeline extracts per-customer aggregates, scales features, fits K-Means, and persists cluster assignments back to the `clusters` table for instant dashboard rendering.

```mermaid
flowchart LR
    A[Customer Storefront<br/>/customer/products & cart] --> B[Checkout Route<br/>/customer/checkout]
    B --> C[(SQLite / MySQL<br/>customers, products, purchases)]
    C --> D[Feature Extraction<br/>income, total_spent, order_count, avg_order_value]
    D --> E[ML Pipeline<br/>StandardScaler + KMeans k=3]
    E --> F[(clusters Table &<br/>kmeans_3clusters.pkl)]
    F --> G[Admin Dashboard<br/>KPIs, Chart.js Scatter & Filters]
```

<details>
<summary><b>🔍 Deep Dive: Design Decisions & Trade-offs</b></summary>

- **Deterministic Cluster Labeling**: Raw K-Means label IDs are arbitrary across runs. After fitting, clusters are sorted by mean `total_spent` so `0` always maps to *Budget Customer*, `1` to *Average Customer*, and `2` to *High Paying Customer*.
- **SQLite Default with MySQL Compatibility**: Using SQLite (`instance/customer_segmentation.db`) eliminates external DB setup for local evaluation while `app/db/connection.py` retains full MySQL 8.x support via `pymysql` and `.env`.
- **Background Warmup Thread**: Pre-compiling Jinja templates and caching the model bundle (`_CACHED_MODEL_BUNDLE`) at startup avoids cold-start latency on the first `/admin/dashboard` visit.

</details>

---

## 🧰 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, Jinja2 Templates, Vanilla CSS3 (Light/Dark Mode), JavaScript (ES6+), Chart.js |
| **Backend / API** | Python 3.9+, Flask (Blueprints: `main`, `customer`, `admin`), `python-dotenv` |
| **ML / Data** | Scikit-Learn (`KMeans`, `StandardScaler`), Pandas, NumPy, Pickle, Matplotlib, Seaborn |
| **Database** | SQLite (default `instance/customer_segmentation.db`) · MySQL 8.x (`pymysql`, `cryptography`) |
| **Data Generation** | `Faker` synthetic dataset engine (`scripts/generate_dataset.py`) |

---

## 🚀 Quickstart

### Prerequisites
- **Python 3.9+** and `pip` installed

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/Harshit-Singla-001/customer-segmentation-system-ml-miniproject.git
cd customer-segmentation-system-ml-miniproject

# 2. Create a virtual environment & install dependencies
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt

# 3. Configure environment variables (optional — defaults to local SQLite)
cp .env.example .env

# 4. Run the application
python app.py
```

> **Note:** On first launch, `app.py` automatically verifies the SQLite schema, seeds initial demo data if empty, and fits the 3-cluster K-Means model. Open **`http://127.0.0.1:5000`** in your browser.

<details>
<summary><b>⚙️ Optional: MySQL Configuration & Utility Scripts</b></summary>

To use **MySQL** instead of SQLite, set `DB_TYPE=mysql` and update the `DB_*` credentials in `.env` (see `.env.example` for `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSL`).

Utility scripts in `scripts/` can also be run manually if you want to regenerate or re-import datasets:

```bash
python scripts/generate_dataset.py   # Generates 750 customers, 20 products, 7,500 purchases
python scripts/init_db.py            # Initializes database schema
python scripts/import_to_db.py       # Bulk imports generated CSVs into the database
```

</details>

---

## 📖 Usage & Admin Credentials

### Default Admin Login
Navigate to **`http://127.0.0.1:5000/admin/login`** and sign in with the seeded administrator account:

| Setting | Value |
| :--- | :--- |
| **Admin Login URL** | `http://127.0.0.1:5000/admin/login` |
| **Username** | `admin` |
| **Password** | `admin123` |
| **Email** | `admin@example.com` |

### Key Application Routes

| Area | Route | Purpose |
| :--- | :--- | :--- |
| **Storefront** | `/customer/products` | Browse catalog and add items to cart |
| **Cart & Checkout** | `/customer/cart`, `/customer/checkout` | Place orders & trigger real-time K-Means inference |
| **Admin Dashboard** | `/admin/dashboard` | 5 linked KPIs, 2D Chart.js scatter plot & demographic cards |
| **Re-Cluster** | `/admin/recluster` | Retrain K-Means on latest customer & purchase data |
| **Management** | `/admin/customers`, `/admin/products`, `/admin/purchases` | Multi-factor filtering, sorting & catalog CRUD |

---

## 📂 Project Structure & Roadmap

```text
customer-segmentation-system-ml-miniproject/
├── app/
│   ├── db/                 # SQLite & MySQL connection and auto-import logic
│   ├── ml/                 # K-Means clustering pipeline & online inference
│   ├── routes/             # Flask blueprints (main, customer, admin)
│   ├── static/             # CSS design system, Chart.js & frontend JS
│   └── templates/          # Jinja2 templates (admin/ & customer/ views)
├── assets/                 # README banner & visual assets
├── scripts/                # Dataset generator, DB initializer & bulk importer
├── sql/                    # Relational schemas (schema.sql, schema_sqlite.sql)
├── app.py                  # Flask application entrypoint
├── config.py               # Environment & database configuration loader
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template
└── README.md               # Project documentation
```

### Roadmap
- [x] Self-seeding SQLite database with MySQL fallback
- [x] 3-cluster K-Means pipeline with real-time checkout inference
- [x] Interactive Admin Dashboard with Chart.js scatter plot & multi-factor filters
- [ ] Automated unit & integration test suite (`pytest`)
- [ ] Exportable CSV / PDF segmentation reports

---

## 📄 License

Educational / Open Source Machine Learning & Data Science Project.

<p align="right">(<a href="#top">⬆️ Back to top</a>)</p>
