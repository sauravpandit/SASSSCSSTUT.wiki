SCSS support conditional code.
If has @If, @else and @else if directive for that

`$contrast: normal;`
`body {`
  `font-family: $text-font;`
  `font-size: em(18px);`
  `@if $contrast == high {`
    `color: #000;`
  `} @else if $contrast == low {`
    `color: #999;`
  `} @else {`
    `color: $text-color;`
  `}`

  `@include large-screens {`
    `font-size: 125%;`
  `}`
`}`

## Loops
SCSS support for loop and for each loop

`@for $i from 1 through 6 {`
  `.col-#{$i} {`
    `width: $i * 2em;`
  `}`
`}`

`$speakers: bob-banker, patty-plume, sandra-smith;`
`@each $speaker in $speakers {`
  `.#{$speaker}-profile {`
    `background-image: url('/img/#{$speaker}.png');`
  `}`
`}`