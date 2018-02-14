**Not all browser have full support for web components yet.**

For details on which browsers support which features, check out the following links:

* [Custom Elements v1](https://caniuse.com/#feat=custom-elementsv1)
* [ShadowDom v1](https://caniuse.com/#feat=shadowdomv1)
* [Template Elements](https://caniuse.com/#feat=template)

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

For older browser that don't support ES6 JavaScript, an ES5 transpiled versions of each element is available (*.es5.min.js).

To use the ES5 version of an element, include it's script instead of the ES6 version and make sure each page that uses the component imports these scripts (before importing any custom elements):

```html
<script src="node_modules/@webcomponents/webcomponentsjs/custom-elements-es5-adapter.js"></script>
<script src="node_modules/@webcomponents/webcomponentsjs/webcomponents-loader.js"></script>
<script src="node_modules/@webcomponents/shadycss/scoping-shim.min.js"></script>
```

Note: `custom-elements-es5-adapter.js` is for modern browser that have support for native custom elements. It makes es5 elements work in es6 environments.  
In browser that don't have support for es6, a syntax error will be displayed on the console - This is not an issue, it is expected behavior.

**Do not mix and match ES5 and ES6 elements.**

## Modules

Modules are a new powerful part of JavaScript.

For details on which browsers support modules, check out the following link:

* [Modules](https://caniuse.com/#feat=es6-module)

A module file is available for each of the catalyst custom elements (*.module.js).

To use these module files, imported the elements you want from them, then register them like so:

```html
<script type="module">
  // Import the elements from their module file.
  import { CatalystFlipButton } from './node_modules/@catalyst-elements/catalyst-flip-button/dist/catalyst-flip-button.module.js';
  import { CatalystToggleButton } from './node_modules/@catalyst-elements/catalyst-toggle-button/dist/catalyst-toggle-button.module.js';
  import { CatalystToggleSwitch } from './node_modules/@catalyst-elements/catalyst-toggle-switch/dist/catalyst-toggle-switch.module.js';

  /**
   * Register the elements so they can be used in the DOM.
   */
  function registerElements() {
    CatalystFlipButton.register();
    CatalystToggleButton.register();
    CatalystToggleSwitch.register();
  }

  // If not using web component polyfills or if polyfills are ready, register the elements.
  if (window.WebComponents === undefined || window.WebComponents.ready) {
    registerElements();
  }
  // Otherwise wait until the polyfills are ready, then register the elements.
  else {
    window.addEventListener('WebComponentsReady', () => {
      registerElements();
    });
  }
</script>
```
