


Here are the elements available in the Reports editor:

| Element Type | Inputs | Comments |
|----|----|----|
| Group | Add filter | allows grouping charts, with data filtered by simple where clauses on columns. Group membership indicated by background colour. |
| Scatter Plot Chart | Key Group, X column and type (date or number), Y column (number), radius (number)| displays a set of circles with one variable assigned to X, another to Y and a third to control circle size  |
| Donut Chart | Data Series | displays % of total as for each category |
| Discrete Bar Chart | Data Series: X, Data Series: Y, Metric | presents grouped data with rectangular bars with heights proportional to the values that they represent.|
| Map Chart | Type, Lattitude, Longitude, Data | uses Google Maps to display either heatmap or markers |
| Range Picker | Range Source, Range Type | provides a slider so that user can filter data interactively |
| Text Box | enter text into textbox, edit title | lets the user add text descriptions, HTML links and images to the report |

***

### Scatter Plot

[[images/scatter plot - movie industry.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]]

| input variable | column name |
|----|----|
|Key Group (colour) | genre |
|Data Series: X | rating |
|X column type | numeric |
|Data Series: Y | production budget |
|Size | Box Office |

***

### Line Focus Chart

[[images/line focus chart - music industry data.png]]

Here is a copy of the data used to create the above example: [[music_industry_time_series.csv]]

| input variable | column name |
|----|----|
|Key Group | media |
|Data Series: X | year |
|X column type | date |
|Data Series: Y | market share |
|Metric  |  average |

***
