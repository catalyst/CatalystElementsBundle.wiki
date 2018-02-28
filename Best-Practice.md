## Modules

The recommended way to import Catalyst Elements is to use their module files. Your code should then be passed to a tool such as [Webpack](https://webpack.js.org/) to build a bundle compatible with all modern browsers. See the example below on how this can be done.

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