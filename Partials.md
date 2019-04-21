* Partials are also SCSS files but they do not get converted to css.
* Partials provides modularity to code.
* Partials files start with "_" like "_variables.scss"
Let us say we have lot of colors in our project and they get changed based on theme.
If we write them in same scss file then we will end up having huge file size.
Partials helps us to organize those variables files so that we can change and maintain them easily.
We just need to import Partials in main scss file.

If we have "_variables.scss" as our Partials then we will import it like following. Remember to remove "_" when importing.

`@import "variables";`

A good example of  is "_reset.scss" found in many UI project which create the base of the project.