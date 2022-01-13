# &lt;container&gt;
Containers are a fundamental building block of Bootstrap that contain, pad, and align your content within a given device or viewport.
## [type=""]
There are three type of containers
* Default; which sets a max-width at each responsive breakpoint
* Fluid; which is width: 100% at all breakpoints
* small, medium, large, xlarge, xxlarge; which is width: 100% until the specified breakpoint
### [type="default"]
responsive, fixed-width container, meaning its max-width changes at each breakpoint.
``` html
<container>
    <!-- Content here -->
</container>

<!-- or -->

<container type="default">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container">
    <!-- Content here -->
</div>
```

### [type="fluid"]
full width container, spanning the entire width of the viewport.
``` html
<container type="fluid">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container-fluid">
    <!-- Content here -->
</div>
```

### [type="small"]
Responsive containers allow you to specify a class that is 100% wide until the specified breakpoint is reached, after which we apply max-widths for each of the higher breakpoints. For example, `<container type="small">` is 100% wide to start until the sm breakpoint is reached, where it will scale up with md, lg, xl, and xxl.
|        |Extra small <576px|Small ≥576px|Medium ≥768px|Large ≥992px|X-Large ≥1200px|XX-Large ≥1400px|
|--------|------------------|------------|-------------|------------|---------------|----------------|
|default |100%              |540px       |720px        |960px       |1140px         |1320px          |
|small   |100%              |540px       |720px        |960px       |1140px         |1320px          |
|fluid   |100%              |100%        |100%         |100%        |100%           |100%            |

``` html
<container type="small">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container-sm">
    <!-- Content here -->
</div>
```

### [type="medium"]
Responsive containers allow you to specify a class that is 100% wide until the specified breakpoint is reached, after which we apply max-widths for each of the higher breakpoints. For example, `<container type="medium">` is 100% wide to start until the medium breakpoint is reached, where it will scale up with lg, xl, and xxl.
|        |Extra small <576px|Small ≥576px|Medium ≥768px|Large ≥992px|X-Large ≥1200px|XX-Large ≥1400px|
|--------|------------------|------------|-------------|------------|---------------|----------------|
|default |100%              |540px       |720px        |960px       |1140px         |1320px          |
|medium  |100%              |100%        |720px        |960px       |1140px         |1320px          |
|fluid   |100%              |100%        |100%         |100%        |100%           |100%            |

``` html
<container type="medium">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container-md">
    <!-- Content here -->
</div>
```

### [type="large"]
Responsive containers allow you to specify a class that is 100% wide until the specified breakpoint is reached, after which we apply max-widths for each of the higher breakpoints. For example, `<container type="large">` is 100% wide to start until the large breakpoint is reached, where it will scale up with xl, and xxl.
|        |Extra small <576px|Small ≥576px|Medium ≥768px|Large ≥992px|X-Large ≥1200px|XX-Large ≥1400px|
|--------|------------------|------------|-------------|------------|---------------|----------------|
|default |100%              |540px       |720px        |960px       |1140px         |1320px          |
|large   |100%              |100%        |100%         |960px       |1140px         |1320px          |
|fluid   |100%              |100%        |100%         |100%        |100%           |100%            |

``` html
<container type="small">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container-sm">
    <!-- Content here -->
</div>
```

### [type="x-large"]
Responsive containers allow you to specify a class that is 100% wide until the specified breakpoint is reached, after which we apply max-widths for each of the higher breakpoints. For example, `<container type="x-large">` is 100% wide to start until the large breakpoint is reached, where it will scale up with xxl.
|        |Extra small <576px|Small ≥576px|Medium ≥768px|Large ≥992px|X-Large ≥1200px|XX-Large ≥1400px|
|--------|------------------|------------|-------------|------------|---------------|----------------|
|default |100%              |540px       |720px        |960px       |1140px         |1320px          |
|x-large |100%              |100%        |100%         |100%        |1140px         |1320px          |
|fluid   |100%              |100%        |100%         |100%        |100%           |100%            |

``` html
<container type="x-large">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container-xl">
    <!-- Content here -->
</div>
```

### [type="xx-large"]
Responsive containers allow you to specify a class that is 100% wide until the specified breakpoint is reached, after which we apply max-widths for each of the higher breakpoints. For example, `<container type="xx-large">` is 100% wide till xxl breakpoint then 1320px.

|        |Extra small <576px|Small ≥576px|Medium ≥768px|Large ≥992px|X-Large ≥1200px|XX-Large ≥1400px|
|--------|------------------|------------|-------------|------------|---------------|----------------|
|default |100%              |540px       |720px        |960px       |1140px         |1320px          |
|xx-large|100%              |100%        |100%         |100%        |100%           |1320px          |
|fluid   |100%              |100%        |100%         |100%        |100%           |100%            |

``` html
<container type="xx-large">
    <!-- Content here -->
</container>
```
**Replaces:**
``` html
<div class="container-xxl">
    <!-- Content here -->
</div>
```

# &lt;row&gt;
Use our powerful mobile-first flexbox grid to build layouts of all shapes and sizes thanks to a twelve column system, six default responsive tiers, Sass variables and mixins, and dozens of predefined classes.

## [width="{1-6}"]
Use the responsive width attribute to quickly set the number of columns that best render your content and layout. 
``` html
<container>
<row width="2">
    <!-- Content here -->
</row>
</container>

<!—or use a responsive breakpoint -->

<container>
<row small-width="2">
    <!-- Content here -->
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
<div class="row row-cols-2">
    <!-- Content here -->
</div>
</div>

<!—or use a responsive breakpoint -->

<div class="container">
<div class="row row-cols-sm-2">
    <!-- Content here -->
</div>
</div>
```

## Gutters
used to control the horizontal and vertical gutter widths. The gutters between columns in our predefined grid can be removed with “0” value.
``` html
<container>
<row horizontal-gutters="2" vertical-gutters="2">
    <!-- Content here -->
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
<div class="row gx-2 gy-2">
    <!-- Content here -->
</div>
</div>
```
Short-hand for horizontal & vertical gutters, the following is equitant to the code above…
``` html
<container>
<row gutters="2">
    <!-- Content here -->
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
<div class="row g-2">
    <!-- Content here -->
</div>
</div>
```
## [align=""]
The content of the row can be aligned to three positions…
* start
* center
* end

``` html
<container>
<row align="start">
    <!-- Content here -->
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
  <div class="row align-items-start">
    <!-- Content here -->
  </div>
</div>
```


## Justify
You can also justify the content to the following 6 positions…
•	start
•	center
•	end
•	around
•	between
•	evenly

``` html
<container>
<row justify="center">
    <!-- Content here -->
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
<div class="row justify-content-center">
    <!-- Content here -->
</div>
</div>
```

# &lt;col&gt;
Equal-width columns, fits as many columns as possible into row, placing the overflow on a new row. The width of the row is dependent on the size of its inner content.
``` html
<container>
<row>
    <col>
        <!-- Content here -->
    </col>
    <col>
        <!-- Content here -->
    </col>
    <col>
        <!-- Content here -->
    </col>
    <col>
        <!-- Content here -->
    </col>
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
<div class="row">
<div class="col">
        <!-- Content here -->
</div>
<div class="col">
        <!-- Content here -->
</div>
<div class="col">
        <!-- Content here -->
</div>
<div class="col">
        <!-- Content here -->
</div>
</div>
</div>
```

Bootstrap’s grid system can adapt across all six default breakpoints, and any breakpoints you customize. The six default grid tiers are as follow:
* Extra small (xs)
* Small (sm)
* Medium (md)
* Large (lg)
* Extra large (xl)
* Extra extra large (xxl)

|------------------- |xs <576px  |sm ≥576px|md ≥768px|lg ≥992px|xl ≥1200px|xxl ≥1400px|
|--------------------|-----------|---------|---------|---------|----------|-----------|
|Container max-width |None (auto)|540px    |720px    |960px    |1140px    |1320px     |
|attribute           |x-small    |Small    |Medium   |Large    |Xlarge    |Xxlarge    |


``` html
<container>
<row>
    <col x-small="2">
        <!-- Content here -->
    </col>
    <col x-small="2">
        <!-- Content here -->
    </col>
    <col x-small="2">
        <!-- Content here -->
    </col>
    <col x-small="2">
        <!-- Content here -->
    </col>
</row>
</container>
```
**Replaces:**
``` html
<div class="container">
<div class="row">
<div class="col-sm-2">
        <!-- Content here -->
</div>
<div class="col-sm-2">
        <!-- Content here -->
</div>
<div class="col-sm-2">
        <!-- Content here -->
</div>
<div class="col-sm-2">
        <!-- Content here -->
</div>
</div>
</div>
```