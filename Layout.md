# Containers
Containers are a fundamental building block of Bootstrap that contain, pad, and align your content within a given device or viewport.
Type
There are three type of containers
•	Default; which sets a max-width at each responsive breakpoint
•	Fluid; which is width: 100% at all breakpoints
•	small, medium, large, xlarge, xxlarge; which is width: 100% until the specified breakpoint
Default
responsive, fixed-width container, meaning its max-width changes at each breakpoint.

Fluid
full width container, spanning the entire width of the viewport.

Responsive
Responsive containers allow you to specify a class that is 100% wide until the specified breakpoint is reached, after which we apply max-widths for each of the higher breakpoints. For example, .container-sm is 100% wide to start until the sm breakpoint is reached, where it will scale up with md, lg, xl, and xxl.

# Grid
Use our powerful mobile-first flexbox grid to build layouts of all shapes and sizes thanks to a twelve column system, six default responsive tiers, Sass variables and mixins, and dozens of predefined classes.

Row
Use the responsive width attribute to quickly set the number of columns that best render your content and layout. 

Gutters
used to control the horizontal and vertical gutter widths. The gutters between columns in our predefined grid can be removed with “0” value.

For horizontal & vertical gutters, the following is equitant to the code above…

Align
The content of the row can be aligned to three positions…
•	start
•	center
•	end

Justify
You can also justify the content to the following 6 positions…
•	start
•	center
•	end
•	around
•	between
•	evenly

Column Cell
Equal-width columns, fits as many columns as possible into row, placing the overflow on a new row. The width of the row is dependent on the size of its inner content.

Bootstrap’s grid system can adapt across all six default breakpoints, and any breakpoints you customize. The six default grid tiers are as follow:
•	Extra small (xs)
•	Small (sm)
•	Medium (md)
•	Large (lg)
•	Extra large (xl)
•	Extra extra large (xxl)
