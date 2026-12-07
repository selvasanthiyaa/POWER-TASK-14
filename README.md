Automobile Analytics Dashboard – Power BI
1. Project Title
Automobile Analytics Dashboard using Power BI

2. Project Overview
This project uses the Automobile dataset to explore vehicle specifications, fuel types, vehicle makes, and automobile prices. The report presents summary KPIs, a vehicle scatter chart, a make-wise price comparison, a fuel-type distribution chart, and a matrix comparing body styles and drive wheels. A separate tooltip page provides additional vehicle details when viewing the scatter chart.

3. Objective
Prepare automobile data for analysis.
Summarize important vehicle and price metrics.
Compare vehicle prices across manufacturers.
Explore fuel-type distribution.
Compare body styles and drive-wheel categories.
Use a scatter chart to examine the relationship between horsepower and price.
Provide vehicle-level details through a report-page tooltip.
4. Tools Used
Microsoft Power BI Desktop
Power Query Editor
Power BI Data Model
Power BI Report View
5. Dataset and Main Table
Source dataset: Automobile_data.csv
Power BI table/query: Automobile_Clean

The dataset contains automobile information such as make, body style, drive wheels, fuel type, engine specifications, horsepower, mileage, and price.

6. Data Preparation Operations
The automobile dataset was imported into Power BI and prepared in Power Query.

6.1 Imported CSV Data
Imported Automobile_data.csv using the Text/CSV data source.

6.2 Promoted Headers
Used the first row as column headers.

6.3 Replaced Missing-Value Markers
Replaced ? values with nulls so missing values could be handled appropriately.

6.4 Imputed Selected Numeric Columns
Filled missing values in the following columns using their median values:

normalized-losses
bore
stroke
horsepower
peak-rpm
6.5 Filled Missing Door Values
Replaced the two missing num-of-doors values with four.

6.6 Kept Missing Price Values
Left the four missing price values as null rather than estimating prices.

6.7 Set Data Types
Changed the required columns to suitable data types so numeric fields remained numeric and categorical fields remained text.

6.8 Created Vehicle ID
Added an index column named Vehicle ID, starting from 1, to identify individual vehicle records and support the scatter chart.

7. Report Visualizations and Operations
7.1 Created Dashboard Heading
Added a text box with the title AUTOMOBILE ANALYTICS DASHBOARD.

7.2 Created KPI Cards
Created four card visuals using measures from Automobile_Clean:

Average Price
Average Horsepower
Average Engine Size
Average Highway MPG
These cards provide a quick summary of price, engine power, engine size, and fuel efficiency.

7.3 Created Scatter Chart
Created a scatter chart using:

Category: Vehicle ID
Legend/Series: make
X-axis: horsepower
Y-axis: price
The scatter chart is used to examine the relationship between horsepower and price across vehicle makes. Vehicle ID distinguishes individual records.

7.4 Created Body Style and Drive Wheels Matrix
Created a matrix visual with:

Rows: body-style
Columns: drive-wheels
Values:
Average Price
Average Horsepower
Average Engine Size
Average Highway MPG
Total Vehicles
This matrix compares vehicle characteristics across body styles and drive-wheel types.

7.5 Added Make Slicer
Added a slicer using make to filter the report by automobile manufacturer.

7.6 Added Body Style Slicer
Added a slicer using body-style to filter the report by vehicle body category.

7.7 Added Drive Wheels Slicer
Added a slicer using drive-wheels to filter vehicles by drive-wheel configuration.

7.8 Added Fuel Type Slicer
Added a slicer using fuel-type to filter the report by fuel category.

7.9 Created Average Price by Make Bar Chart
Created a clustered bar chart with:

Category: make
Value: Avg Price
Sorted the chart by average price in descending order to compare manufacturers.

7.10 Created Fuel Type Distribution Donut Chart
Created a donut chart with:

Category: fuel-type
Value: Total Vehicles
This chart shows the distribution of vehicles across fuel types.

7.11 Created Vehicle Tooltip Page
Created a report page named Vehicle Tooltip and configured it as a tooltip page.

Added a table containing vehicle details, including:

Make
Body Style
Drive Wheels
Fuel Type
Aspiration
Engine Type
Number of Cylinders
Engine Size
Horsepower
Peak RPM
Bore
Stroke
Compression Ratio
Curb Weight
Length
Width
Height
Wheel Base
City MPG
Highway MPG
Price
7.12 Assigned Tooltip to Scatter Chart
Assigned the Vehicle Tooltip report page to the scatter chart so that vehicle details can be displayed when hovering over a data point.

7.13 Configured Report Page and Theme
The main report page is named Page 1 and uses the Fit to Page display option. The report uses the Fluent 2 base theme and a dark custom theme.

8. Slicers and Interactivity
The report includes slicers for:

Make
Body Style
Drive Wheels
Fuel Type
These slicers allow the user to filter the charts and matrix by selected vehicle categories. The report also supports visual filtering and interactions.

9. Power BI Concepts Practiced
Importing CSV data
Data cleaning in Power Query
Replacing missing-value markers
Median imputation
Handling missing categorical values
Setting data types
Adding an index column
Creating measures and KPI cards
Creating scatter charts
Creating a matrix
Creating clustered bar charts
Creating donut charts
Adding slicers
Creating and assigning a report-page tooltip
Formatting a report page and applying a theme
12. ScreenShot
Screenshot 2026-12-03 152950
11. Conclusion
The Automobile Analytics Dashboard presents automobile data through KPI cards, a scatter chart, a make-wise average price chart, a fuel-type donut chart, and a body-style/drive-wheel matrix. Interactive slicers allow users to explore the data by make, body style, drive wheels, and fuel type. The Vehicle Tooltip page provides detailed vehicle information when hovering over a scatter-chart point.

The project demonstrates how Power BI can be used to prepare automobile data and convert it into an interactive analytical report.

Note
The README combines report visuals and fields found in the supplied PBIX with the data-cleaning steps previously specified for this Automobile dataset task. In the saved scatter chart, the visible field assignments include Vehicle ID, make, horsepower, and price. If engine-size is intended as the bubble Size field, verify that it is assigned in the scatter chart before submitting.

About
No description, website, or topics provided.
Resources
Readme
Activity
Stars
0 stars
Watchers
0 watching
Forks
0 forks
Report repository
