AIM
To perform detailed data cleaning, exploratory data analysis (EDA), and geospatial visualization on the global COVID-19 dataset using Python. 
THEORY
This experiment is based on End-to-End Data Analysis and Predictive Modeling using a COVID-19 dataset. The main idea is to follow the complete data science process, which starts with data collection and cleaning, followed by exploratory analysis to identify important patterns such as growth in confirmed cases, and finally predictive modeling to estimate future outcomes.
By using Python libraries for data handling, visualization, and prediction, raw pandemic data can be converted into meaningful insights. This helps in identifying highly affected regions, understanding recovery trends, and forecasting future situations.
Global Choropleth Map
A choropleth map is used to represent COVID-19 cases across countries using color intensity.
Parameter Explanation


locations = "Country/Region" – Contains the names of countries used for mapping


locationmode = "country names" – Helps Plotly match country names with built-in world boundaries


color = "Confirmed" – Uses confirmed cases to control the color intensity


color_continuous_scale = "reds" – Applies a red color scale where darker red means more cases


range_color = [0, 10000000] – Fixes the color scale range for better comparison across countries


Another similar map is created for recovered cases using:


color = "Recovered"


color_continuous_scale = "greens"


This helps compare confirmed and recovered cases globally.

India Choropleth Map using Custom GeoJSON
For Indian states, Plotly’s default boundaries are not enough, so a custom GeoJSON file is used. This file contains the boundaries of Indian states and is loaded using urllib.request.urlopen() and json.load().
The dataset is filtered to include only rows where Country/Region = India, creating a separate India DataFrame.
State-Level Analysis


nunique() – Counts the number of different states


unique() – Displays all state names available in the dataset


Important Parameters in px.choropleth()


geojson = india_geojson – Provides state boundary shapes


featureidkey = "properties.NAME_1" – Matches state names inside GeoJSON


locations = "Province/State" – Uses state names from the dataset


color = "Confirmed" – Uses confirmed cases for color intensity


hover_name = "Province/State" – Shows state name while hovering


hover_data = {"Confirmed", "Recovered", "Active"} – Displays extra details in tooltip


color_continuous_scale = "Reds" – Uses red shades for visualization


title – Adds the map title


labels = {"Confirmed": "Confirmed Cases"} – Renames the color bar label



ONE-LINE EXPLANATIONS OF FUNCTIONS USED
Pandas Functions


pd.read_csv() – Loads a CSV file into a DataFrame


data.head() – Displays the first few rows of the dataset


data.drop() – Removes unwanted rows or columns


data.info() – Shows column names, data types, and null values


astype() – Converts a column into the required data type


max() – Finds the maximum value in a column


data[condition] – Filters rows based on a condition


value_counts() – Counts repeated values in a column


nunique() – Returns the number of unique values


unique() – Shows all distinct values


groupby() – Groups data for analysis


sum() – Adds values inside groups


reset_index() – Converts grouped index back into a normal column


sort_values() – Sorts data in ascending or descending order


fillna() – Replaces missing values


iloc[] – Accesses rows using index position


values[0] – Extracts the first value from a column


shape – Returns the number of rows and columns


copy() – Creates a separate copy of the DataFrame


Plotly Express Functions


px.choropleth() – Creates an interactive choropleth map


locations – Defines geographic locations for mapping


locationmode – Matches locations with map boundaries


geojson – Provides custom geographical boundaries


featureidkey – Connects dataset values with GeoJSON features


color – Decides color intensity based on values


color_continuous_scale – Sets the color gradient


range_color – Fixes the minimum and maximum color scale


hover_name – Displays the main hover label


hover_data – Shows extra details in the tooltip


fig.update_geos() – Adjusts map zoom and visibility


fig.update_layout() – Changes title, margins, and layout settings


fig.show() – Displays the final interactive map



CONCLUSION
In this experiment, Python was successfully used for handling large-scale COVID-19 data containing more than 300,000 rows. Through data cleaning and preprocessing, raw data was converted into a structured and useful format.
Geospatial visualization helped in understanding the global and India-wide spread of the pandemic. Feature engineering, such as calculating active cases, provided deeper insights beyond confirmed cases alone. The study concludes that while confirmed cases show the overall scale of the pandemic, active cases and recovery rates are more useful for understanding the present healthcare condition of a region. 
