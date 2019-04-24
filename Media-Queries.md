SCSS is an extension for css so what media query is valid in css in valid in scss. 
In SCSS we can write media query inside selctor and it will be bubble up by the pre-processor.

if we write something like below

`#main {`
  `width: $content-width;`
  `@media only screen and (max-width: 960px){`
    `width: auto;    `
  `}`

It will generate the following CSS

`#main {`
  `width: 960px;`
  `margin-left: auto;`
  `margin-right: auto; }`
  `@media only screen and (max-width: 960px) {`
    `#main {`
      `width: auto; } }`

As we can see that the media query section has been pop-up by the pre-processor.
