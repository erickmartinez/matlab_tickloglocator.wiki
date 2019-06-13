Usage:

Generate data
`x = linspace(0,10,50);`
`y = exp(x);`

Plot data
`plot(x,y)`

Get the handle to the figure axis
`ax = gca;`
`set(ax,'yscale','log')`

Format the y axis with ticks separated every two decades:
`TickLogLocator(ax.YAxis,2);`


