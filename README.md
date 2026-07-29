### Global Cybersecurity Threat Intelligence & Risk Analytics Dashboard

## Project Overview

An interactive Power BI dashboard designed to analyze global cybersecurity threats, attack patterns, financial impact, affected users, threat intelligence, and incident response performance.

The dashboard transforms cybersecurity data into actionable insights by analyzing 3,000+ cyber attacks across 10 countries and 7 industries. It helps identify the most targeted industries, common attack types, major security vulnerabilities, attack sources, financial risks, and incident resolution performance.

This project simulates a real-world Cybersecurity Analytics and Business Intelligence reporting solution, enabling security teams and business stakeholders to monitor threats, assess risks, and make data-driven decisions.

---

## 🎯 Objectives
- Monitor global cybersecurity attack trends and patterns
- Analyze cyber attacks across different countries and industries
- Identify the most common attack types and security vulnerabilities
- Understand major attack sources and threat actors
- Analyze financial losses caused by cyber attacks
- Measure the number of users affected by security incidents
- Evaluate cybersecurity risk categories and their distribution
- Analyze incident resolution time and response efficiency
- Identify industries and countries with higher cybersecurity exposure
- Provide actionable insights for cybersecurity risk management

---

## 📊 Dashboard Pages

## Page 1 — Executive Cybersecurity Overview

Provides an executive-level summary of global cybersecurity threats and overall risk exposure.

## KPIs:
- Total Cyber Attacks: 3K
- Total Financial Loss: 151.48K
- Total Affected Users: 1.51B
- Average Resolution Time: 36.48 Hours
- Total Countries: 10
- Total Industries: 7
- Charts & Visualizations:
- Cyber Attack Trend Over Time — Line Chart
- Most Targeted Industries — Horizontal Bar Chart
- Global Cyber Attack Distribution — Map Visualization
- Cyber Attacks by Attack Type — Donut Chart
- Cyber Attack Volume vs Financial Loss — Combo Chart
  
## Interactive Slicers:
- Year
- Country
- Attack Source
- Target Industry
- Key Purpose:

Provides a high-level overview of the global cybersecurity landscape and helps stakeholders quickly understand attack trends, industry exposure, geographic distribution, and financial impact.

----

##  Page 2 — Threat Intelligence Analysis

Provides detailed analysis of cybersecurity attack types, attack sources, vulnerabilities, and threat intelligence.

## KPIs:
- Total Cyber Attacks: 3K
- Total Attack Types: 6
- Total Industries: 7
- Total Countries: 10
  
## Charts & Visualizations:
- Attack Type Distribution — Horizontal Bar Chart
- Attack Source Distribution — Horizontal Bar Chart
- Attack Type Across Target Industries — Matrix / Heatmap
- Most Common Security Vulnerabilities — Horizontal Bar Chart
- Country-wise Threat Intelligence — Matrix Table
- 
## Attack Types Analyzed:
- DDoS
- Phishing
- SQL Injection
- Ransomware
- Malware
- Man-in-the-Middle
##  Attack Sources Analyzed:
- Nation-State
- Unknown
- Insider
- Hacker Group
##  Security Vulnerabilities Analyzed:
Zero-Day
Social Engineering
Unpatched Software
Weak Passwords

--

## Key Purpose:

- Helps security analysts identify which attack types, vulnerabilities, and threat sources contribute most to the overall cybersecurity risk.

----

## Page 3 — Risk & Financial Impact

Analyzes the financial consequences and user impact of cybersecurity attacks.

## KPIs:
Total Financial Loss: 151.48K
Average Financial Loss: 50.49
Total Affected Users: 1.51B
Maximum Financial Loss: 99.99
Charts & Visualizations:
Financial Loss by Country — Horizontal Bar Chart
Attack Type Across Target Industries — Stacked Column Chart
Cybersecurity Risk Distribution — Donut Chart
Financial Loss vs User Exposure — Scatter Chart
Country-wise Threat Source Analysis — Matrix Table

## Risk Categories:
Critical
High
Medium
Low
Key Purpose:

Helps organizations understand the relationship between cybersecurity risk, financial losses, and affected users, enabling better risk prioritization and resource allocation.

---

## Page 4 — Defense & Incident Response

Analyzes cybersecurity defense mechanisms and incident response performance.

##  KPIs / Metrics:
Total Cyber Attacks
Average Resolution Time
Fast Resolutions
Slow Resolutions
Very Slow Resolutions
Financial Impact

## Analysis Areas:
Attack response performance
Incident resolution efficiency
Defense mechanism effectiveness
Resolution time categories
Attack severity and response
Incident response performance by attack type
Security defense strategies

## Key Purpose:

Helps organizations evaluate their incident response capabilities, identify slow-resolution incidents, and understand opportunities to improve cybersecurity response efficiency.

--- 

## 📂 Dataset

Dataset: Global Cybersecurity Threat Intelligence Dataset

##  Dataset Highlights:
- 3,000+ Cybersecurity Attack Records
- 10 Countries
- 7 Target Industries
- Multiple Cyber Attack Types
- Multiple Attack Sources
- Security Vulnerability Information
- Financial Loss Data
- Number of Affected Users
- Incident Resolution Time
- Defense Mechanisms
- Risk Categories
- Target Industry Information
- Year-wise Cyber Attack Data

## 🗂️ Key Columns Used
| Group              | Columns                            |
| ------------------ | ---------------------------------- |
| Attack Information | Attack Type, Attack Source         |
| Geographic Data    | Country                            |
| Industry           | Target Industry                    |
| Financial Impact   | Financial Loss                     |
| User Impact        | Number of Affected Users           |
| Incident Response  | Incident Resolution Time           |
| Security           | Security Vulnerability             |
| Defense            | Defense Mechanism                  |
| Risk               | Risk Category, Resolution Category |
| Time               | Year                               |

--- 

| Tool / Technology    | Usage                                   |
| -------------------- | --------------------------------------- |
| **Power BI Desktop** | Dashboard design and data visualization |
| **Power Query**      | Data cleaning and transformation        |
| **DAX**              | Calculated measures and KPIs            |
| **Microsoft Excel**  | Initial data exploration and validation |

---

## 🧹 Data Cleaning & Transformation

### Data preparation was performed using Power Query.

### Key Data Preparation Steps:
- Removed unnecessary columns and retained relevant analytical fields
- Verified and corrected data types
- Handled missing and inconsistent values
- Validated financial loss and affected user fields
- Standardized categorical values
- Created calculated Resolution Category based on incident resolution time
- Categorized resolution performance into:
- Fast
- Moderate
- Slow
- Very Slow
- Created measures for total attacks, financial loss, affected users, and resolution metrics
- Prepared data for interactive filtering and cross-analysis

---
## 📐 DAX Measures & Calculations

### Created DAX measures to calculate key business and cybersecurity KPIs, including:

- Total Cyber Attacks
- Total Financial Loss
- Average Financial Loss
- Maximum Financial Loss
- Total Affected Users
- Average Resolution Time
- Total Countries
- Total Industries
- Fast Resolutions
- Slow Resolutions
- Very Slow Resolutions

These measures were used to create dynamic KPI cards and interactive dashboard visuals.

----

## 💡 Key Business & Cybersecurity Insights

- IT is the most targeted industry, followed by Banking and Healthcare, indicating higher cybersecurity exposure in technology and critical service sectors.
- DDoS and Phishing are among the most frequent attack types, highlighting the importance of network protection and employee security awareness.
- Zero-Day vulnerabilities represent a significant security concern and require proactive vulnerability management.
- Social Engineering and Unpatched Software are major vulnerability areas, emphasizing the importance of security awareness training and regular patch management.
- The analysis shows significant financial impact from cybersecurity incidents, demonstrating the importance of proactive risk management.
- A large number of users are affected by cyber incidents, highlighting the need for stronger data protection and incident response strategies.
- Cyber attacks are distributed across multiple countries and industries, showing that cybersecurity is a global business risk.
- Incident resolution time analysis helps identify opportunities to improve security operations and response efficiency.
- Financial loss and user exposure analysis can help organizations prioritize high-impact cybersecurity risks.
---

## 🚀 Learning Outcomes
- Built an end-to-end Cybersecurity Analytics Dashboard using Power BI
- Developed interactive dashboards with multiple pages and navigation
- Applied DAX to create calculated measures and business KPIs
- Used Power Query for data cleaning and transformation
- Created interactive slicers for dynamic analysis
- Applied data visualization techniques for cybersecurity analytics
- Analyzed cybersecurity threats across countries and industries
- Performed financial impact and risk analysis
- Analyzed threat intelligence and attack sources
- Evaluated incident resolution performance
- Created business-focused insights from raw cybersecurity data
- Improved understanding of data storytelling and dashboard design

---

## 📌 Project Skills Demonstrated

Power BI | Power Query | DAX | Data Cleaning | Data Transformation | Data Modeling | Data Visualization | KPI Development | Cybersecurity Analytics | Risk Analysis | Threat Intelligence | Financial Impact Analysis | Business Intelligence | Interactive Dashboard Development

----


## 📸 Dashboard Preview

## Executive Cybersecurity Overview

<img width="1366" height="727" alt="Screenshot 2026-07-29 200500" src="https://github.com/user-attachments/assets/598f7613-db40-441e-b426-114dc8dd7163" />

---

## Threat Intelligence Analysis

<img width="1372" height="727" alt="Screenshot 2026-07-29 200554" src="https://github.com/user-attachments/assets/cf1c805d-433e-4ce3-8643-c689099d5901" />

---
### Risk & Financial Impact

<img width="1366" height="735" alt="Screenshot 2026-07-29 200631" src="https://github.com/user-attachments/assets/923573a1-c903-4f90-8cc8-e05e6e7de583" />

---

### Defense & Incident Response

<img width="1370" height="732" alt="Screenshot 2026-07-29 200716" src="https://github.com/user-attachments/assets/027d814d-aed7-4b0c-bd37-3a616e3f13b0" />
