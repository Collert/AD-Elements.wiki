AD-Elements' colours are designed to be customizable to fit your brand. If you wish to override the standard colours, you can do so by overriding the global colour variables. The following is how colours are defined, so make sure you use the same variable names in your overrides:
```css
:root,
::backdrop{
    --primary-background: #222222;
    --primary-contrast: whitesmoke;
    --accent-1: #d1af94;
    --accent-2: #d19494;
    --error-color: salmon;
    --success-color: forestgreen;
}

@media (prefers-color-scheme: dark) {
    :root {
        --primary-background: #222222;
        --primary-contrast: whitesmoke;
    }
    html.force-light {
        --primary-background: whitesmoke;
        --primary-contrast: #222222;
    }
}

@media (prefers-color-scheme: light) {
    :root {
        --primary-background: whitesmoke;
        --primary-contrast: #222222;
    }
    html.force-dark {
        --primary-background: #222222;
        --primary-contrast: whitesmoke;
    }
}
```
When overriding colours, remember to place them in a higher priority layer than AD-Elements. (See [Installation](https://github.com/Collert/AD-Elements/wiki/Installation) for more details)
```css
@layer ADE, my-colours;

@import url("https://raw.githubusercontent.com/Collert/AD-Elements/master/main.css") layer(ADE);
@import "/path/to/your/colours.css" layer(my-colours);
```