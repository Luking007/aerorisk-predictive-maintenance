# ✈️ AeroRisk — Predictive Maintenance Intelligence Tool

**AI-powered fleet risk scoring system for Nigerian aviation MRO operations**

Built by [Oyewo Lukman Segun](https://linkedin.com/in/oyewo-lukman-segun) 
— Aeronautical Engineering Graduate | Aviation Data Analyst

---

## 🔍 Problem Statement
Nigerian airline MRO teams follow fixed maintenance schedules, 
missing early component failures and wasting resources on 
unnecessary inspections. No data-driven risk prioritization exists.

## 💡 Solution
An end-to-end automated system that:
- Scores each aircraft component with a failure risk probability
- Classifies components as HIGH / MEDIUM / LOW risk
- Automatically alerts maintenance teams every Monday via email
- Refreshes weekly without manual intervention

## 🛠️ Tech Stack
| Layer | Tool |
|---|---|
| Data Generation | Python (pandas, numpy) |
| AI Model | scikit-learn Random Forest Classifier |
| Dashboard | Microsoft Power BI |
| Automation | n8n Cloud |
| Data Bridge | Google Sheets |
| Alerts | Gmail (automated) |

## 📊 Dashboard Preview


![AeroRisk Dashboard](dashboard/AeroRisk_Dashboard.png)



## 📧 Automated Alert Preview
- Triggers every Monday at 08:00 WAT
- Filters HIGH risk components only
- Sends individual email per flagged component
- Includes aircraft ID, component, risk score, flight cycles

## ✈️ Domain Expertise
Built on real MRO knowledge from hands-on experience 
maintaining **C-130 Hercules aircraft** at the 
**631 Aircraft Maintenance Depot, Nigerian Air Force (Ikeja)**

## 📈 Results
- 25 components scored across 5 aircraft
- Risk distribution: 7 HIGH | 11 MEDIUM | 7 LOW
- 7 automated alert emails generated per weekly cycle
- Zero manual intervention required after setup

## 📬 Contact
- LinkedIn: [oyewo-lukman-segun](https://linkedin.com/in/oyewo-lukman-segun)
- GitHub: [Luking007](https://github.com/Luking007)
- Fiverr: [kun_le](https://fiverr.com/kun_le)
