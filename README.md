# How I Transition into Data Analytics (Self-Study Route)

_(updated 18 Nov 2026)_

Hi, I'm Katie. I'm sharing my experience on how I transitioned into data analytics and here are my resources.

"🌟 Katie's pick" marks resources I've tried myself and recommend.

What you should know before you start:
- Self-study is challenging. There's no syllabus, instructor or classmates, so you find your own answers and fix your own errors.
- If time is tight, self-study may not be the best route. With consistency and determination it's still doable.
- Entry-level roles are competitive. A portfolio of real projects (the last step) matters more than any certificate.

No course here sponsors me. 

Disclosure: I previously worked on SQL content for DataLemur which appears in the tutorial and interview prep sections. 

## 📚 Table of Contents
- [How and Where to Start?](#how-and-where-to-start)
- [What are the Technical Skills to Learn?](#my-advice-on-technical-skills-to-learn)
- [Where to Learn Excel & Google Sheets?](#-where-to-learn-excel--google-sheets)
- [Where to Learn SQL?](#-where-to-learn-sql)
- [Optional: A Little Statistics](#-optional-a-little-statistics)
- [Where to Learn Tableau & Power BI?](#-where-to-learn-tableau--power-bi)
- [Where to Learn Python?](#-where-to-learn-python)
- [Using AI as a Data Analyst](#-using-ai-as-a-data-analyst)
- [How to Create a Portfolio on GitHub?](#how-to-create-a-portfolio-on-github)

## How and Where to Start?

If you're reading this, you're probably interested in starting a career in data analytics, but don't know where to begin or whether it's the right path for you. I totally get it - I was once in your shoes! 🧐

**👩🏻‍💻 Course**
To start, I recommend taking a **general data analytics course** like the [Google Data Analytics](https://www.coursera.org/professional-certificates/google-data-analytics) which covers spreadsheets, SQL (BigQuery), Tableau and R and has since added AI-assisted modules.

This course provides:
- An **overview of data analytics**
- An **introduction to the skills and tools** you'll learn
- Flexible, study-at-your-own-pace courses
- A certificate you can put on your resume

On average, people complete these in 2 to 6 months and the faster you complete it, the less you pay. 😇

**‼️IMPORTANT‼️**
- This course is marketed as job-ready programmes. In my experience, that's not true. 🥲
- What you learn from one course is **NOT ENOUGH to get an entry-level job** or pass a technical interview.
- At most, the course contributed 5-10% to my learning.

**🏕️ Bootcamp**

I highly recommend Alex the Analyst's free [data analyst bootcamp](https://www.youtube.com/playlist?list=PLUaB-1hjhk8FE_XZ87vPPSfHqb6OcM0cF) on YouTube. It covers SQL, Excel, Tableau, Power BI, Python and portfolio projects. It's an excellent resource if you're new to data analytics or want to improve your skills in any of these tools.

You don't need both options above. Pick one to start, then move on to the steps after it.

Thus, I'm sharing the following resources to help you continue your studies after completing the course.

## My Advice on Skills to Learn

In my opinion, you should focus on these skills in the following order:
1. Excel / Google Sheets (you'll likely use it every week at work)
2. SQL
3. Tableau / Power BI (pick one, the skills transfer)
4. Python

Statistics is optional. Once you can query data, a little of it helps you judge what the numbers mean. Pick it up when a role asks for it.

I found SQL to be the **easiest and most essential skill** for any data analyst role. It's a crucial language for extracting, manipulating, and analyzing data. Once you understand SQL, you'll have an easier time learning other tools like Tableau, which relies on SQL-style logic for calculated fields.

Python is not always required for data analysts. In some companies, it's only good-to-have, while in others it's a must-have. Learn it if you're aiming at tech companies or at data scientist or data engineer roles.

# 📈 Where to Learn Excel & Google Sheets

Excel is still one of the most common skills in data analyst job ads, so don't skip it.

### 🎯 Skills to Learn
- Lookup: XLOOKUP, INDEX/MATCH.
- Conditional formulas: SUMIFS, COUNTIFS, AVERAGEIFS, IF, IFS.
- Dynamic arrays: FILTER, SORT, UNIQUE, SEQUENCE.
- Text and date manipulation.
- PivotTables and PivotCharts.
- Power Query for cleaning and transforming data.
- Data validation and conditional formatting.
- Google Sheets QUERY, ARRAYFORMULA, FILTER and IMPORTRANGE.
- Basic automation using Office Scripts or Google Apps Script.

**Important:** Power Query is particularly valuable for analysts who repeatedly receive CSV files or Excel exports that need cleaning and combining.

**Excel**

### 📚 Courses
1. Excel for Data Analysis: Essential Skills & Techniques (IBM, Coursera) [Freemium][Beginner] - IBM's beginner course on Excel, about 13 hours. Covers formulas, cleaning data, filtering, lookups and pivot tables, with a final project. Free to enroll, and the certificate costs extra - https://www.coursera.org/learn/excel-basics-data-analysis-ibm

### 📺 YouTube
1. Kevin Stratvert - Excel 🌟 - https://youtube.com/playlist?list=PLlKpQrBME6xLDnoK7OovAVVsGNV55MS3K&si=qIcIZ-cM7-7n5HBL
2. Leila Gharani - Excel 🌟 - https://youtube.com/playlist?list=PLmHVyfmcRKyx1KSoobwukzf1Nf-Y97Rw0&si=2cfwjEQTK-aDE5e7

### ✏️ Practice
2. W3Schools Excel exercises [Free][Beginner] - Short exercises with answers for each chapter - https://www.w3schools.com/Excel/excel_exercises.php

**Google Sheets**

### 📚 Courses
1. Getting Started with Google Sheets (Coursera) [Freemium][Beginner] - Free to take with paid option for the certificate, quizzes and projects - https://www.coursera.org/learn/getting-started-with-google-sheets

### 📺 YouTube
1. Kevin Stratvert - Google Sheets - https://youtu.be/TENAbUa-R-w?si=DDl0SpgRNMT2__jM
2. Leila Gharani - Google Sheets - https://youtube.com/playlist?list=PLmHVyfmcRKyy0mPWTS5JL99PySzLPiJYu&si=91n6vNLvMh3NN3SG

***

# 📕 Where to Learn SQL

🌟 is my tried-and-tested favourite.

### 🎯 Skills to Learn
- Querying: SELECT, WHERE, ORDER BY, LIMIT.
- Aggregation: COUNT, SUM, AVG, GROUP BY, HAVING.
- Joins: INNER JOIN and LEFT JOIN, and when to use each.
- Conditional logic: CASE WHEN.
- Subqueries and CTEs.
- Window functions: ROW_NUMBER, RANK, LAG, LEAD, running totals.
- Dates and strings: date functions, string functions.
- Cleaning data: NULLs, duplicates, DISTINCT, COALESCE.

**Important:** Joins and window functions come up most often in interviews.

### 📺 Tutorial
1. Alex Freberg 🌟
- Basic - A 4-part video series that covers the basics of SQL, including creating tables, inserting data, and querying data - https://www.youtube.com/playlist?list=PLUaB-1hjhk8GT6N5ne2qpf603sF26m2PW
- Intermediate - A 5-part video series that covers more advanced topics, including joins, subqueries, and functions - https://www.youtube.com/playlist?list=PLUaB-1hjhk8HTgPnBukmMq7QTe83ANirL
- Advanced - A 4-part video series that covers advanced SQL topics such as window functions, recursive queries, and common table expressions - https://www.youtube.com/playlist?list=PLUaB-1hjhk8EBZNL4nx4Otoa5Wb--rEpU

2. Programming with Mosh 🌟 - A 3-hour course that covers the basics of SQL - https://www.youtube.com/watch?v=7S_tz1z_5bA&t=44s
3. DataLemur SQL Tutorial 🌟 [Beginner-Advanced] - I wrote this tutorial - https://datalemur.com/sql-tutorial

### 📚 Courses

**Free**
1. Udacity SQL for Data Analysis 🌟 [Free][Beginner] - https://www.udacity.com/course/sql-for-data-analysis--ud198
2. Danny Ma SQL Masterclass Course 🌟 [Free][Beginner]- https://github.com/DataWithDanny/sql-masterclass
3. StrataScratch Comprehensive SQL [Free][Beginner] - https://www.stratascratch.com/learn/comprehensive-sql
4. ThoughtSpot SQL Tutorial [Free][Beginner-Intermediate] - Business-style questions on real data, good for window functions - https://www.thoughtspot.com/sql-tutorial/introduction-to-sql

**Paid**
1. This is Serious SQL 🌟 [Paid][Intermediate-Advanced] - I highly recommend this course. I myself took this and it improved my SQL massively - https://www.datawithdanny.com/courses/serious-sql

### ✏️ Practice Your SQL
1. SQL Bolt 🌟 [Free][Beginner-Intermediate] - Absolute beginners; interactive lessons - https://sqlbolt.com/
2. Select Star SQL 🌟 [Free][Beginner-Intermediate] - https://selectstarsql.com/
3. SQL Murder Mystery [Free][Beginner] - Interactive game that teaches you SQL basics by solving a murder case. Runs in your browser. - https://mystery.knightlab.com/walkthrough.html

### 📝 Portfolio Projects
1. 8-Week SQL Challenge 🌟 [Free][Intermediate-Advanced] - 8 different SQL case studies designed to improve your SQL skills. - https://8weeksqlchallenge.com

(You can check out my Github repo for solutions: [https://github.com/katiehuangx/8-Week-SQL-Challenge](https://github.com/katiehuangx/8-Week-SQL-Challenge))

### ⏰ Practice For Technical Interviews
1. DataLemur 🌟 [Freemium][Intermediate-Advanced] - Real-world SQL interview questions with detailed solutions and explanations. I wrote many of the questions and solutions - https://datalemur.com
2. StrataScratch 🌟 [Freemium][Intermediate-Advanced] - Large bank of interview questions across SQL and Python. Free tier plus paid plans - https://platform.stratascratch.com/coding?code_type=1

### 📚 Books
1. Practical SQL: A Beginner's Guide to Storytelling with Data by Anthony DeBarros
2. SQL for Data Analysis: Advanced Techniques for Transforming Data into Insights by Cathy Tanimura

### 💻 Which SQL Software to Use?

When you want your own local setup, these are the common free choices. In tech-speak, we call them SQL flavours.
- PostgreSQL (Windows, Mac, Linux, free) - https://www.postgresql.org/download/
- MySQL Workbench (Windows and Mac, free) - https://www.mysql.com/products/workbench/
- Microsoft SQL Server (Alex Freberg's course uses it. The free Express edition is enough for learning) - https://www.microsoft.com/en-us/sql-server/sql-server-downloads

The basics are the same across all of them. Pick the one your course uses and learn the differences later.

***

# 📊 Optional: A Little Statistics

Once you can query data, a little statistics helps you judge what the numbers mean. You don't need it before SQL. Pick it up when a role asks for it.

### 📺 YouTube
1. StatQuest: Statistics Fundamentals 🌟 [Free][Beginner] - Josh Starmer's playlist covers probability, distributions, sampling and hypothesis testing - https://www.youtube.com/@statquest

### 📚 Courses
1. Khan Academy: Statistics and Probability [Free][Beginner] - Free lessons and practice on graphs, summary statistics, linear regression and hypothesis testing - https://www.khanacademy.org/math/statistics-probability

***

# 📊 Where to Learn Tableau & Power BI

Tableau and Power BI are business intelligence and data visualization tools that let you build interactive dashboards and reports. 

Pick one to learn. I recommend you to go with Power BI because it's free to download and most job ads (in Malaysia) are using Power BI. 

Download them here:
- Tableau Desktop (14-day trial) - https://www.tableau.com/products/desktop-free/download
- Tableau Public (free, but your work is public) - https://public.tableau.com/app/discover
- Power BI Desktop (free to download on Windows only; on a Mac, use Power BI in the browser) - https://powerbi.microsoft.com/en-us/desktop/

### 📺 Tableau - YouTube
1. Andy Kriebel 🌟 - A YouTube channel with many helpful Tableau tutorials. - https://www.youtube.com/c/AndyKriebel/featured
2. Alex Freberg's Tableau Tutorials 🌟 [Beginner] - https://www.youtube.com/playlist?list=PLUaB-1hjhk8GwbqoVmo_5zuhOa0Tcl3xC

### 📚 Tableau - Courses
1. Tableau official free training videos [Free] - https://www.tableau.com/learn/tutorials
2. Codecademy Learn Tableau for Data Visualization [Free][Beginner] - https://www.codecademy.com/learn/bi-dashboards-with-tableau

### ✨ Tableau Practice & Inspiration
1. Tableau User Groups [Free] - Community-led meetups, online and in person, where you can learn and ask questions. Sign up for a free account to join - https://www.tableau.com/community/user-groups
2. Tableau Viz of the Day 🌟 [Free] - https://public.tableau.com/app/discover/viz-of-the-day
3. Workout Wednesday [Free] - https://www.workout-wednesday.com/

### 📕 Books
1. Storytelling with Data (Cole Nussbaumer Knaflic) [Paid] - A guide to explaining data clearly with charts and a story. A 10th anniversary edition came out in January 2026 - https://www.storytellingwithdata.com/

***

# 🐍 Where to Learn Python

For setup, Alex's [data analyst bootcamp](https://www.youtube.com/playlist?list=PLUaB-1hjhk8FE_XZ87vPPSfHqb6OcM0cF) includes a video on installing Jupyter Notebook/Anaconda. Kaggle's free notebooks also run in your browser with nothing to install.

Python can wait. Get comfortable with SQL, a spreadsheet tool and one BI tool first, unless the roles you're aiming for ask for it.

### 🎯 Skills to Learn
- Basics: variables, data types, loops, functions, lists and dictionaries.
- pandas: loading CSV and Excel files, filtering, sorting.
- Cleaning data: missing values, duplicates, data types, dates and text.
- Combining and summarising: groupby, merge, pivot tables.
- NumPy basics.
- Charts with matplotlib or seaborn.
- Working in Jupyter notebooks.
- Loading SQL query results into pandas.

**Important:** pandas is the part analysts use most, so spend most of your time there.

### 📺 YouTube
1. Programming with Mosh 🌟 [Beginner] - https://www.youtube.com/watch?v=_uQrJ0TkZlc&t=8118s
2. freeCodeCamp Data Analysis with Python [Beginner] - https://www.youtube.com/watch?v=r-uOLxNrNk8

### 📚 Courses

**Free**
1. Harvard CS50's Introduction to Programming with Python 🌟 [Free][Beginner-Intermediate] - Free via Harvard's OpenCourseWare. Paid certificate options are on edX - https://cs50.harvard.edu/python
2. Kaggle Learn: Python [Free][Beginner] - https://www.kaggle.com/learn/python
3. Udacity Intro to Data Analysis 🌟 [Free][Intermediate] - https://www.udacity.com/course/intro-to-data-analysis--ud170
4. StrataScratch Comprehensive Python [Free][Beginner] - https://www.stratascratch.com/learn/comprehensive-python
5. Kaggle Learn: Python [Free][Beginner] - https://www.kaggle.com/learn/python6
6. Kaggle Learn: Data Cleaning [Free] - A short micro-course on cleaning messy data: missing values, scaling, parsing dates and fixing inconsistent entries - https://www.kaggle.com/learn/data-cleaning
7. Kaggle Learn: Data Visualization [Free] - A short micro-course on charts in Python with Seaborn - https://www.kaggle.com/learn/data-visualization

**Paid**
1. Maven Analytics Python Foundations for Data Analysis 🌟 [Paid][Beginner] - https://mavenanalytics.io/course/python-foundations-for-data-analysis
2. Maven Analytics Data Analysis with Python: NumPy & Pandas [Paid][Intermediate] - https://mavenanalytics.io/course/data-analysis-with-python-pandas

### ⏰ Practice For Technical Interviews
1. HackerRank Python - https://www.hackerrank.com/domains/python

### Books 📕
1. Wes McKinney's Python for Data Analysis [Intermediate] - The pandas creator's own book, updated for Python 3.10 and pandas 1.4. Also, free to read online on the author's website. Best as a reference once you know the basics - https://www.oreilly.com/library/view/python-for-data/9781098104023/

***

# 🤖 Using AI as a Data Analyst

AI tools can now write SQL, Excel formulas and Python for you. That makes learning the fundamentals more important, not less, because you need to be able to tell when the output is wrong.

- Learn SQL first. Then, use AI as a tutor and a second pair of eyes, and always read and run the SQL or code it gives you.
- Don't paste confidential company data or personal information into a public AI tool.
- Google's Data Analytics certificate now includes modules on using AI for cleaning data, formulas and visualizations.

***

# How to Create a Portfolio on GitHub

Looking to showcase your coding projects and skills to potential employers or clients? Creating a portfolio on GitHub is a great way to do so.

Check out this guide on how to create a portfolio on GitHub: https://github.com/katiehuangx/How-to-Create-a-GitHub-Portfolio/blob/main/README.md

You can also refer to my [portfolio](https://github.com/katiehuangx/Portfolio-Guide/blob/main/README.md) for inspiration on structure and content.

Once you have a project, practise explaining it. Here are datasets to build on.

### 📊 Practice Datasets

**Malaysia**
1. data.gov.my [Free] - Malaysia's open data portal, with datasets from federal and state agencies. Download them or connect through an API - https://data.gov.my/data-catalogue
2. OpenDOSM [Free] - The Department of Statistics Malaysia's open data on population, prices, labour and GDP. CSV and Parquet downloads, free to reuse under a Creative Commons licence - https://open.dosm.gov.my/data-catalogue
3. Public transport ridership [Free] - Daily ridership data for public transport services across Malaysia. Good raw material for a dashboard - https://data.gov.my/data-catalogue/ridership_headline
4. Bank Negara Malaysia rates and statistics [Free] - Interest rates and other central bank statistics. Download as CSV or use the API. Credit "Source: Bank Negara Malaysia" if you publish your work - https://apikijangportal.bnm.gov.my/ (Also: BNM open data portal, with dashboards and datasets for FX, money market and bonds: https://data.bnm.gov.my)
5. MoH COVID-19 data [Free] - The Ministry of Health's official COVID-19 data on GitHub, including cases, hospital admissions and vaccinations as CSV files. It's historical, so best for practising time series and data cleaning - https://github.com/MoH-Malaysia/covid19-public

**Global**
1. World Bank Open Data [Free] - Economic, health and other indicators for Malaysia and every other country. Download as Excel or CSV from any data page - https://data.worldbank.org/country/malaysia
2. Kaggle Datasets [Free] - A huge library of public datasets. You can browse without an account, but you need a free account to download - https://www.kaggle.com/datasets
3. Google Dataset Search [Free] - A search engine for datasets, wherever they're hosted. Use it when you have a topic but no data - https://datasetsearch.research.google.com/
4. Maven Analytics Data Playground [Free] - Free sample datasets picked by Maven instructors, from flight delays to movie ratings. Good raw material for a portfolio project - https://mavenanalytics.io/data-playground

***

If you find this guide helpful, give me a 🌟!
_(simply click on the Star button on the top right of this page)_
