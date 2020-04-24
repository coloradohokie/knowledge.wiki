Radium is a 3rd party plugin to react which is useful for advanced styling, especially media queries.

A Media query uses the @media rule to include (render) a block of CSS properties only if a certain condition is true. This is especially useful in changing appearance for different screen sizes.

Styled Components in a 3rd party plugin that allows you to specify CSS including media queries inline with the js code.

CSS Modules:
CSS Modules are a relatively new concept (you can dive super-deep into them here: https://github.com/css-modules/css-modules). With CSS modules, you can write normal CSS code and make sure, that it only applies to a given component.

It's not using magic for that, instead it'll simply automatically generate unique CSS class names for you. And by importing a JS object and assigning classes from there, you use these dynamically generated, unique names. So the imported JS object simply exposes some properties which hold the generated CSS class names as values.