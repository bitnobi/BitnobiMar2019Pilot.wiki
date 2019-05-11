Bitnobi has a basic reporting package to let you visualize the data resulting from running a workflow. You can add one or more chart elements to the report, resize them and position them on the page.

Here are the elements available in the Reports editor:

| Element Type | Comments |
|----|----|
| Group | allows grouping charts, with data filtered by simple where clauses on columns. Group membership indicated by background colour. |
| [Scatter Plot Chart](#scatter-plot-chart) | displays a set of circles with one variable assigned to X, another to Y and a third to control circle size  |
| [Line Focus Chart](#line-focus-chart) | traditional x-y plot |
| [Donut Chart](#donut-chart) | displays % of total for each category |
| [Discrete Bar Chart](#discrete-bar-chart) | presents grouped data with rectangular bars with heights proportional to the values that they represent.|
| [Map Chart](#map-chart) | uses Google Maps to display either heatmap or markers |
| [Range Picker](#range-picker) | provides a slider so that user can filter data interactively |
| [Text Box](#text-box) | lets the user add text descriptions, HTML links and images to the report |

***

### Scatter Plot Chart <a name="scatter-plot-chart"></a>

[[images/scatter plot - movie industry.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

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

Here is a copy of the data used to create the above example: [[music_industry_time_series.csv]].  
Here are the parameters used to define the chart:

| input variable | column name |
|----|----|
|Key Group | media |
|Data Series: X | year |
|X column type | date |
|Data Series: Y | market share |
|Metric  |  average |

***

### Donut Chart

[[images/donut chart - movies by genre.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| input variable | column name |
|----|----|
|Data Series: | Genre |

***

### Discrete Bar Chart

[[images/discrete bar chart - movie box office receipts by genre.png]]

Here is a copy of the data used to create the above example: [[movies_data.csv]].  
Here are the parameters used to define the chart:

| input variable | column name |
|----|----|
| Data Series: X | Genre |
| Data Series: Y | Box Office (millions) |
| Metric | sum |

***

### Map Chart

[[images/map chart - mlocation data.png]]

Here is a copy of the data used to create the above example: [[mlocation1.json]].  
Here are the parameters used to define the chart:

| input variable | column name |
|----|----|
| Type: | heatmap |
| Lattitude: | lattitude |
| Longitude: | longitude |
| Data: | deviceName |

***

### Range Picker

[[images/Range Picker - music industry data.png]]

In this example, we use the Range Picker to control the Year range for music industry data displayed in a Line Focus Chart. Here is a copy of the data used to create the above example: [[music_industry_time_series.csv]].  
Here are the parameters used to define the chart:

| input variable | column name |
|----|----|
| Range Source: | Year |
| Range Type: | date |

### Text Box

[[images/text box example.png]]

This lets the user add text descriptions, HTML links and images to the report.
The text can be rendered with a number of pre-defined types and formats.

