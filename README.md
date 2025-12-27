

> 🌦️ **Weather Data Analysis–Exploratory Data Analysis (EDA)**



Understanding weather is not just about numbers — it’s about patterns, relationships, and real-world impact.  

This project performs an \*\*exploratory data analysis (EDA)\*\* on a weather dataset to uncover how different atmospheric variables interact with each other and how they influence daily weather conditions.



The goal of this analysis is to think like a data analyst as a part of my learning process: ask meaningful questions, expand knowledge on visualisations, and extract insights that align with real-world weather behavior.







> **Project Objectives**



\- Explore temperature trends over time

\- Understand how temperature relates to moisture indicators like dew point and humidity

\- Analyze how humidity affects visibility (fog and haze conditions)

\- Compare temperature variations across different weather conditions

\- Summarize overall relationships using correlation analysis







> **Tools \& Libraries Used**



\- Python

\- Pandas – data handling and preprocessing  

\- Matplotlib – core visualizations  

\- Seaborn – correlation heatmap and temp vs dew point scatterplot   





> **Dataset Overview**



The dataset contains the following key features:



1> Date/Time – timestamp of observation  

2> Temp\_C – air temperature in Celsius  

3> Dew Point Temp\_C – dew point temperature  

4> Rel Hum\_% – relative humidity  

5> Wind Speed\_km/h – wind speed  

6> Visibility\_km – visibility distance  

7> Press\_kPa – atmospheric pressure  

8> Weather– recorded weather condition  





> **Exploratory Analysis \& Visualizations**



1\)🤩 

Temperature Trend Over Time

A line plot is used to visualize how temperature changes over time.  

This helps identify \*\*seasonal patterns\*\* and provides context for all further analysis.



Insight: 

Temperature follows a clear seasonal cycle rather than random fluctuations.





2\)🤩

&nbsp;Temperature vs Dew Point

A scatter plot shows a \*\*strong positive relationship\*\* between temperature and dew point.



Insight: 

As temperature increases, the air can hold more moisture, leading to higher dew point values.





3\)🤩

Temperature vs Relative Humidity

This scatter plot reveals an \*\*inverse relationship\*\*.



Insight:

Relative humidity decreases as temperature rises because warmer air has a greater moisture-holding capacity.





4\)🤩

Relative Humidity vs Visibility

This visualization explains real-world phenomena like fog and haze.



Insight:  

High humidity is strongly associated with reduced visibility due to moisture in the air.





5\)🤩

Temperature by Weather Condition

Weather conditions were grouped into the most frequent categories, and a box/bar-based comparison was used to analyze temperature distribution.



Insight:  

Clear and mainly clear conditions tend to be warmer, while rainy and snowy conditions are cooler and more stable.





6\)🤩

Correlation Heatmap

A heatmap summarizes relationships between all numeric variables.



Key Observations:

\- Strong positive correlation between temperature and dew point

\- Strong negative correlation between humidity and visibility

\- Most other variables show weak or moderate correlations, which is expected in weather data





> **Why These Visualizations Were Chosen**



Each visualization was selected based on the type of data and the insight it provides.



Line Plot – Temperature over Time

A line plot was used because temperature is recorded across time.

This visualization clearly highlights trends, seasonal patterns, and overall temperature behavior, providing a strong foundation for the analysis.



**Scatter Plot** – Temperature vs Dew Point

Since both variables are numerical, a scatter plot was chosen to examine their relationship.

This plot effectively reveals the strong positive correlation between temperature and dew point, reflecting how warmer air can hold more moisture.



**Scatter Plot** – Temperature vs Relative Humidity  

A scatter plot was used to show how relative humidity changes with temperature.

This visualization makes the inverse relationship easy to observe without hiding variability through aggregation.



**Scatter Plot** – Relative Humidity vs Visibility

This scatter plot helps explain how increasing moisture in the air impacts visibility.

It visually demonstrates why fog and haze are more common at higher humidity levels.



**Bar Plot** – Average Temperature by Weather Condition 

A bar plot was selected to compare average temperatures across different weather categories.

This provides a clear and readable summary, making it suitable for beginner-level analysis while still conveying meaningful differences.



**Correlation Heatmap**  

Used to summarize relationships between all numeric variables in a single view.



**> Key Takeaways**



\- Weather variables are highly interconnected, especially temperature and moisture-related features

\- Relative humidity is temperature-dependent and should not be interpreted in isolation

\- Visibility is heavily influenced by moisture content in the air

\- Choosing the \*\*right visualization\*\* is just as important as the data itself



---



**> Project Structure**



2-project\_weatherdataanalysis/

│

├── Weather\_EDA.ipynb

├── weather\_data.csv

├── README.md



**🚀 Conclusion**

This project demonstrates a structured and beginner-friendly approach to exploratory data analysis.  

Rather than plotting everything, the focus was on meaningful questions, correct visualization choices, and clear interpretation.



**> Acknowledgements**



This project was completed as part of a learning process in data analytics.

While the analysis and interpretations are my own, I referred to various online resources, documentation, and tutorials to better understand concepts such as exploratory data analysis, data visualization, and weather-related variables.

These resources were used for guidance and learning purposes only, and the insights, visualizations, and structure of this project reflect my own understanding and implementation.





