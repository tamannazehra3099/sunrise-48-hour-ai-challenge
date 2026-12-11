# sunrise-48-hour-ai-challenge
🏥 48-Hour AI Feasibility &amp; Risk Audit for Sunrise Multispeciality Hospital (Ludhiana) — LLM Benchmarking, Prompt Engineering, Dialysis Financial Modeling &amp; CEO Briefing
# 🏥 The 48-Hour AI Challenge at Sunrise Hospital

An evidence-based **Prompt Engineering & AI Risk Audit** conducted from the perspective of a Management Trainee at **Sunrise Multispeciality Hospital (250 beds, Ludhiana)** for **CEO Dr. Kavita Bedi**[cite: 1]. 

This repository evaluates where Generative AI tools (**ChatGPT, Gemini, and Claude**) add operational value in healthcare management—and where unchecked outputs create clinical, compliance, or financial risks[cite: 1, 7].

---

## 📂 Repository Contents

| File Name | Description |
| :--- | :--- |
| 📊 **`AI_Diary_Sunrise_Hospital.xlsx`** | Complete 7-column Prompt & Audit Diary across Missions 1–4, dynamic financial feasibility model (70% vs. 55% occupancy + sensitivity chart), and Zero-Shot vs. Few-Shot complaint classification audit. |
| 📄 **`Note_to_Dr_Kavita_Bedi.docx`** | Concise one-page executive briefing note summarizing proven AI wins, caught AI errors, and the final dialysis unit investment verdict[cite: 4, 13]. |

---

## 🎯 Summary of the Four Missions

### 🔍 Mission 1: The Trust Test (LLM Citation Verification)
* **Objective:** Test **ChatGPT, Gemini, and Claude** on published Indian dialysis outcome studies and verify every citation against Google Scholar / PubMed[cite: 1].
* **Key Finding:** None of the tools invented fake papers, but output utility varied sharply:
  * **Gemini (5/5):** Delivered recent 2024 Indian cohort studies (*The Lancet Regional Health – Southeast Asia* & *Indian Journal of Nephrology*) with valid DOIs and sample sizes.
  * **ChatGPT (4/5):** Cited real Indian studies (including a Ludhiana study) but included broken link text and mixed online-first (`2024`) vs. print (`2025`) years.
  * **Claude (3/5):** Most transparent—explicitly refused to guess unverified authors for a 2024 study—but relied on an older `1998` paper without DOIs.

### 📝 Mission 2: The Patient Letter (Zero-Shot vs. R-T-C-F-C Prompting)
* **Objective:** Create clear pre-surgery fasting instructions in **English and Punjabi (Gurmukhi)**[cite: 2, 8].
* **Key Finding:** Jumping from a vague 1-line prompt (**3/5**) to a structured **R-T-C-F-C** (*Role, Task, Context, Format, Constraints*) prompt (**5/5**) eliminated clinical ambiguity—clearly separating the **6-hour solid food/tea cutoff** from the **2-hour plain water window**, adding BP/diabetes medication warnings, and keeping each language handout crisp (`<165 words`).

### 🗂️ Mission 3: The Complaint Pile (Zero-Shot vs. Few-Shot Prompting)
* **Objective:** Classify 10 patient complaints across *Billing, Waiting time, Staff behaviour, Cleanliness,* and *Clinical care*[cite: 2, 3].
* **Key Finding:** Accuracy improved from **9/10 (Zero-Shot)** to **10/10 (Few-Shot)** using 3 solved domain examples:
  * **The Trap Caught (Complaint #9):** *"The receptionist was very polite but the cashless approval took 7 hours, so discharge was delayed."*[cite: 3] Zero-Shot misclassified this under `Waiting time` due to the keyword `"7 hours"`, whereas Few-Shot accurately routed it to **`Billing`** (TPA/cashless clearance failure).

### 💰 Mission 4: The Dialysis Decision + The Twist (Chain-of-Thought & Excel Audit)
* **Objective:** Evaluate a 10-machine dialysis unit (`₹1.50 Cr` CapEx, `₹2,500` bill/session, `45%` variable cost, `₹6,00,000/month` fixed cost) and assess competition from a free **PMNDP** district hospital 3 km away plus **AB PM-JAY** cardholders[cite: 2, 3, 4].
* **Critical AI Math Errors Caught:**
  1. **10x Payback Division Error (ChatGPT):** Divided `₹1,50,00,000` setup cost by `₹1,50,750` monthly profit as **`995.02 months` (`82.92 years`)** instead of the true **`99.50 months` (`8.29 years`)**, falsely rejecting the project.
  2. **Unit Margin Subtraction Slip (ChatGPT):** Calculated contribution at a `₹1,500` PM-JAY package rate (with `₹1,125` variable cost) as `₹825` instead of **`₹375`**.
* **Financial Comparison (Verified in Excel):**

| Metric | Base Case (70% Occupancy) | The Twist (55% Occupancy) |
| :--- | :---: | :---: |
| **Monthly Sessions** | `546` | `429` |
| **Monthly Revenue** | `₹13,65,000` | `₹10,72,500` |
| **Variable Cost (45%)** | `₹6,14,250` | `₹4,82,625` |
| **Contribution Margin (55%)** | `₹7,50,750` | `₹5,89,875` |
| **Fixed Cost / Month** | `₹6,00,000` | `₹6,00,000` |
| **Monthly Net Profit / (Loss)** | **`+₹1,50,750`** ✅ | **`-₹10,125`** ❌ |
| **Break-Even Threshold** | `437 sessions / month` (`55.94%` occupancy) | Below break-even |

---

## 🩺 Final Executive Verdict: **GO WITH CONDITIONS**

* **Do not launch all 10 machines immediately** on self-pay assumptions alone, as free PMNDP dialysis 3 km away and lower AB PM-JAY package rates (`~₹1,500`) could cap occupancy near `55%` (`-₹10,125/month` loss)[cite: 2, 13].
* **Proceed only if Sunrise Hospital:**
  1. Verifies Punjab SHA AB PM-JAY package viability and secures corporate TPA/institutional tie-ups to sustain **`>60%` occupancy (`468+` sessions/month)**[cite: 13].
  2. Phases capital expenditure by starting with **6–8 machines** and scaling up once utilization stabilizes[cite: 13].

---

## 🛠️ Frameworks & Tools Used
* **LLMs Audited:** OpenAI ChatGPT, Google Gemini, Anthropic Claude[cite: 1]
* **Prompting Techniques:** Zero-Shot, R-T-C-F-C Framework, Few-Shot In-Context Learning, Chain-of-Thought (CoT)[cite: 2]
* **Verification & Analysis:** Microsoft Excel / Google Sheets, PubMed / Google Scholar, MoHFW PMNDP & NHA AB PM-JAY Portals[cite: 1, 2]
