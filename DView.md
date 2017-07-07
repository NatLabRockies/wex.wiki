DView: the future ResultsViewer replacement
For many years, OpenStudio has included ResultsViewer to visualize timeseries data.  The plan for the next OpenStudio release (2.3.0) is to replace ResultsViewer with a visualization tool called DView, which was originally developed for viewing Residential Building and Solar data.   DView brings additional capabilities that ResultsViewer does not have, including IP unit conversion, CSV data export, image export, EPW weather file visualization, two synchronized views, stacked timeseries, average profiles, overview statistics, histograms, cumulative density plots, duration curves, and scatter plots.  

DView can load EnergyPlus .sql files just like ResultsViewer.  Please download DView via the links below, try it out, and send any feedback you may have.
<Link to DView installer for Windows>
<Link to DView installer for Mac>
<Link to DView installer for Linux>

The Hourly, Daily, and Monthly graphs allow you to turn variables on or off with a single click, and to zoom and pan very easily. DView has the ability to display simultaneous line and stacked areas as demonstrated in the Hourly graph below.
[[https://user-images.githubusercontent.com/4974134/27975245-a2cb2c64-631e-11e7-8beb-4ce6cd4fd689.png
Hourly graph]]
![test](https://user-images.githubusercontent.com/4974134/27975243-a2b50830-631e-11e7-9719-c261b50a6e01.png)
Daily and Monthly time series graphs are automatically created by averaging or summing the hourly data:

******************************
Hourly graph
******************************
Daily graph	 
******************************
Monthly graph
If the underlying data is sub-hourly, an additional Time Series graph displays the raw data and the Hourly graph becomes the result of averaging or summing. If the underlying data is multi-hourly (for example, a 3-hour timestep), a Time Series graph displays the raw data, there is no Hourly graph, and the Monthly graph is the result of averaging or summing the time series data
The Heat Map graph displays a whole year of data at once, with the day of the year on the x-axis and time of day on the y-axis, so that each time step corresponds to a small rectangle. That rectangle gets assigned a color based on the value in that time step. Using this format, it is possible to identify both diurnal and seasonal patterns. The example below shows the direct normal solar radiation in Boulder, Colorado from the TMY2 data set. The image shows that the days are longer in the summer than in the winter, the most intense direct radiation values tend to occur in the spring and fall, and summer afternoons tend to be cloudy:
******************************
Heat map graph

The Profile graph illustrates average daily profiles for each month of the year (with the ability to also show an annual average daily profile). The graph below demonstrates daily profiles for electric cooling and gas heating in a building:
******************************
Profile graph

The Statistics table shows annual or monthly statistical values (e.g., mean, minimum, maximum, sum) for each variable in tabular format:
******************************
Statistics table

The PDF/CDF graph shows the Probability Distribution Function (PDF) and Cumulative Distribution Function (CDF) for the dataset. These functions are useful to illustrate the distribution and spread of values for a given variable:
******************************
PDF/CDF graph

The Duration curve orders the data from highest value to lowest value. By doing so, one can quickly identify, for example, the number of hours for which the variable is above or below a certain threshold:
******************************
Duration curve graph

The Scatter plot allows graphing one or more y-axis variable against an x-axis variable. For example, the below graph shows a scatter plot for space heating and space cooling in a building as a function of outdoor drybulb temperature. It can also be useful to compare measured data against simulated data (for which the "line of perfect agreement" can also be displayed).
******************************
Scatter plot
