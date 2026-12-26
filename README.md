# postcss-themes-generator

> **This package is no longer maintained.** It won't receive fixes, including security fixes.

[![Build Status](https://travis-ci.org/mistakster/postcss-themes-generator.svg?branch=master)](https://travis-ci.org/mistakster/postcss-themes-generator)

A [PostCSS](https://github.com/postcss/postcss) plugin which generates color themes according to a specification.

## What it does

Generates color themes at build time. You write CSS once in your base colors, mark rules with a
class suffix such as `_primary`, and the plugin adds a `.theme-<name>` copy of each marked rule
for every theme. Shades of a base color keep their lightness difference in the themes.

```js
postcssThemesGenerator([
  { name: 'primary', match: '#e54096', themes: { portal: '#0080c5' } }
]);
```

```css
/* input */
.button_primary { color: #e54096; }

/* added to the output */
.theme-portal .button_primary { color: #0080c5; }
```

## Install

```
npm install --save postcss-themes-generator
```

## License

MIT
