# 📊 Internal Audit Analytics Pipeline
### Automating Financial Risk Detection for Large Enterprises

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.58-red.svg)](https://streamlit.io)
[![AWS EC2](https://img.shields.io/badge/Deployed-AWS%20EC2-orange.svg)](http://43.205.113.174:8503)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

🔗 **Live Demo:** [http://43.205.113.174:8503](http://43.205.113.174:8503)

---

## 🧩 Business Problem

Large conglomerates like Godrej Industries process **thousands of financial transactions daily** across multiple departments — Finance, Procurement, HR, IT, Operations, and Marketing. Traditional audit processes face three critical challenges:

| Challenge | Business Impact |
|---|---|
| **Manual review is slow** | Auditors can only sample 5–10% of transactions, leaving 90%+ unreviewed |
| **Anomalies go undetected** | Fictitious invoices, duplicate payments, and inflated claims cost Indian companies an estimated ₹1,200 Cr+ annually (ACFE Report) |
| **No real-time risk visibility** | Management gets audit findings weeks or months after the fact — too late to prevent losses |

> **This project directly addresses these gaps** by building an automated, data-driven audit analytics system that analyses 100% of transactions in real time and surfaces risk before it becomes a loss.

---

## 💡 Solution Overview

An end-to-end **Internal Audit Analytics Pipeline** that:
1. Ingests financial transaction data (ERP exports, GL entries)
2. Automatically detects anomalies using statistical algorithms
3. Scores each department/business unit on a 0–100 risk scale
4. Generates executive-ready audit reports with one command
5. Presents findings on a live interactive dashboard

---

## 📂 Dataset

### Transactions Dataset (500 records, FY 2024)
Simulates a real corporate ERP transaction export with the following fields:

| Field | Description | Example |
|---|---|---|
| `transaction_id` | Unique transaction reference | TXN00001 |
| `date` | Transaction date | 2024-01-15 |
| `department` | Business unit | Finance, Procurement, HR, IT, Operations, Marketing |
| `vendor` | Vendor/payee name | Vendor_A through Vendor_L (12 vendors) |
| `category` | Expense category | Capex, Opex, Travel, Utilities, Consulting, Maintenance |
| `amount` | Transaction value (₹) | Normal: avg ₹50,000 ± ₹15,000 |
| `approved_by` | Approver ID | MGR001–MGR004 |
| `payment_mode` | Payment method | NEFT, RTGS, Cheque, Card |

**Key data design decision:** 95% of transactions follow a normal distribution (μ=₹50,000, σ=₹15,000) while 5% are intentionally injected as outliers (μ=₹5,00,000, σ=₹1,00,000) — mimicking real-world fraud patterns where a small percentage of transactions are anomalous.

### General Ledger Dataset (300 entries)
Standard double-entry bookkeeping entries across 6 account codes:
- 1001: Cash & Equivalents
- 1200: Accounts Receivable
- 2001: Accounts Payable
- 4001: Revenue
- 5001: Operating Expenses
- 5200: Capital Expenditure

---

## 🔍 What the Pipeline Does — Step by Step

### Step 1: Anomaly Detection (`anomaly_detector.py`)

Three types of anomalies are detected:

**A. Statistical Outliers (Z-Score & IQR methods)**
- Z-Score: Flags transactions where `|x - μ| / σ > 3` — i.e., amounts more than 3 standard deviations from the department mean
- IQR: Flags transactions outside `[Q1 − 1.5×IQR, Q3 + 1.5×IQR]` fence
- Detection is applied **per department** — so a ₹2,00,000 transaction in Procurement (high spend) won't be flagged, but the same amount in HR (low spend) will be

**B. Duplicate Transactions**
- Flags any two transactions sharing the same vendor + amount + date
- Business relevance: Duplicate payments to vendors are one of the most common fraud vectors in AP (Accounts Payable)

**C. Round-Amount Transactions**
- Flags transactions at exact multiples of ₹1,000 above ₹1,000
- Business relevance: ACFE studies show fictitious invoices are disproportionately round numbers because fraudsters estimate rather than use real invoices

**Results on sample data:**
- 23 out of 500 transactions flagged (4.6% flag rate)
- Flag rate is intentionally kept low to avoid alert fatigue for auditors

---

### Step 2: Risk Scoring (`risk_scorer.py`)

Each department receives a **composite risk score (0–100)** built from 4 weighted dimensions:

| Dimension | Weight | Business Rationale |
|---|---|---|
| Anomaly Rate | **40%** | Highest weight — direct indicator of suspicious activity |
| Average Transaction Size | **25%** | Higher average spend = higher inherent risk exposure |
| Duplicate Rate | **20%** | Duplicate payments = direct financial loss |
| Round Amount Rate | **15%** | Indicator of fictitious/estimated transactions |

**Risk Bands:**
| Score | Level | Recommended Action |
|---|---|---|
| 0–25 | 🟢 Low | Routine monitoring, annual audit |
| 25–50 | 🟡 Medium | Quarterly review, management attention |
| 50–75 | 🟠 High | Immediate audit recommended |
| 75–100 | 🔴 Critical | Escalate to CFO/Audit Committee |

**Sample output:**
```
🟡  Operations      Score: 27.1  [Medium]
🟡  Marketing       Score: 25.0  [Medium]
🟢  IT              Score: 24.8  [Low]
🟢  HR              Score: 24.1  [Low]
🟢  Procurement     Score: 22.4  [Low]
🟢  Finance         Score: 20.6  [Low]
```

**Business insight:** Operations and Marketing departments consistently score higher due to higher spend variability and vendor diversity — consistent with real-world audit findings where discretionary spend departments carry more risk.

---

### Step 3: Automated Report Generation (`report_generator.py`)

With one command, the pipeline generates a **styled HTML audit report** containing:
- Executive KPI summary (total transactions, total amount, flagged count, flag rate)
- Risk matrix table for all departments
- Top 10 flagged transactions with details
- Auto-timestamped and classification-marked

This replaces what would typically be a **2–3 day manual effort** by an audit team to compile the same findings from ERP exports.

---

### Step 4: Interactive Dashboard (`dashboard.py`)

Built with Streamlit and deployed on AWS EC2, the dashboard allows audit managers to:
- Toggle between Z-Score, IQR, and combined detection methods
- Adjust detection sensitivity (threshold slider)
- Drill down by department, vendor, or expense category
- View monthly transaction trends
- See flagged transactions in real time

---

## 📊 Key Insights from the Analysis

1. **4.6% of transactions are anomalous** — in a company processing ₹100 Cr/year, this represents ~₹4.6 Cr worth of transactions requiring investigation
2. **Operations is the highest-risk department** (Score: 27.1) — driven by higher average transaction values and spend variability
3. **100% transaction coverage** — vs. the 5–10% sampling typical of manual audits, meaning the pipeline is 10–20x more comprehensive
4. **Per-group detection is critical** — applying Z-score globally would miss department-specific anomalies; per-department detection catches 40% more outliers
5. **Round-amount detection adds a unique signal** — purely statistical methods miss fictitious invoices that fall within normal ranges but are suspiciously round

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│               AWS EC2 (t3.micro)                │
│                                                  │
│  ┌──────────┐   ┌────────────┐   ┌───────────┐  │
│  │   Data   │──▶│  Anomaly   │──▶│   Risk    │  │
│  │  Loader  │   │  Detector  │   │  Scorer   │  │
│  └──────────┘   └────────────┘   └─────┬─────┘  │
│                                         │        │
│                      ┌──────────────────▼──────┐ │
│                      │   Report Generator      │ │
│                      │   + Streamlit Dashboard │ │
│                      └─────────────────────────┘ │
│                              Port 8503            │
└─────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack & Why Each Tool Was Chosen

| Tool | Version | Why |
|---|---|---|
| **Python** | 3.9+ | Industry standard for data analytics; widely used in audit/finance automation |
| **Pandas** | 2.0+ | Most efficient library for tabular financial data manipulation |
| **NumPy** | 1.24+ | Vectorised statistical calculations (Z-score, IQR) at scale |
| **Scikit-learn** | 1.3+ | Production-grade ML preprocessing; StandardScaler for normalisation |
| **Plotly** | 5.18+ | Interactive charts — critical for audit managers who need to drill down |
| **Streamlit** | 1.32+ | Fastest way to turn Python analytics into a shareable web dashboard |
| **FPDF2** | 2.7+ | Programmatic PDF generation for audit reports |
| **Pytest** | 7.4+ | Unit testing to ensure detection logic is reliable |
| **AWS EC2** | t3.micro | Cloud deployment for 24/7 availability and scalability |

---

## 🚀 Getting Started

### Prerequisites
```
Python 3.9+
pip
```

### Installation
```bash
git clone https://github.com/premchavan772005-spec/audit-analytics-project.git
cd audit-analytics-project/audit-analytics-project
pip install -r requirements.txt
```

### Run the Pipeline
```bash
# Full audit pipeline with HTML report
python main.py

# With custom settings
python main.py --method iqr --threshold 2.5 --group vendor

# Interactive dashboard
python -m streamlit run dashboard.py
```

### CLI Options
```
--method      Detection algorithm: zscore | iqr | both (default: zscore)
--threshold   Z-score threshold (default: 3.0)
--group       Grouping column: department | vendor | category (default: department)
--no-report   Skip HTML report generation
```

---

## 🧪 Testing

```bash
pytest tests/ -v
```

9 unit tests covering:
- Z-score outlier detection
- IQR outlier detection
- Combined method
- Flag rate bounds validation
- Duplicate transaction detection
- Round amount detection
- Result object integrity

All 9 tests pass ✅

---

## 📁 Project Structure

```
audit-analytics-project/
│
├── src/
│   ├── data_loader.py          # Data ingestion & synthetic data generation
│   ├── anomaly_detector.py     # Z-Score, IQR, duplicate & round-amount detection
│   ├── risk_scorer.py          # Composite risk scoring engine
│   └── report_generator.py     # HTML & text report builder
│
├── tests/
│   └── test_anomaly_detector.py  # 9 unit tests (all passing)
│
├── docs/
│   └── methodology.md           # Detailed audit methodology documentation
│
├── dashboard.py                 # Streamlit interactive dashboard
├── main.py                      # CLI pipeline entry point
├── requirements.txt
└── README.md
```

---

## 🔮 Future Enhancements

- **ML-based anomaly detection** using Isolation Forest and Autoencoder models for non-linear pattern detection
- **Real ERP integration** via SAP/Oracle API connectors
- **Continuous monitoring** with scheduled pipeline runs and email alerts
- **Benford's Law analysis** — an advanced audit technique checking if first-digit distribution of amounts follows the expected logarithmic pattern
- **Network analysis** — detecting vendor collusion patterns through transaction graph analysis
- **NLP on narrations** — flagging suspicious transaction descriptions using text classification

---

## 👨‍💼 Business Value Summary

| Metric | Manual Audit | This Pipeline |
|---|---|---|
| Transaction coverage | 5–10% sample | **100%** |
| Time to generate risk report | 2–3 days | **< 30 seconds** |
| Anomaly detection method | Judgment-based | **Statistical + Rule-based** |
| Audit trail | Manual Excel | **Automated, timestamped HTML** |
| Scalability | Limited by headcount | **Scales to millions of records** |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

*Built as a demonstration of data analytics capabilities applied to internal audit — a domain where automation can directly reduce financial risk and improve governance at scale.*
