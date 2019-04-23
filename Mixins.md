Mixin let you create reusable code and we can use them to create new functionality.
In mixing we can define a set of style and include them later in code.
Mixin is directive for SCSS. Here is an example we have written our basic warning first and we will use it with any component. Here we are applying it for button.

* We can include mixin inside another mixin. 
* We can create mixin with selector
* We can create mixin with style property value and then include them inside selector with other style.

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

We can write mixin with CSS selector inside it and then include it at root level. Here we are using element selector inside mixin.

`@mixin fancy-links {`
  `a {`
    `font-style: italic;`
    `text-decoration: none;`
  `}`
`}`

`@include fancy-links;`

## Mixin with arguments
We can pass arguments in mixin and later use argument name as variable name. In the example below we are creating a mixin with argument **$radius** with default value **6px**

`@mixin rounded($radius: 6px) {`
  `border-radius: $radius;`
`}`

##Passing multiple arguments as var-args
We can pass multiple arguments and inside code argument value will be unfolded in order. In our case if we pass only 1 argument then only the for box-shadow will work. if we pass two then first box shadow and moz-box-shadow will work. Just add three dots after argument name.

`@mixin box-shadow($shadows...) {`
  `box-shadow: $shadows;`
  `-moz-box-shadow: $shadows;`
  `-webkit-box-shadow: $shadows;`
`}`

## Passing context into mixin
Sass 3.2 added the @content directive, which allows us to pass a content block into a mixin. This mean we can write selector inside mixin and pass the content later for that selector. The content of the selector will be dynamic in this case.
**In addition to taking arguments, a mixin can take an entire block of styles, known as a content block**
**A mixin can include multiple @content at-rules. If it does, the content block will be included separately for each @content.**

`@mixin apply-to-ie6-only {`
  `* html {`
    `@content`
  `}`
`}`

`@include apply-to-ie6-only {`
  `#logo {`
    `background-image: url(/logo.gif);`
  `}`
`}`

It will generate

`* html #logo {`
  `background-image: url(/logo.gif);`
`}`

Keyframes are a good example of content duplication. Rather than rewriting the declarations for each vendor-specific selector, we can instead write a mixin to do it for us.

`@mixin keyframes($name) {`
  `@-webkit-keyframes #{$name} {`
    `@content;`
  `}`

  `@-moz-keyframes #{$name} {`
    `@content;`
  `}`

  `@keyframes #{$name} {`
    `@content;`
  `}`
`}`

`@include keyframes(fadeIn) {`
  `from {`
    `opacity: 0%;`
  `}`
  `to {`
    `opacity: 100%;`
  `}`
`}`

Generate

`@-webkit-keyframes fadeIn {`
  `from {`
    `opacity: 0%;`
  `}`
  `to {`
    `opacity: 100%;`
  `}`
`}`

`@-moz-keyframes fadeIn {`
  `from {`
    `opacity: 0%;`
  `}`
  `to {`
    `opacity: 100%;`
  `}`
`}`

`@keyframes fadeIn {`
  `from {`
    `opacity: 0%;`
  `}`
  `to {`
    `opacity: 100%;`
  `}`
`}`

## context-specificity 
Instead of creating many .component--modifiers or chaining modifying classes, we can better separate our concerns by defining a style’s context specificity.

`@mixin create-context($classes...) {`
  `@each $class in $classes {`
    `.#{$class} & {`
      `@content;`
    `}`
  `}`
`}`

`@mixin context--alternate-template {`
  `@include create-context(about, blog) {`
    `@content;`
  `}`
`}`

`.header {`
  `height: 12em;`
  `background: red;`

  `@include context--alternate-template {`
    `background: green;`
  `}`
`}`