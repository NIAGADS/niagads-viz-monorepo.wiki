# Notes for Developers creating on the `niagads-viz-monorepo` packages

## `lerna`

To build sequentially, run

```bash
lerna run build --concurrency 1
```

## `tailwindcss`

* Required version: ^4.0

### Basic configuration

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
    content: [
        "./src/**/*.{js,jsx,ts,tsx}",
   ],
    purge: ['./src/**/*.{js,jsx,ts,tsx}'],
    plugins: [],
};

```

> NOTE: Technically, tailwind 3.4.17+ no longer uses the purge directive, but without it `storybook` does not correctly clear out CSS directives on hot-reload. 

### Gotcha's

> Styles in `@layer` elements and classes with the same name will cause conflicts between interdependent and packages or the main application.

Unfortunately, the root dependency will have precedence, so styles defined in the `@niagads/UI` library will override the tables, which will override the main application.

Solutions:
* prefixing classes in the packages (e.g., `table-`); but don't want to use the tailwind prefix directive; that does not prefix custom classes
* do not override html elements in the packages, create classes


## `heroui`

* Required version: ^2.7.2

### Resources

* https://storybook.heroui.com/

### Installation notes:

* if installing individual components (instead of `@heroui/react`), you need to first install the following:

```bash
npm install @heroui/theme @heroui/system framer-motion @emotion/is_prop_valid
```
> `@emotion/is_prop_valid` is not in the documentation, but for now you get a missing dependency warning for `framer-motion` when compiling; check back on this b/c it might be fixed

For `@heroui/react`, you just also need `framer-motion`.

### Configuration notes:

You must update the `tailwind.config.js` file and explicitly include the `@heroui` component styling in the `context`.  Otherwise, no styling.

The `heroui` plugin also needs to be added.

* if using individual components (e.g., below: Button, Snippet, Code, Input)

```javascript
const {heroui} = require("@heroui/theme");
/** @type {import('tailwindcss').Config} */

module.exports = {
    content: [
        "./src/**/*.{js,jsx,ts,tsx}",
        '../../node_modules/@heroui/theme/dist/components/(button|snippet|code|input).js'
    ],
    purge: ['./src/**/*.{js,jsx,ts,tsx}'],
    plugins: [heroui()],
};
```

> Don't forget to come back to this and add new components as need to the context regexp.

* if using `@heroui/react`, you only need to add the following to the context:

```javascript
"../../node_modules/@heroui/theme/dist/**/*.{js,ts,jsx,tsx}"
```





