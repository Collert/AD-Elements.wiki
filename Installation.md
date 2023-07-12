# Adding to your project

To add the library to your project, we recommend utilizing the CSS layers feature and putting AD-Elements into the least important layer. This will ensure that any overrides you make take priority over this stylesheet and that you will not have to use `!important` for no reason. To do that, create a master CSS file that will include imports of this library, as well as your styles. The final file should look something like this:
```css
@layer ADE, my-styles;

@import url("https://raw.githubusercontent.com/Collert/AD-Elements/master/main.css") layer(ADE);
@import "/path/to/your/stylesheet.css" layer(my-styles);
```
