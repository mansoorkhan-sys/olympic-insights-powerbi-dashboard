# olympic-insights-powerbi-dashboard
Interactive 6-page Power BI dashboard analyzing historical Olympic Games data for the IOC across medals, countries, athletes, sports, hosts, and demographics.
# 🏅 Olympic Insights Using Data Analytics (Power BI)

## 📌 Problem Statement
The International Olympic Committee (IOC) requires advanced analytical insights into athlete performance, country-wise medal trends, and sport-specific dominance across historical Olympic Games. This 6-page interactive Power BI navigational dashboard tracks historical achievements, evaluates performance KPIs, and uncovers demographic and host-nation trends to support strategic planning and athlete development.

---

## 🛠️ Tools & Technical Skills Used
* **BI & Visualization:** Microsoft Power BI Desktop (Multi-page Navigation, Bookmarks, Matrix Heatmaps, Dynamic Filters)
* **Data Transformation:** Power Query (Data Cleaning, Merging, Standardization)
* **Data Modeling:** Relational Star Schema (`o_athlete_bio`, `o_result`, `o_athlete_event_result`, `o_medal`, `o_country`, `o_game`, `calender`)
* **Calculations:** Custom DAX Measures & Calculated Columns (Medal Efficiency, Age at Event, Host vs. Non-Host Comparisons, Time-Series Trends)

---

## 🗂️ Data Model
![Data Model](screenshots/07_data_model.png)

---

📊 Dashboard Pages & KPIs

 1. Global Medal Overview
Tracks overall Olympic scale and historical expansion across all Games.
* **Key Metrics:** Total Medals Awarded, Total Countries Participated, Top 10 Countries by Total Medals, Medal Trends Over the Years, Year-wise Total Events Held.

![Global Medal Overview](screenshots/01_global_medal_overview.png)

 2. Country Insights
Evaluates national performance efficiency and specialization by sport.
* **Key Metrics:** Total Athletes Represented, Total Medals Won, Medal Efficiency (Medals per 100 Athletes), Gold/Silver/Bronze Distribution, Year-wise Medal Count, Best Performing Sports by Country.

![Country Insights](screenshots/02_country_insights.png)

3. Athlete Spotlight
Highlights individual excellence, career longevity, and medalist demographics.
* **Key Metrics:** Total Athletes, Top 10 Athletes by Total Medals, Medal-Winning Athletes vs. Total Athletes, Most Participated Athletes (Olympic Appearances), Athlete Age Distribution at Medal Wins, Gender Distribution of Medal Winners.

![Athlete Spotlight](screenshots/03_athlete_spotlight.png)

 4. Sport & Event Analysis
Examines how the Olympic program has grown and which nations dominate specific disciplines.
* **Key Metrics:** Total Sports & Events, Events Added per Year, Top Sports by Medals Awarded, Country Dominance in Sports, Sport-wise Athlete Participation, Sport-wise Medal Trends Over Time.

![Sport and Event Analysis](screenshots/04_sport_event_analysis.png),(screenshots/041_sport_event_analysis.png)

 5. Host Country Analysis
Measures the "home-field advantage" and operational scale of hosting the Games.
* **Key Metrics:** Total Olympics Hosted per Country, Medal Count as Host vs. Non-Host, Host Country Medal Trend, Events Conducted in Host Olympics.

![Host Country Analysis](screenshots/05_host_country_analysis.png)

 6. Gender & Demographics
Tracks inclusion, representation, and age evolution across Olympic history.
* **Key Metrics:** Male vs. Female Athlete Count Over Years, Gender-wise Medal Distribution, Youngest & Oldest Medal Winners, Average Age of Participants by Year, Participation by Age Group.

[Gender and Demographics](screenshots/06_gender_demographics.png)

---

## 💡 Key Analytical Insights
* Host-Nation Advantage: In early years it showes that host-nation have advantages gradually it decrease throught the year.
* Gender Parity Progress: Male is usually dominant as they are more in numbers
* Sport Dominance: USA has dominant hand in the athletes section with 2975 medals
* Peak Performance Age: It is shown as age group 23-27 showed peak performance with 17628 medals

---

## 🚀 How to View This Project
1. Download `Olympic_Insights_Dashboard.zip` from this repository.
2. Open the file using **Microsoft Power BI Desktop**.
3. Use the navigation buttons on the home page to explore all six analytical views and interact with country, year, and sport slicers.

---

## 👤 Author
**Mansoor Khan**  
Data Analytics & HR Analytics Enthusiast
