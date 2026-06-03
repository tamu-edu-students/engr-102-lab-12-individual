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
A

## Frequently Asked Questions
1. **Activity 1 when I multiply the matrix by the point, I get an error (something like not aligned). What do?** Matrix multiplication is a bit different from regular multiplication. The order matters and you need to use the `@` symbol instead of `*`. Also make sure your matrices are the right shape/size.

2. **Activity 2 should I put all of the plots into one using `subplot()`?** *No*, please make separate plots for each one. You can use `plt.show()` at the end of one plot to get the next one to plot on a new figure.

3. **Activity 2 my x axis is a black blob! How do I fix it?** You're probably plotting a (date) string for your x values and Matplotlib doesn't plot strings very well. You don't have to provide x values in your `plt.plot()` command, so just leave it out.

4. **Activity 2 how do I plot on two different y axes?** You can use Matplotlib's `twinx()` method to plot on 2 different y axes that share the same x axis. [This page is a great example](https://matplotlib.org/stable/gallery/axes_grid1/parasite_simple.html#sphx-glr-gallery-axes-grid1-parasite-simple-py) of how to do it. [This is another good example](https://matplotlib.org/stable/gallery/subplots_axes_and_figures/two_scales.html#sphx-glr-gallery-subplots-axes-and-figures-two-scales-py).

5. **Activity 2 how do I make a histogram with a specified range between values? My graph has too many/few bars.** Histograms usually have a fixed width in their ranges (all bins have the same width). In Matplotlib, you can use the `plt.hist()` function (for a histogram) where the first argument is your data (a list of values) and the second is the number of bins (an integer). Something like this:<br>
`plt.hist(data, bins)`<br>
In the `hist()` function, bins can be either an integer (Matplotlib will create that many bins for you) or a list of numbers that define the left and right bounds of your ranges. If you want to create a specific start and end range on your bins, an easy way to do that is to use NumPy's `np.linspace()` function like this:<br>
`bins = np.linspace(start, end, number_of_bins + 1)`

Have a question you don't see here? Email your instructor!

Based upon Dr. Keyser’s Original<br>
Revised Summer 2026 SNR
