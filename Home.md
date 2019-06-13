Usage:

Generate data

`x = linspace(0,10,50);`
`y = exp(x);`

Plot data

`plot(x,y)`

Get the handle to the figure axis

`ax = gca;`
`set(ax,'yscale','log')`

![Unformatted](https://github.com/erickmartinez/matlab_tickloglocator/blob/master/without_formatting.png?raw=true)

Format the y axis with ticks separated every two decades:

`TickLogLocator(ax.YAxis,2);`


![Unformatted](https://github.com/erickmartinez/matlab_tickloglocator/blob/master/with_formatting.png?raw=true)
