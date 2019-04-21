In CSS we can not define variable and that is the reason we repeat same CSS property value multiple time.
Let say we are using "red" as background color. In CSS we have to write "red" as background everywhere we want red as color.
In SASS/SCSS we can define a variable for holding color "red" and will use that variable where we need.

* SCSS variable start with $ sign.
* SCSS variables do not become part of actual CSS file it will only provide the value.
* variable make code flexible and readable and increase code re-usability.
* variable can hold any valid css property value 
* we can assign one variable to other variable

A great way of using variable would be defining color for different component of application like below.
Here I have defined four variables for different purpose.

`$theme-color: #170a48;`
`$secondary-color: #f27731;`
`$ternary-color: #ccf962;`
`$link-color: $secondary-color;`

