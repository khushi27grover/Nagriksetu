<div align="center">

# 🙏 Nagrik Setu

### 🏫 A. P. Shah Institute of Technology · Shortlisted for the SIH 2026 Round

*A bridge between citizens and authorities*

**AI-based Citizen Grievance Classification, Prioritization and Duplicate Complaint Detection**

![SIH 2026](https://img.shields.io/badge/Smart%20India%20Hackathon-2026-f76707?style=for-the-badge)
![Shortlisted](https://img.shields.io/badge/Status-Shortlisted-2f9e44?style=for-the-badge)
![Problem](https://img.shields.io/badge/Problem%20Statement-SIH26--S02-1c7ed6?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-555?style=for-the-badge)

</div>

---

## 📌 Overview

Citizens file civic complaints in many languages and mixed scripts, the same pothole gets reported fifty times, and officers have no quick way to tell what is urgent. **Nagrik Setu** is an end-to-end grievance portal that:

1. takes a complaint in English, Hindi, Marathi or **Hinglish** (typed or by voice),
2. classifies it, scores its urgency and explains *why*,
3. detects duplicates and groups them into one case,
4. routes it to the least-loaded officer in the right department,
5. shows authorities a prioritised dashboard and an **India-wide GIS hotspot map**,
6. closes the loop by asking the citizen to confirm the fix.

> 🏆 **A. P. Shah Institute of Technology** was shortlisted for the **Smart India Hackathon 2026** round with this prototype, under problem statement **SIH26-S02**.

---

## 🎯 Problem Statement (SIH26-S02)

> Develop an AI-based grievance platform that automatically classifies complaints, routes them to the correct department, assigns priority and detects duplicate complaints referring to the same underlying issue.

**Expected output:** an end-to-end complaint portal with AI classification, routing, duplicate detection and a hotspot dashboard.

---

## ✨ Features

### 👤 Citizen side
| Feature | What it does |
|---|---|
| 🗣 Multilingual intake | English, Hindi, Marathi (Devanagari) and Hinglish, normalised before classification |
| 🎙 Voice input | Speak the complaint (Web Speech API, Hindi locale) |
| 🇮🇳 India map picker | Tap anywhere on a map of India, zoom up to 32×, to pin the exact location |
| 📡 Live GPS | Real-time position with a pulsing dot, attached as location proof |
| 🔍 Explainable AI panel | Shows matched keywords, urgency signals and cluster effect behind every score |
| ⏱ Resolution-time prediction | Expected days shown upfront to reduce repeat filing |
| 🔔 Cluster notifications | Everyone who reported the same issue gets the same status update |
| 😤 Tone-aware follow-ups | Frustrated follow-up comments automatically raise priority |
| ✅ Verification loop | Citizen confirms or disputes a closure; a dispute reopens and escalates the case |
| 🕶 Anonymous filing | Sensitive complaints go to a restricted channel |

### 🏛 Authority side
| Feature | What it does |
|---|---|
| 🧬 Complaint DNA | Fingerprint of category + location cell + time window for duplicate detection |
| 🤝 Human-in-the-loop dedup | Duplicates are linked with a confidence score, never silently hidden; officers can unlink |
| 🎚 Priority scoring | Urgency plus cluster size plus follow-up pressure |
| 🔮 Escalation prediction | Flags cases likely to be re-filed or escalate |
| 🛡 Spam and fake detection | Flooding and identical re-filing flags, plus a credibility score |
| ⚖ Workload balancing | Routes to the officer with the smallest backlog |
| 🚨 SLA early warning | "At risk" before breach, "Breached" after |
| 🧠 Suggested resolutions | Retrieves notes from similar past cases to help the officer |
| 🔒 Restricted channel | Corruption and harassment cases are hidden from the public map |

### 📊 Insights
- 🗺 **Live GIS hotspot map** of India, with complaint halos sized by cluster
- 🌦 **Seasonal early-warning** (monsoon, summer, winter patterns)
- 🧩 **Systemic issue reports**: three or more complaints in the same city and category suggest a root cause
- 🔇 **Silent zones**: cities with unusually low complaint rates per million people, a possible sign of under-reporting
- 🏆 **Department accountability leaderboard**
- 👥 **Officer workload view**

---

## 🧠 How It Works

```
Citizen input (text / voice / GPS pin)
        │
        ▼
Language normalisation  ──  Hinglish + Devanagari → English tokens
        │
        ▼
Classification  ──  keyword match across 6 categories + confidence
        │
        ▼
Urgency scoring ──  urgency terms, sensitivity, duration ("3 days")
        │
        ▼
Duplicate detection ──  same category + within 6 km + within 7 days
        │                 confidence = 0.55 × proximity + 0.45 × text similarity
        ▼
Routing ──  department by category → least-loaded officer
        │
        ▼
Prediction ──  ETA, SLA risk, escalation risk, credibility
        │
        ▼
Authority dashboard · Insights · Citizen notifications · Verification loop
```

### Scoring at a glance
| Signal | Rule |
|---|---|
| **Priority** | `25 + 12 × urgency terms + 20 (sensitive) + 10 (duration mentioned) + 5 × (cluster size − 1) + 6 × follow-ups`, capped at 100 |
| **Duplicate** | Jaccard similarity on tokens combined with distance; flagged above 0.30 confidence |
| **ETA** | `category SLA + ⌈officer load ÷ 3⌉ − 1 if priority > 75` |
| **SLA status** | At risk at 70% of SLA elapsed, breached at 100% |
| **Credibility** | `55 + 20 (photo) + 10 (pin) + 10 (valid GPS) + 10 (corroborated) − 30 per flag` |
| **Escalation risk** | `0.4 × priority + 6 × cluster size + 10 if followed up` |

### Categories and departments
| Category | Department |
|---|---|
| Water Supply | Water Board |
| Roads & Potholes | Public Works |
| Sanitation & Drainage | Municipal Sanitation |
| Electricity & Lighting | Electricity Dept |
| Corruption / Harassment 🔒 | Vigilance Cell |
| General Grievance | Grievance Cell |

---

## 🛠 Tech Stack

- **Frontend:** HTML5, CSS3 (orange and white theme), vanilla JavaScript, inline SVG
- **Maps:** hand-drawn SVG outline of India with an equirectangular projection (no external tiles or APIs)
- **Browser APIs:** Geolocation (`watchPosition`) and Web Speech (`SpeechRecognition`)
- **Packaging:** a single self-contained file, `nagrik-setu.html`, with no build step, dependencies or backend

---

## 🚀 Getting Started

```bash
# 1. Get the file
git clone <your-repo-url>
cd nagrik-setu

# 2. Just open it
open nagrik-setu.html        # macOS
start nagrik-setu.html       # Windows
xdg-open nagrik-setu.html    # Linux
```

> 📍 **Live GPS and voice input** need a secure context. Use `localhost` or an HTTPS host. If your browser blocks location, use the **Demo fix** button.

### 🎬 Suggested demo flow
1. **Citizen tab:** tap a demo chip (a Hinglish water complaint), zoom to Thane, and submit. See the explanation panel and the duplicate match with the existing water cluster.
2. **File the same text 4 times** to trigger the spam flag.
3. **Use Demo fix** and move the pin far away to see the GPS mismatch flag.
4. **Authority tab:** open the highest-priority case, accept the suggested resolution and mark the cluster resolved.
5. **Back on the Citizen tab:** confirm or dispute the fix and watch the case close or reopen.
6. **Insights tab:** review the India hotspot map, systemic issues, silent zones and leaderboard.

---

## 📁 Project Structure

```
nagrik-setu/
├── nagrik-setu.html   # complete prototype (UI, logic, sample data)
└── README.md
```

---

## ⚠️ Current Limitations

This is a **hackathon prototype**, and we want to be upfront about it:

- Classification and duplicate detection are **rule and heuristic based**, not a trained ML model.
- Data lives **in the browser only** and resets on reload; there is no backend or database.
- The India map is a **schematic outline**, so coastlines and borders are approximate and not for official use.
- Sample complaints and officers are **demo data**.
- Photos only affect the credibility score; there is no image analysis yet.

---

## 🔭 Future Scope

- 🧠 Multilingual **sentence embeddings** for semantic duplicate detection and clustering
- 🖼 **Computer-vision severity** scoring on complaint photos
- 🗄 Backend with a database, authentication and role-based access
- 🗺 Real map tiles and ward or district boundary data
- 🗣 Server-side speech-to-text for more Indian languages
- 📲 WhatsApp / SMS intake for low-bandwidth users
- 🔌 Integration with existing e-governance portals (CPGRAMS, municipal systems)
- 📈 Predictive models trained on real historical complaint data
