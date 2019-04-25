Like css SCSS also support function. SCSS has one advantage that it will let you create your own function. 
Function are same as other language it will take some input and return us output.

Darken function: This function is used play with color. In the example below we changing link color after hovering. We are using "&" sign with pseudo selector ":hover" as a nested selector. This will give us a css pseudo selector.

`a {`
  `color: $link-color;`

  `&:hover {`
    `color: darken($link-color, 15%);`
  `}`
`}`

Here is another popular function for lighten the color. We are using it inside of mixin.

`@mixin warning {`
  `background-color: orange;`
  `color: #fff;`

  `&:hover {`
    `background-color: lighten(orange, 10%);`
  `}`
`}`

Transparentize and opacify are two function which change element's visibility. 

In SCSS we can create our won function. function in SCSS start with @function directive and we return value using @return directive.

`@function em($pixels, $context: 16px) {`
  `@return ($pixels / $context) * 1em;`
`}`

Here is another user defined function for striping unit from input parameter
 
`@function strip-unit($value) {`
  `@return $value / ($value*0 + 1);`
`}`