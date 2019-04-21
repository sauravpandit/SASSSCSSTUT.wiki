Mixin let you create reusable code and we can use them to create new functionality.
In mixing we can define a set of style and include them later in code.
Mixin is directive for SCSS. Here is an example we have written our basic warning first and we will use it with any component. Here we are applying it for button.

`@mixin warning {`
  `background-color: orange;`
  `color: #fff;`
`}`
`.warning-button {`
  `@include warning;`
  `padding: 8px 12px;`
`} `

Here is another example of mixin. Notice that instead of writing font style as a whole we have written as object. 

`@mixin large-text {`
  `font: {`
    `size: 22px;`
    `weight: bold;`
  `}`
`}`

The above syntax will generate the following CSS. SCSS will change it to actual css by adding a "-"

`font-size: 22px;`
`font-weight: bold; `