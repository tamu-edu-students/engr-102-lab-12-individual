# ENGR 102 Lab Topic 12 (individual)

## Activities
There are two deliverables for this individual assignment. Please submit the following files to **Canvas**. Check out the [Frequently Asked Questions](#frequently-asked-questions) below. **Please include the individual header in your ~.py file.** This week's team and individual assignments are meant to familiarize you with two of the most commonly used engineering packages in Python: `numpy` and `matplotlib`. This individual assignment is meant to follow on to the team lab work. **It is best to complete the team lab first.**

1. [Pretty Plot](#pretty-plot)
2. [Plotting Data](#plotting-data)

## Pretty Plot
Create a program named `pretty_plot.py` that repeatedly multiplies a matrix by a point and plots the results.

Start with a 2D point, $(x,y)$. This point can be represented as a vector: $`v= \begin{bmatrix} x \\ y \end{bmatrix}`$. There is also defined a 2x2 matrix, $`M= \begin{bmatrix} a & b \\ c & d \end{bmatrix}`$. Computing the matrix product of $M$ with $v$ will give a new point $v'$: $v'=Mv$. Then, (matrix) multiply the matrix $M$ by the new point $v'$, to get another point, i.e. $v"=Mv'$. This can go on indefinitely, creating a long sequence of points.

Your program should use `numpy` to create a matrix and a point. Begin with the point $(0,1)$ and the matrix: $`\begin{bmatrix} 1.02 & 0.095 \\ -0.095 & 1.02 \end{bmatrix}`$. Then, (matrix) multiply the matrix by the point to get a new point. Repeat for a total of 250 times. Have your program plot the data points using `matplotlib`. Be sure to label the x and y axes, and include a title. Your title should give a brief description of the shape that the points "trace" out.

**Note:** the purpose of this activity is to get practice with `numpy`, so you should use `numpy` for your operations, even if you find it easier to perform this computation a different way. 


## Plotting Data
This program will be a follow-on to the [Lab Topic 11 individual activity Weather data](https://github.com/tamu-edu-students/engr-102-lab-11-individual#weather-data). In that assignment, you read in weather data from the file `WeatherDataCLL.csv` which is also [posted with this assignment](WeatherDataCLL.csv).

Write a program named `plotting_data.py` to (again) read in weather data from the same file and plot the data in a set of graphs described below. You may re-use code from the previous assignment for reading in data from a file. Using `matplotlib`, create the following 4 graphs (on separate windows).

See the example plots below. Your plots do **NOT** have to look exactly the same, but they **must** include a title, axis labels, and a legend (where appropriate). You should also learn how to control the width, color, and shape of your lines and plotted points, as well as ensure your scales/ranges are set appropriately to display all of the data nicely, however these are highly subjective and you will not be graded on them. Include all four (4) plots in your program.

1. Create a **line graph** that shows both the average wet bulb temperature and average pressure plotted over the period of time. Both lines should be plotted on the same graph, with date on the x-axis, and different y axes for the two different measurements.
   - *Do not spend time dealing with "date data type." Just consider the dates in the data to be strings, or, you may simply consider the days as integers for plotting.*
   - ![plot of average wet bulb temperature and average pressure](lab_12i_plot1.png)
2. Create a **histogram** of the average wind speed. The x axis should cover a reasonable range of average wind speeds, and the y axis should show the number of days that had an average wind speed in the specific range.
   - ![histogram of average wind speed](lab_12i_plot2.png)
3. Create a **scatterplot** indicating the relationship (or lack thereof) between average relative humidity and average dew point (one on each axis).
   - ![plot of average relative humidity and dew point](lab_12i_plot3.png)
4. Create a **bar chart**, with one bar per calendar month (each month from all 10 years), showing the mean average temperature for each month, along with lines indicating the highest high temperature, the lowest low temperature, and the mean total precipitation from that month.
   - Note: You may want to create new lists of data, and you may also find it useful to use the `max`/`min`/`sum` functions on lists.
   - This is a great problem to practice using dictionaries!
   - ![plot of temperature and precipitation by month](lab_12i_plot4.png)


## Frequently Asked Questions
1. **Activity 1 when I multiply the matrix by the point, I get an error (something like not aligned). What do?** Matrix multiplication is a bit different from regular multiplication. The order matters and you need to use the `@` symbol instead of `*`. Also make sure your matrices are the right shape/size.

2. **Activity 2 should I put all of the plots into one using `subplot()`?** *No*, please make separate plots for each one. You can use `plt.show()` at the end of one plot to get the next one to plot on a new figure.

3. **Activity 2 my x axis is a black blob! How do I fix it?** You're probably plotting a (date) string for your x values and Matplotlib doesn't plot strings very well. You don't have to provide x values in your `plt.plot()` command, so just leave it out.

4. **Activity 2 how do I plot on two different y axes?** You can use Matplotlib's `twinx()` method to plot on 2 different y axes that share the same x axis. [This page is a great example](https://matplotlib.org/stable/gallery/axes_grid1/parasite_simple.html#sphx-glr-gallery-axes-grid1-parasite-simple-py) of how to do it. [This is another good example](https://matplotlib.org/stable/gallery/subplots_axes_and_figures/two_scales.html#sphx-glr-gallery-subplots-axes-and-figures-two-scales-py).

5. **Activity 2 how do I make a histogram with a specified range between values? My graph has too many/few bars.** Histograms usually have a fixed width in their ranges (all bins have the same width). In Matplotlib, you can use the `plt.hist()` function (for a histogram) where the first argument is your data (a list of values) and the second is the number of bins (an integer). Something like this:<br><br>
`plt.hist(data, bins)`<br><br>
In the `hist()` function, bins can be either an integer (Matplotlib will create that many bins for you) or a list of numbers that define the left and right bounds of your ranges. If you want to create a specific start and end range on your bins, an easy way to do that is to use NumPy's `np.linspace()` function like this:<br><br>
`bins = np.linspace(start, end, number_of_bins + 1)`<br><br>
The plot above uses 30 bins.

Have a question you don't see here? Email your instructor!

Based upon Dr. Keyser’s Original<br>
Revised Summer 2026 SNR
