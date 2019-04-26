SCSS let us extends other element selector's style to create new style.
SCSS support multilevel inheritance.
SCSS will only allow inheritance for single element
When using media query We can not extend selector which are defined outside media query.
We can define extend only selector which will not be there in final CSS code but our selector can extend them.

We use @extend directive to perform the inheritance. 
Here we are inheriting error class to more specific critical error class.
The critical error class with have now style from error class and its own style.

`.error {`
  `color: red;`
`}`

`.critical-error {`
  `@extend .error;`
  `bottom: 1px solid red;`
  `font-weight: bold;`
`}`

The above example will generate the following code. As we can see the child class will pop-up and appended with parent. 

`.error, .critical-error {`
  `color: red; }`

`.critical-error {`
  `bottom: 1px solid red;`
  `font-weight: bold; }`

Extend only selector. We are using % sign

`%highlight {`
  `font-style: italic;`
`}`

https://tech.bellycard.com/blog/sass-mixins-vs-extends-the-data/
