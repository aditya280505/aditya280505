<!-- =========================================================
     HR ATTRITION ANALYTICS | README
     Design: Midnight Teal
     ========================================================= --><p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,45:0F766E,100:14B8A6&height=250&section=header&text=HR%20Attrition%20Analytics&fontSize=48&fontColor=F1F5F9&animation=fadeIn&fontAlignY=36&desc=Turning%20Workforce%20Data%20into%20Retention%20Insights&descAlignY=58&descAlign=50&descSize=17&descColor=CCFBF1" width="100%" alt="HR Attrition Analytics banner"/>
</p><p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1600&color=22D3EE&center=true&vCenter=true&width=760&height=38&lines=Who+is+leaving%3F;Where+does+attrition+concentrate%3F;What+can+HR+do+to+improve+retention%3F" alt="Project questions"/>
</p><p align="center">
  <img src="https://img.shields.io/badge/EXCEL-0F766E?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel"/>
  <img src="https://img.shields.io/badge/MYSQL-0E7490?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/POWER_BI-0F766E?style=for-the-badge&logo=powerbi&logoColor=white" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-115E59?style=for-the-badge&logo=powerbi&logoColor=white" alt="DAX"/>
</p><p align="center">
  <img src="https://img.shields.io/badge/PROJECT-HR%20ANALYTICS-134E4A?style=flat-square" alt="HR Analytics"/>
  <img src="https://img.shields.io/badge/DASHBOARD-2%20PAGES-0E7490?style=flat-square" alt="Two page dashboard"/>
  <img src="https://img.shields.io/badge/DATASET-IBM%20HR%20(SYNTHETIC)-334155?style=flat-square" alt="Synthetic IBM HR dataset"/>
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-15803D?style=flat-square" alt="Completed"/>
</p><p align="center">
  <a href="#-project-overview">Overview</a> &nbsp;·&nbsp;
  <a href="#-dashboard-preview">Dashboard</a> &nbsp;·&nbsp;
  <a href="#-key-findings">Findings</a> &nbsp;·&nbsp;
  <a href="#-recommendations">Recommendations</a> &nbsp;·&nbsp;
  <a href="#-technical-workflow">Workflow</a> &nbsp;·&nbsp;
  <a href="#-repository-structure">Files</a>
</p>
<!-- ========================= PROJECT SNAPSHOT ========================= --><h2 align="center">PROJECT SNAPSHOT</h2><table align="center">
  <tr>
    <td align="center" width="25%">
      <h2>16.12%</h2>
      <sub><b>ATTRITION RATE</b></sub>
    </td>
    <td align="center" width="25%">
      <h2>237</h2>
      <sub><b>EMPLOYEES LEFT</b></sub>
    </td>
    <td align="center" width="25%">
      <h2>~1,470</h2>
      <sub><b>WORKFORCE</b></sub>
    </td>
    <td align="center" width="25%">
      <h2>6,503</h2>
      <sub><b>AVG. MONTHLY SALARY</b></sub>
    </td>
  </tr>
</table><p align="center"><sub>Key figures from the analyzed IBM HR synthetic dataset.</sub></p>🎯 Project Overview
Employee attrition affects productivity, recruitment costs, and team stability. Knowing how many employees leave is useful, but understanding which workforce segments experience higher attrition helps HR teams focus their retention efforts.

This project explores employee attrition patterns and answers three business questions:
1. Which employee groups have the highest attrition?
2. How are overtime and salary associated with employees leaving?
3. Where should HR prioritize retention initiatives?
The analysis follows an end-to-end workflow: Excel for data cleaning, MySQL for querying and exploratory analysis, and Power BI for an interactive two-page dashboard supported by DAX measures.
[!NOTE]
Business problem: Identify workforce segments with higher attrition so that HR teams can make more focused, evidence-based retention decisions. The analysis covers department, age group, gender, job role, monthly salary, and overtime status.

Project Objectives
- Measure overall employee attrition and retention.
- Identify departments and job roles with higher attrition.
- Compare attrition across age groups and gender.
- Examine the relationship between overtime and attrition.
- Compare average monthly salary for employees who stayed and left.
- Build an interactive dashboard for workforce exploration.
- Convert analytical findings into practical HR recommendations.
📊 Dashboard Preview
The Power BI report contains two pages. Slicers for Department, Gender, Overtime, and Age Group allow users to filter the report and explore workforce patterns.
01 — Workforce Overview
A high-level view of headcount, attrition KPIs, department distribution, and employee demographics.
<p align="center">
  <img src="Screenshots/Workforce_Overview.png" alt="Workforce Overview Power BI dashboard" width="100%"/>
</p>02 — Attrition Drivers
A deeper analysis of attrition across age group, department, job role, overtime status, gender, and salary.
<p align="center">
  <img src="Screenshots/Attrition_Drivers.png" alt="Attrition Drivers Power BI dashboard" width="100%"/>
</p>🔎 Key Findings
[!IMPORTANT]
Overall takeaway: Attrition is more concentrated among younger and lower-paid employees, sales-oriented roles, and employees working overtime. Workload and compensation are important areas for further HR investigation.

1. Overtime is strongly associated with attrition
<p align="center">
  <img src="https://img.shields.io/badge/WITH%20OVERTIME-30.53%25-B45309?style=for-the-badge&labelColor=1F2937" alt="With overtime attrition rate"/>
  &nbsp;
  <img src="https://img.shields.io/badge/WITHOUT%20OVERTIME-10.44%25-0F766E?style=for-the-badge&labelColor=1F2937" alt="Without overtime attrition rate"/>
</p>Employees working overtime leave at almost three times the rate of those who do not. They represent about 28% of the workforce but roughly half of all employees who left.
2. Attrition is highest among the youngest employees
Age Group	Attrition Rate
Under 25	39.18%
25–34	20.22%
35–44	10.10%
45–54	10.20%
55+	15.94%


3. Employees who left had lower average monthly salaries
<p align="center">
  <img src="https://img.shields.io/badge/STAYED-6%2C833%20%2F%20MONTH-0F766E?style=for-the-badge&labelColor=1F2937" alt="Average monthly salary of employees who stayed"/>
  &nbsp;
  <img src="https://img.shields.io/badge/LEFT-4%2C787%20%2F%20MONTH-B45309?style=for-the-badge&labelColor=1F2937" alt="Average monthly salary of employees who left"/>
</p>Employees who left earned roughly 30% less on average than employees who stayed.
4. Sales Representative is the highest-risk job role
<details open>
<summary><b>View attrition rate by job role</b></summary>Job Role	Attrition Rate
Sales Representative	39.76%
Laboratory Technician	23.94%
Human Resources	23.08%
Sales Executive	17.48%
Research Scientist	16.10%
Manufacturing Director	6.90%
Healthcare Representative	6.87%
Manager	4.90%
Research Director	2.50%


</details>Entry-level and customer-facing roles show higher attrition in this dataset, while senior roles show comparatively lower rates.
5. Sales has the highest department-level attrition
Department	Attrition Rate
Sales	20.62%
Human Resources	19.05%
Research & Development	13.84%


6. Gender distribution of employees who left
Of the 237 employees who left, 150 (63.29%) were male and 87 (36.71%) were female.
[!WARNING]
These figures represent the share of leavers, not the gender-specific attrition rate. They should be interpreted alongside the gender distribution of the overall workforce.

💡 Recommendations
Focus Area	Recommended Action	Supporting Finding
Workload Management	Review overtime patterns, monitor extended hours, and assess team workload.	Overtime attrition is almost 3× higher.
Compensation Review	Benchmark pay, especially for entry-level and sales roles.	Employees who left earned roughly 30% less.
Early-Career Retention	Strengthen onboarding, mentorship, and career development paths.	Under-25 attrition is 39.18%.
Sales Retention	Review targets, incentives, and progression for Sales Representatives.	Sales Representative attrition is 39.76%.
Employee Engagement	Use pulse surveys and stay interviews to identify concerns early.	Helps surface issues before resignation.
Workforce Planning	Track attrition by age group and job role each quarter.	Helps detect emerging attrition hotspots.


🗂️ Dataset
Source: IBM HR Analytics Employee Attrition & Performance

This project uses a synthetic dataset created for analytics and research. It does not contain real employee records; findings are intended to demonstrate an analytics workflow.
<details>
<summary><b>View selected column descriptions</b></summary>Column	Description
Age	Employee age
Gender	Employee gender
Department	Employee department
JobRole	Employee job role
MonthlyIncome	Employee monthly salary
JobSatisfaction	Job satisfaction level
YearsAtCompany	Employee tenure at the company
OverTime	Whether the employee works overtime
Attrition	Whether the employee left


</details>Dataset Files
File	Description
WA_Fn-UseC_-HR-Employee-Attrition.csv	Original IBM HR Analytics dataset as downloaded from the source
HR_Attrition_Original.csv	Unmodified working copy of the raw data
HR_Cleaned.csv	Cleaned dataset used for SQL analysis and Power BI


🛠️ Tech Stack
<table>
  <tr>
    <th align="left">Technology</th>
    <th align="left">How it was used</th>
  </tr>
  <tr>
    <td><b>Microsoft Excel</b></td>
    <td>Data cleaning and preliminary analysis</td>
  </tr>
  <tr>
    <td><b>MySQL</b></td>
    <td>SQL querying and exploratory analysis</td>
  </tr>
  <tr>
    <td><b>Power BI</b></td>
    <td>Data modeling and interactive dashboard development</td>
  </tr>
  <tr>
    <td><b>DAX</b></td>
    <td>Calculated measures and KPI creation</td>
  </tr>
  <tr>
    <td><b>GitHub</b></td>
    <td>Version control and project documentation</td>
  </tr>
</table>⚙️ Technical Workflow
```mermaid
flowchart LR
    A[IBM HR Dataset] --> B[Data Cleaning<br/>Excel]
    B --> C[Exploratory Analysis<br/>MySQL]
    C --> D[Data Connection<br/>Power BI]
    D --> E[Dashboard Development<br/>DAX + Power BI]
    E --> F[Insights & Recommendations]
    F --> G[GitHub Documentation]
```
Stage	Work Completed
1. Data Collection	Obtained the IBM HR Analytics dataset
2. Data Cleaning	Cleaned and standardized data in Excel
3. Data Analysis	Performed exploratory analysis using MySQL
4. Data Connection	Connected MySQL data to Power BI
5. Workforce Overview	Built a dashboard page for headcount and demographics
6. Attrition Drivers	Built a page analyzing employee attrition patterns
7. Insights	Identified trends and prepared business recommendations
8. Documentation	Organized project files and documented the workflow


⚠️ Limitations
- The dataset is synthetic, so the results demonstrate analytical methods rather than real-world workforce conclusions.
- The analysis identifies associations, not causation. For example, the data cannot prove that overtime causes employees to leave.
- Gender figures show the share of leavers, not gender-specific attrition rates.
📁 Repository Structure
HR-Attrition-Analytics/
├── Dataset/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv
│   ├── HR_Attrition_Original.csv
│   └── HR_Cleaned.csv
├── Excel/
│   └── HR_Attrition_Analysis.xlsx
├── SQL/
│   └── HR_Attrition_Analysis.sql
├── PowerBI/
│   └── HR_Attrition_Dashboard.pbix
├── Screenshots/
│   ├── Workforce_Overview.png
│   └── Attrition_Drivers.png
└── README.md
▶️ How to Use
1. Clone this repository:
   git clone https://github.com/aditya280505/HR-Attrition-Analytics.git
2. Review the original and cleaned datasets in the Dataset/ folder, or explore the Excel workbook.
3. Load HR_Cleaned.csv into MySQL and execute SQL/HR_Attrition_Analysis.sql.
4. Open PowerBI/HR_Attrition_Dashboard.pbix in Power BI Desktop.
5. Use the dashboard slicers to explore attrition patterns.
📦 Deliverables
- Original and cleaned HR analytics datasets
- Excel-based data cleaning and analysis
- MySQL queries for exploratory analysis
- Interactive two-page Power BI dashboard
- Key findings and business recommendations
- Project documentation and repository structure
👤 Author
<p align="center">
  <b>Aditya Borgaonkar</b><br/>
  <sub>Data Analytics&nbsp; • &nbsp;Artificial Intelligence&nbsp; • &nbsp;Machine Learning</sub>
</p><p align="center">
  <a href="https://www.linkedin.com/in/adityaborgaonkar280505">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/aditya280505">
    <img src="https://img.shields.io/badge/GitHub-0B1120?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p><p align="center"><sub>If you found this project useful, consider giving the repository a ⭐</sub></p><p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:14B8A6,55:0F766E,100:0B1120&height=120&section=footer" width="100%" alt="Midnight Teal footer"/>
</p><div align="center">

# Hi, I'm Aditya Borgaonkar 👋

### Aspiring Data Analyst | Business Intelligence | AI & Machine Learning

Turning data into insights and insights into better decisions.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=36BCF7&center=true&vCenter=true&width=650&lines=Data+Analytics+%7C+Business+Intelligence;SQL+%7C+Python+%7C+Power+BI;Exploring+AI+%26+Machine+Learning" />

[LinkedIn](https://www.linkedin.com/in/adityaborgaonkar280505/) • [GitHub](https://github.com/aditya280505) • [Email](mailto:borgaonkaraditya1@gmail.com)

</div>

---

## 👨‍💻 About Me

I'm a Computer Science undergraduate specializing in Artificial Intelligence & Analytics at MIT ADT University, Pune.

- 🎓 B.Tech CSE (AI & Analytics) | 2023–2027
- 📊 Interested in Data Analytics and Business Intelligence.
- 💻 Working with SQL, Python, Excel and Power BI.
- 🤖 Exploring Machine Learning, AI and predictive analytics.
- 🚀 Building practical projects to solve real-world business problems.
- 🎯 Currently preparing for Data Analyst and BI Analyst opportunities.

---

## 🛠️ Technical Skills

### Programming & Data Analysis
<p>
<img src="https://skillicons.dev/icons?i=python,mysql,r" />
</p>

- Python
- SQL
- MySQL
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Business Intelligence & Visualization
<p>
<img src="https://skillicons.dev/icons?i=powerbi" />
</p>

- Power BI
- Tableau
- Microsoft Excel
- Plotly

### Machine Learning & AI
<p>
<img src="https://skillicons.dev/icons?i=sklearn,tensorflow" />
</p>

- Scikit-learn
- XGBoost
- Classification & Regression
- Feature Engineering
- Exploratory Data Analysis

### Tools & Platforms
<p>
<img src="https://skillicons.dev/icons?i=git,github,vscode,jupyter" />
</p>

- Jupyter Notebook
- Google Colab
- Git & GitHub
- Streamlit

---

## 📂 Featured Projects

### 1. HR Attrition Analytics
**Status: Completed ✅**

Analyzed employee attrition patterns to identify workforce trends and potential retention challenges.

**Tools:** Excel | MySQL | Power BI

**Key Highlights:**
- Data cleaning and preprocessing.
- SQL-based business analysis.
- Interactive HR dashboards.
- Attrition analysis by department, age, overtime and salary.

[View Project →](https://github.com/aditya280505)

---

### 2. Olist E-Commerce Analytics
**Status: Upcoming 🔄**

An e-commerce analytics project focused on understanding sales performance, customer behavior and business trends.

**Planned Tools:** MySQL | Python | Power BI

**Planned Highlights:**
- Order and revenue analysis.
- Customer behavior analysis.
- Product performance.
- Business insights and recommendations.

---

### 3. Retail Demand Forecasting
**Status: Upcoming 🔜**

A time-series forecasting project designed to predict future retail sales using historical data.

**Planned Tools:** Python | XGBoost | Power BI

**Planned Highlights:**
- Time-series data preparation.
- Lag feature engineering.
- Predictive modeling.
- Forecast visualization.

---

## 🌱 Currently Learning

- Advanced SQL and Window Functions.
- Power BI Dashboard Development.
- Business Analytics and Data Storytelling.
- Machine Learning and Predictive Analytics.
- Data Modeling and ETL Fundamentals.

---

## 🎯 Career Roadmap

| Area | Goal | Status |
|---|---|---|
| Excel | Data Cleaning & Analysis | ✅ |
| SQL | Advanced Queries | 🟡 |
| Power BI | Interactive Dashboards | 🟡 |
| Data Analytics | Portfolio Projects | 🟡 |
| Python | Data Analysis & ML | 🟡 |
| Machine Learning | Predictive Analytics | 🔜 |

---

## 📊 GitHub Statistics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=aditya280505&show_icons=true&theme=tokyonight&hide_border=true" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aditya280505&layout=compact&theme=tokyonight&hide_border=true" />

<img width="90%" src="https://github-readme-streak-stats.herokuapp.com/?user=aditya280505&theme=tokyonight&hide_border=true" />

</div>

---

## 🤝 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/adityaborgaonkar280505/)

[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/aditya280505)

[![Email](https://img.shields.io/badge/Email-Contact-red?style=for-the-badge&logo=gmail)](mailto:borgaonkaraditya1@gmail.com)

</div>

<div align="center">

### Thanks for visiting my profile! ⭐

*Always learning. Always building. Always improving.*

</div>
