**DView** is used by [**OpenStudio**](https://www.openstudio.net), [**BEopt**](http://beopt.nrel.gov/), and [**SAM**](http://sam.nrel.gov) for visualizing time series simulation output. It is also available as a standalone application ([v1.2 for Windows](https://github.com/NREL/wex/releases/tag/v1.2.0) or [v1.0 for Windows/Mac](https://github.com/NREL/wex/releases/tag/v1.0.0)) for visual analysis of time-series data at any timestep (e.g., hourly or sub-hourly). DView opens CSV files and also recognizes several weather data file formats, including TMY2, TMY3, and EPW files. See the [DataFileTemplate.pdf](https://github.com/NREL/wex/files/8703758/DataFileTemplate.pdf) for more detail. DView can also load [EnergyPlus](https://energyplus.net/) .sql output files.

DView automatically displays data in a variety of graphical/tabular formats, and can be driven by a [command line interface](https://github.com/NREL/wex/wiki/Command-Line-Interface).

The **Hourly**, **Daily**, and **Monthly** graphs allow you to turn variables on or off with a single click, and to zoom and pan very easily. DView has the ability to display simultaneous line and stacked areas as demonstrated in the Hourly graph below.

![dualHourlyGraph](https://user-images.githubusercontent.com/4974134/27975245-a2cb2c64-631e-11e7-8beb-4ce6cd4fd689.png)Hourly graph

**Daily** and **Monthly** time series graphs are automatically created by averaging or summing the hourly data:
![hourlyGraph](https://user-images.githubusercontent.com/4974134/27975250-a2f08324-631e-11e7-9f4a-e63b34091e46.png)
Hourly graph

![dailyGraph](https://user-images.githubusercontent.com/4974134/27975240-a2af7406-631e-11e7-97f3-b604acf76118.png)
Daily graph	 

![monthlyGraph](https://user-images.githubusercontent.com/4974134/27975243-a2b50830-631e-11e7-9719-c261b50a6e01.png)
Monthly graph

If the underlying data is sub-hourly, an additional **Time Series** graph displays the raw data and the Hourly graph becomes the result of averaging or summing. If the underlying data is multi-hourly (for example, a 3-hour timestep), a **Time Series** graph displays the raw data, there is no Hourly graph, and the Monthly graph is the result of averaging or summing the time series data

The **Heat Map** graph displays a whole year of data at once, with the day of the year on the x-axis and time of day on the y-axis, so that each time step corresponds to a small rectangle. That rectangle gets assigned a color based on the value in that time step. Using this format, it is possible to identify both diurnal and seasonal patterns. The example below shows the direct normal solar radiation in Boulder, Colorado from the TMY2 data set. The image shows that the days are longer in the summer than in the winter, the most intense direct radiation values tend to occur in the spring and fall, and summer afternoons tend to be cloudy:
![heatMap](https://user-images.githubusercontent.com/4974134/27975248-a2d428f0-631e-11e7-99a8-ecb338352df0.png)Heat map graph

The **Profile** graph illustrates average daily profiles for each month of the year (with the ability to also show an annual average daily profile). The graph below demonstrates daily profiles for electric cooling and gas heating in a building:
![profileGraph](https://user-images.githubusercontent.com/4974134/27975242-a2afe68e-631e-11e7-8396-0856f1935803.png)Profile graph

The **Statistics** table shows annual or monthly statistical values (e.g., mean, minimum, maximum, sum) for each variable in tabular format:
![statistics](https://user-images.githubusercontent.com/4974134/27975244-a2c8e792-631e-11e7-8153-71a0107235cd.png)Statistics table

The **PDF/CDF** graph shows the Probability Distribution Function (PDF) and Cumulative Distribution Function (CDF) for the dataset. These functions are useful to illustrate the distribution and spread of values for a given variable:
![pdfCdf](https://user-images.githubusercontent.com/4974134/27975241-a2afdbb2-631e-11e7-9d95-cd43f4b94add.png)PDF/CDF graph

The **Duration** curve orders the data from highest value to lowest value. By doing so, one can quickly identify, for example, the number of hours for which the variable is above or below a certain threshold:
![durationCurve](https://user-images.githubusercontent.com/4974134/27975247-a2d01fda-631e-11e7-9828-15de420ffe88.png)Duration curve graph

The **Scatter** plot allows graphing one or more y-axis variable against an x-axis variable. For example, the below graph shows a scatter plot for space heating and space cooling in a building as a function of outdoor drybulb temperature. It can also be useful to compare measured data against simulated data (for which the "line of perfect agreement" can also be displayed).
![scatterPlot](https://user-images.githubusercontent.com/4974134/27975246-a2cc82bc-631e-11e7-9a54-397df3f12812.png)Scatter plot
