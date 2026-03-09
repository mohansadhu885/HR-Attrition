###  **HR Attrition Analysis – Excel Cleaning \& Power BI Dashboard**



####    Project Overview



Employee attrition is a major challenge for organizations because it affects productivity, hiring costs, and team stability.



This project analyzes an HR dataset to identify the **key factors influencing employee attrition.**

The goal is to transform raw HR data into meaningful insights using **Excel for data cleaning and transformation** and **Power BI for visualization and dashboard development**.



The dashboard helps HR teams understand patterns in employee turnover and supports data-driven decisions to improve employee retention.





---



#####   Project Objectives



\* Identify departments and job roles with the highest attrition

\* Analyze how salary, overtime, job satisfaction, and tenure affect attrition

\* Discover employee demographics related to attrition

\* Build an interactive Power BI dashboard for HR decision-making





---



######  Tools Used



| Tool            | Purpose                              |

| ----------------| ------------------------------------ |

| Microsoft Excel | Data cleaning and preparation        |

| Power BI        | Data modeling and dashboard creation |

| DAX             | Calculated measures and KPIs         |

| Data Analysis   | Exploratory Data Analysis (EDA)      |





---



######  Dataset Information



Dataset:  **HR Analytics Employee Attrition Dataset**



Total Records: **1470 employees**





###### Key columns include:



\* Age

\* Department

\* Job Role

\* Monthly Income

\* Job Satisfaction

\* Years at Company

\* Overtime

\* Attrition

\* Education

\* Business Travel

\* Marital Status



Target variable: **Attrition (Yes / No)**





---



######  **Step 1: Data Cleaning in Excel**



Before creating the dashboard, the dataset was cleaned and transformed using Excel.



* Check for **Missing Values**



Used filters and conditional formatting to identify missing values.



Steps:



\* Select dataset

\* Go to **Home → Conditional Formatting → Highlight Cell Rules → Blanks**



No critical missing values were found.





* Remove **Duplicates**



Steps:



**Data → Remove Duplicates**



This ensures every employee record is unique.





* **Standardize** Text Values



Example:



| Before      | After |

| ----------- | ----- |

| Male / male | Male  |

| Yes / yes   | Yes   |



This avoids grouping issues in Power BI.





* Create **Age Group** Column



To analyze attrition by employee age segments.



Excel Formula:





=IF(Age<=25,"18-25",

IF(Age<=35,"26-35",

IF(Age<=45,"36-45","46+")))



*  Create **Income Group** Column



Helps analyze salary impact on attrition.



Formula:





=IF(\[MonthlyIncome]<5000,"Low",

IF(\[MonthlyIncome]<10000,"Medium","High"))





*  Create **Tenure Group** Column



Used to analyze attrition based on employee experience.



Formula:



=IF(\[YearsAtCompany]<=1,"1 Year",

IF(\[YearsAtCompany]<=3,"1-3 Years",

IF(\[YearsAtCompany]<=5,"3-5 Years","5+ Years")))





---





###### **Step 2: Data Analysis in Excel (EDA)**



Initial analysis was done using **Pivot Tables**.



Examples:



*  Attrition by **Department**



Pivot Table Setup:



**Rows → Department**

**Values → Attrition (Count)**





Attrition by **Job Role**



**Rows → Job Role**

**Values → Attrition Count**







*  Attrition by **Overtime**



**Rows → Overtime**

**Values → Attrition Count**



This helped identify patterns before building the dashboard.





---



######  **Step 3: Power BI Data Modeling**



The cleaned dataset was imported into Power BI.



Steps:



1\. Open Power BI Desktop

2\. Click \*Get Data → Excel\*

3\. Load the cleaned dataset

4\. Verify column data types

5\. Create relationships if multiple tables exist





###### **Step 4: DAX Measures Created**



1\. Total Employees:



Total Employees **= COUNT(Employee ID)**





2\. Attrition Count\*\*:\*\*



Attrition Count =**CALCULATE(COUNT(Employee ID),Attrition = "Yes")**





3\. Attrition Rate



Attrition Rate =**DIVIDE(\[Attrition Count],\[Total Employees])**





4\. Average Monthly Income





Avg Monthly Income =**AVERAGE(Monthly Income)**





---



######  **Step 5: Dashboard Visualizations**



The Power BI dashboard includes the following visuals:



 **KPI Cards:**



\* Total Employees

\* Attrition Count

\* Attrition Rate

\* Average Monthly Income





* Attrition by **Job Role**



Key finding:

Sales Representatives show the highest attrition rate.





* Attrition by **Department**



Comparison of attrition across:

\* Sales

\* HR

\* R\&D





* Attrition by **Job Satisfaction**



Analyzes the relationship between employee satisfaction and attrition.



Observation:

Lower satisfaction levels show higher attrition.





* Attrition by **Overtime**



Comparison of employees who work overtime vs those who do not.



Insight:

Employees working overtime are more likely to leave.





* Attrition by **Income Group**



Shows how salary level impacts employee retention.



Observation:

Employees in the lower salary group show higher attrition.





* Attrition by **Tenure**



Analyzes employee turnover based on years at company.



Insight:

Employees within their first year have the highest attrition rate.





---



##### **Key Insights:**

###### 

1\. Sales Representatives show the highest attrition rate.

2\. Employees with less than 2 years tenure are more likely to leave.

3\. Overtime employees have higher attrition probability.

4\. Lower salary groups experience higher attrition.

5\. Job satisfaction is strongly related to employee retention.





---



#####  **Business Recommendations**



Based on the analysis:



\* Improve onboarding programs for new employees.

\* Monitor overtime workload to prevent burnout.

\* Review salary structures for lower income employees.

\* Provide career development opportunities.

\* Improve employee engagement programs.





---



#####  **Dashboard Preview**



(Add dashboard screenshot here)





---



#####  **Project Structure**





HR-Attrition-Analysis

│

├── Dataset

│   └── HR\_Attrition.csv

│

├── Excel\_Cleaning

│   └── HR\_Attrition\_Cleaned.xlsx

│

├── PowerBI\_Dashboard

│   └── HR\_Attrition\_Dashboard.pbix

│

├── Images

│   └── Dashboard\_Screenshot.png

│

└── README.md





---



#####  **Skills Demonstrated**



\* Data Cleaning

\* Exploratory Data Analysis (EDA)

\* Excel Formulas

\* Data Visualization

\* Power BI Dashboard Development

\* Business Insight Generation





---



#####  **Conclusion**



\* This project demonstrates how raw HR data can be transformed into actionable insights using Excel and Power BI.



\* The dashboard enables HR teams to identify attrition drivers and develop strategies to improve employee retention.

