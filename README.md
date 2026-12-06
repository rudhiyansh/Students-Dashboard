# 🎓 Student Performance Dashboard – Academic & Behavioral Insights
### End-to-End Power BI Analytics Solution (Academic, Attendance & Behavioral Intelligence)

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures_%26_Time_Sorting-0078D4?logo=microsoft)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-M_Data_Cleaning-2BA84A)](https://learn.microsoft.com/en-us/power-query/)
[![Schema](https://img.shields.io/badge/Data_Model-Star_Schema-7C3AED)](#%EF%B8%8F-data-architecture--star-schema)
[![Author](https://img.shields.io/badge/Author-Rudhiyansh_Sandanshiv-blue)](#)
[![Institute](https://img.shields.io/badge/Institute-Red_%26_White_Skill_Education-darkred)](#)

---

## 🎥 Project Explanation Video (Google Drive)

> 💡 **Note:** Click the link below to watch the complete walkthrough explaining data modeling, DAX formulas, interactive bookmarks, drillthrough profiling, custom tooltips, and mobile layout.

* 🔗 **Google Drive Video Link:** **[▶️ Click Here to Watch Project Explanation Video on Google Drive](https://drive.google.com/file/d/1MGRf48v65mHc4nlsAZOJSLTicu628lvH/view?usp=sharing)**  
  *(Replace `YOUR_GOOGLE_DRIVE_VIDEO_LINK_HERE` with your uploaded Google Drive shareable link — set sharing permission to **Anyone with the link -> Viewer**)*
* **Topic Coverage:**
  * Power Query ETL cleaning (`90,048` blank attendance reason handling & strict data typing)
  * Star Schema modeling with `DimDate` chronological sorting (`YearMonthSort`)
  * KPI Measures, `Performance Category` segmentation, and Dynamic Drillthrough `Student Meta`
  * Multi-page storytelling (`Academic View`, `Behavioral View`, `Student Profile` Drillthrough, `Tooltip Mini` & Mobile Layout)

---

## 📌 Executive Summary

The **Student Performance Dashboard – Academic & Behavioral Insights** is a multi-page interactive Microsoft Power BI solution built for **Red & White Skill Education**. Analyzing **1,000 students** across **Classes 1–12 (Sections A–C)**, the dashboard unifies **30,000 exam score records**, **100,000 daily attendance logs**, and **6,500 behavioral incident entries** spanning **June 2024 – June 2025**.

Built by **Rudhiyansh Sandanshiv**, the solution connects academic outcomes (**49.87% overall % Score**, **972 Medium / 28 Low** student distribution) with attendance health (**90.05% overall Attendance**, **90,048 Present** vs **9,952 Absent** days) and student conduct (**6,500 logged behavioral events**) so educators can identify at-risk learners in seconds and drill down to individual student profiles.

---

## 🖥️ Report Pages & Dashboard Architecture

The report uses a cohesive custom theme ([`Design_Assets/Student_Exam_Theme.json`](Design_Assets/Student_Exam_Theme.json)) with dedicated `1280×720` custom canvas backgrounds, top global slicers (`Class`, `Section`, `Subject`, `Term`), two-way bookmark navigation (`Bookmark_Academic` & `Bookmark_Behavioral`), a hidden custom tooltip page, and a mobile-responsive layout.

### 1. 📊 Page 1: `Academic View` *(Desktop 1280×720 + Mobile Layout)*
* **KPI Summary Strip:** `KPI Total Students` (**1,000**), `% Score` (**49.87%**) + `Performance Category` (**Medium**), `Attendance` (**90.05%**), and `KPI Behaviour Count` (**6,500**).
* **Visuals Included:**
  * *Average Score Per Subject by Subject* (Clustered Bar Chart across Geography, English, Science, Math, History)
  * *Average Score Per Subject by Class* (Clustered Column Chart across Classes 1–12 with custom **`Tooltip Mini`** hover)
  * *% Score by Term and ExamType* (Multi-series Line Chart comparing Unit Test, Mid Term, and Final Exam across Term 1–3)
  * *Behaviour Count by BehaviorType* (Donut Chart showing share across 5 behavioral categories with custom **`Tooltip Mini`** hover)
  * *Students Performance* Table (`Students[StudentID]`, `Name`, `Class`, `Section`, `Subject`, `% Score`, `Performance Category`, `Attendance`) featuring **Conditional Formatting Rules** (`> 80%` Light Green, `< 40%` Light Red) and right-click Drillthrough trigger.
* **Mobile Layout:** Configured stacked phone view under **View → Mobile layout** covering title, slicers, KPIs, charts, and student performance table.

![Page 1: Academic View](screenshots/page1_academic_view.jpg)

### 2. 📈 Page 2: `Behavioral View` *(Attendance & Conduct Deep Dive)*
* **KPI Summary Strip:** `Attendance` (**90.05%**), `KPI Present Days` (**90,048**), `KPI Absent Days` (**9,952**), and `KPI Behaviour Count` (**6,500**).
* **Visuals Included:**
  * *Behaviour Count by BehaviorType* (Clustered Bar Chart)
  * *Behaviour Count and Attendance by Month* (Combo Line & Clustered Column Chart sorted chronologically from `Jun 2024` to `Jun 2025` via `DimDate[YearMonthSort]`)
  * *Attendance by Class* (Clustered Column Chart across Classes 1–12)
  * *Student Behavior & Absence Log* Table (`StudentID`, `Name`, `Class`, `Date`, `BehaviorType`, `Notes`, `Attendance`)

![Page 2: Behavioral View](screenshots/page2_behavioral_view.jpg)

### 3. 🧑‍🎓 Page 3: `Student Profile` *(Drillthrough Target Page)*
* **Trigger:** Right-click any student row in `Academic View` (`Students Performance` table) or `Behavioral View` (`Student Behavior & Absence Log`) → **Drill through → `Student Profile`**.
* **Navigation:** Top-left **Back** button (`Action: Back`) + top-right **`Academic View`** & **`Behavioral View`** bookmark buttons.
* **Individual Student Diagnostics:**
  * Dynamic student header card (`Students[Name]` + dynamic `[Student Meta]` displaying Class, Section, and Gender) alongside student `% Score`, `Performance Category`, `Attendance`, and `KPI Behaviour Count`.
  * *% Score by Subject* & *% Score by Term and ExamType* visuals.
  * *Subject & Exam Score Breakdown* table (`Term`, `Subject`, `ExamType`, `Score`, `MaxScore`, `% Score` with Red/Green conditional formatting) & *Behavior & Remarks Log* table (`Date`, `BehaviorType`, `Notes`).

![Page 3: Student Profile Drillthrough](screenshots/page3_student_profile_drillthrough.jpg)

### 4. 💬 Page 4: `Tooltip Mini` *(Hidden Custom Tooltip Page — 320×240)*
* Configured with **Page Type: `Tooltip`**, **Hidden in View Mode**, displaying the dynamic `% Score` card and mini *% Score by Subject* bar chart on hover across key visuals on `Academic View`.

![Page 4: Tooltip Mini](screenshots/page4_tooltip_mini.png)

---

## 🏗️ Data Architecture & Star Schema

To prevent many-to-many ambiguity across exam scores, daily attendance, and behavioral logs, the model uses a clean **Star Schema** with central `Students` and `DimDate` dimension tables filtering the three fact tables via **Single-Direction (`1 : *`)** relationships:

```mermaid
erDiagram
    Students ||--o{ Scores : "StudentID (1 to *)"
    Students ||--o{ Attendance : "StudentID (1 to *)"
    Students ||--o{ Behavior : "StudentID (1 to *)"
    DimDate ||--o{ Attendance : "Date (1 to *)"
    DimDate ||--o{ Behavior : "Date (1 to *)"

    Students {
        string StudentID PK
        string Name
        int Class
        string Section
        string Gender
    }

    DimDate {
        date Date PK
        int Year
        int MonthNo
        string Month
        int YearMonthSort
    }

    Scores {
        string StudentID FK
        string Subject
        string Term
        string ExamType
        int Score
        int MaxScore
        decimal Score_Pct
    }

    Attendance {
        string StudentID FK
        date Date FK
        string Status
        string Reason
    }

    Behavior {
        string StudentID FK
        date Date FK
        string BehaviorType
        string Notes
    }
```

### Dataset Grain & Coverage
| Table | Source CSV | Rows | Key Details |
|---|---|---:|---|
| **`Students`** | `Students - Students.csv.csv` | 1,000 | Classes 1–12, Sections A–C, 52.5% Male / 47.5% Female |
| **`Scores`** | `Scores - Scores.csv.csv` | 30,000 | 5 Subjects × 3 Terms × 3 Exam Types (`MaxScore = 100`, 0 unmatched IDs) |
| **`Attendance`** | `Attendance - Attendance.csv.csv` | 100,000 | Daily logs (`2024-06-16` to `2025-06-16`), 90,048 Present / 9,952 Absent |
| **`Behavior`** | `Behavior - Behavior.csv.csv` | 6,500 | 5 categories (`Disruptive`, `Late`, `Helpful`, `Participative`, `Absent without notice`) |
| **`DimDate`** | Calculated Table (DAX) | 366 | Continuous daily calendar (`2024-06-16` to `2025-06-16`) sorted by `YearMonthSort` |

---

## ⚙️ Data Cleaning & Transformation (Power Query + Modeling)

1. **Header & Schema Standardization:** Cleanly promoted headers and assigned strict column types (`Students[Class]`, `Scores[Score]`, `Scores[MaxScore]` as **Whole Number** so Class sorts numerically `1–12`; `Attendance[Date]` & `Behavior[Date]` as **Date**).
2. **Missing Value Imputation:** All `90,048` `"Present"` records in `Attendance[Reason]` had blank/empty values — cleaned using Power Query **Replace Values** (`""` → `"N/A - Present"`), achieving **100% Valid / 0% Empty / 0% Error** across all tables.
3. **Chronological Month Sorting (`DimDate`):** Created `YearMonthSort = YEAR('DimDate'[Date]) * 100 + MONTH('DimDate'[Date])` and applied **Sort by column** on `DimDate[Month]` (`"MMM yyyy"`) so trends display strictly from `Jun 2024` through `Jun 2025` instead of alphabetically.
4. **Card Value Formatting Fix:** Added `KPI Total Students`, `KPI Present Days`, `KPI Absent Days`, and `KPI Behaviour Count` using `FORMAT(..., "#,##0")` so New Card visuals always display crisp exact figures (`1,000`, `90,048`, `9,952`, `6,500`) instead of rounded `K` abbreviations.

---

## 📐 Key DAX Calculations (`Key Measures` & Calculated Columns)

### Core Analytical Measures
```dax
Total Students = DISTINCTCOUNT('Students'[StudentID])

% Score = DIVIDE(SUM('Scores'[Score]), SUM('Scores'[MaxScore]), 0)

Average Score Per Subject = AVERAGE('Scores'[Score])

Attendance = 
DIVIDE(
    CALCULATE(COUNTROWS('Attendance'), 'Attendance'[Status] = "Present"),
    COUNTROWS('Attendance'),
    0
)

Present Days = CALCULATE(COUNTROWS('Attendance'), 'Attendance'[Status] = "Present")

Absent Days = CALCULATE(COUNTROWS('Attendance'), 'Attendance'[Status] = "Absent")

Behaviour Count = COUNTROWS('Behavior')

Performance Category = 
VAR AvgPct = [% Score]
RETURN
SWITCH(
    TRUE(),
    ISBLANK(AvgPct), BLANK(),
    AvgPct > 0.80, "High",
    AvgPct >= 0.40, "Medium",
    "Low"
)

Student Meta = 
"Class " & SELECTEDVALUE('Students'[Class]) &
" - Sec " & SELECTEDVALUE('Students'[Section]) &
" | " & SELECTEDVALUE('Students'[Gender])
```

### Formatted KPI Card Measures & Row-Level Column
```dax
KPI Total Students = FORMAT([Total Students], "#,##0")
KPI Present Days = FORMAT([Present Days], "#,##0")
KPI Absent Days = FORMAT([Absent Days], "#,##0")
KPI Behaviour Count = FORMAT([Behaviour Count], "#,##0")

-- Calculated Column in Scores Table:
Score % = DIVIDE('Scores'[Score], 'Scores'[MaxScore], 0)
```

---

## 🎯 Interactivity Checklist

* ✅ **Global Slicers:** 4 synchronized dropdown slicers (`Class`, `Section`, `Subject`, `Term`) positioned cleanly across `Academic View` and `Behavioral View`.
* ✅ **Bookmark Navigation:** `Bookmark_Academic` & `Bookmark_Behavioral` configured with **Data unchecked (`suppressData = True`)** so active slicer selections persist seamlessly across tab switches.
* ✅ **Drillthrough Profiling:** Configured on `Students[StudentID]` on `Student Profile` with an intuitive top-left **Back** action button.
* ✅ **Custom Tooltip Page:** Hidden `320×240` `Tooltip Mini` report page displaying mini subject performance and `% Score` context on hover.
* ✅ **Conditional Formatting:** Rule-based row highlighting (`Number`: `> 0.80` Green, `< 0.40` Red) on score tables.
* ✅ **Mobile Layout:** Dedicated vertical phone layout configured on `Academic View`.

---

## 💡 Key Analytical Insights & Faculty Recommendations

*Detailed insights are also archived in [`INSIGHTS_SUMMARY.md`](INSIGHTS_SUMMARY.md).*

1. **Overall Cohort Stability (`90.05%` Attendance, `49.87%` Avg Score):**
   * Across all **1,000 students** (`52.5%` Male, `47.5%` Female) and Classes `1–12`, attendance remains consistently strong at **90.05%** (`90,048` Present vs `9,952` Absent days).
2. **Performance Band Concentration (`97.2%` Medium, `2.8%` Low Priority):**
   * At an aggregated student-overall level, **972 students (97.2%)** fall in the **Medium (`40%–80%`)** band while **28 students (2.8%)** fall below **40% (`Low`)**. Subject-level and exam-level conditional formatting surfaces individual `High (> 80%)` toppers immediately.
3. **Behavioral Distribution (`60.1%` Negative vs `39.9%` Positive Events):**
   * Out of **6,500** logged events, **60.1%** are negative flags (*Disruptive*: `1,333`, *Late*: `1,302`, *Absent without notice*: `1,272`), while **39.9%** represent positive engagement (*Helpful*: `1,299`, *Participative*: `1,294`).
4. **Recommended Educator Actions:**
   * Prioritize targeted mentoring for the **28 Low-Category (`< 40%`)** students surfaced in Page 1's table.
   * Use the right-click **Drillthrough (`Student Profile`)** ahead of parent-teacher conferences to cross-check unexcused absences (`9,952` reason-logged absences) and behavioral remarks alongside subject marks.

---

## 📁 Project Directory Structure

```text
C:\Power BI Projects\Practical Project\
├── Student Dashboard.pbix                  # Master Power BI Report (4 Pages + Mobile Layout)
├── README.md                               # Portfolio & Practical Exam Documentation
├── INSIGHTS_SUMMARY.md                     # Derived Analytical Insights & Faculty Actions
├── Attendance - Attendance.csv.csv         # 100,000 Daily Attendance Records
├── Behavior - Behavior.csv.csv             # 6,500 Behavioral Incident Logs
├── Scores - Scores.csv.csv                 # 30,000 Subject & Term Exam Scores
├── Students - Students.csv.csv             # 1,000 Student Master Records
├── Design_Assets\                          # Exact Theme & Page Backgrounds used in PBIX
│   ├── Student_Exam_Theme.json
│   ├── Exam_P1_Academic_Canvas.png
│   ├── Exam_P2_Behavioral_Canvas.png
│   └── Exam_P3_StudentProfile_Canvas.png
├── Page_Guides\                            # Visual Layout Guides (X, Y, W, H only)
│   ├── Page1_Academic_View_Guide.png
│   ├── Page2_Behavioral_View_Guide.png
│   ├── Page3_Student_Profile_Guide.png
│   └── Page4_Tooltip_Mini_Guide.png
└── screenshots\                            # Final Report Screenshots
    ├── page1_academic_view.jpg
    ├── page2_behavioral_view.jpg
    ├── page3_student_profile_drillthrough.jpg
    └── page4_tooltip_mini.png
```

---

## 👨‍💻 Author & Project Credits

* **Author:** **Rudhiyansh Sandanshiv**
* **Institute:** Red & White Skill Education
* **Tools & Stack:** Microsoft Power BI Desktop, Power Query (M), DAX, Star Schema Data Modeling, JSON Report Theming
