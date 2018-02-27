**Not all browser have full support for web components yet.**

For details on which browsers support which features, check out the following links:

* [Custom Elements v1](https://caniuse.com/#feat=custom-elementsv1)
* [ShadowDom v1](https://caniuse.com/#feat=shadowdomv1)
* [Template Elements](https://caniuse.com/#feat=template)
* [Modules](https://caniuse.com/#feat=es6-module)

## Polyfills

As not all browsers people use today have full native support for web components, it is recommend to use a set of polyfills to allow web components to work there too.

[WebComponentsJS](https://github.com/webcomponents/webcomponentsjs) is a set of polyfills that help give support for the features listed above.  
[ShadyCSS](https://github.com/webcomponents/shadycss) is another polyfill that helps with CSS encapsulation (ShadowDom support).

Install these polyfills via npm:

```sh
npm install --save @webcomponents/webcomponentsjs @webcomponents/shadycss
```

Then include them on each page (before importing any custom elements):

```html
<script src="node_modules/@webcomponents/webcomponentsjs/webcomponents-loader.js"></script>
<script src="node_modules/@webcomponents/shadycss/scoping-shim.min.js"></script>
```

## ES5 Support

When using web components written in es5, you must load the `custom-elements-es5-adapter` file beforehand on all browser that support es6 js. This is because the web components spec specifies that custom elements must be an es6 class. `custom-elements-es5-adapter` allows es5 custom elements to work in es6 environments that are expecting custom elements to follow this spec.

To use the `custom-elements-es5-adapter` simply load its script before loading any es5 elements.

```html
<script src="node_modules/@webcomponents/webcomponentsjs/custom-elements-es5-adapter.js"></script>
```

Note: In browser that don't have support for es6, a syntax error will be displayed on the console - This is not an issue, it is expected behavior.

Currently es5 and es6 elements cannot be used together. See this [issue](https://github.com/webcomponents/custom-elements/issues/142) for more details.

## Modules

Modules are a new powerful part of JavaScript. But as modules are so new, many browser don't have support for them. There are no polyfills available as they cannot implement module behaviour due to modules being a syntax level change in JavaScript.

However despite this, the recommended way to import Catalyst Elements is to use their module files. Your code should then be passed to a tool such as [Webpack](https://webpack.js.org/) to build a bundle compatible with all modern browsers.

### Example

```html
<!-- index.html -->
<script src="node_modules/@webcomponents/webcomponentsjs/custom-elements-es5-adapter.js"></script>
<script src="node_modules/@webcomponents/webcomponentsjs/webcomponents-loader.js"></script>
<script src="node_modules/@webcomponents/shadycss/scoping-shim.min.js"></script>

<script src="dist/custom-elements.bundle.js"></script>
```

```js
// custom-elements.js
import './node_modules/@catalyst-elements/catalyst-flip-button/dist/catalyst-flip-button.js';
import './node_modules/@catalyst-elements/catalyst-toggle-button/dist/catalyst-toggle-button.js';
import './node_modules/@catalyst-elements/catalyst-toggle-switch/dist/catalyst-toggle-switch.js';
```

```js
// webpack.config.js
const path = require('path');
const ClosureCompilerPlugin = require('webpack-closure-compiler');

module.exports = {
  target: 'web',
  mode: 'production',
  entry: {
    'custom-elements': './custom-elements.js'
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].bundle.js',
  },
  plugins: [
    new ClosureCompilerPlugin({
      compiler: {
        language_in: 'ECMASCRIPT6',
        language_out: 'ECMASCRIPT5',
        compilation_level: 'SIMPLE',
        assume_function_wrapper: true,
        output_wrapper: '(function(){%output%}).call(this)'
      }
    })
  ]
};
```