**CION** is a Boilerplate for creating your own Design System in Vue. In order to use it, you need to integrate it in your application(s).

It is recommended to integrate your Design System as a private dependency via NPM. However, when first starting out, it is easier to keep it as a subfolder inside your application project.

With this setup you will see changes to the Design System directly reflected in your application and in the living styleguide.

## Integration as a subfolder

* Clone the Design System to a subfolder of your project and install it's dependencies
```bash
cd path/to/your/project
git clone https://github.com/visualjerk/vue-cion-design-system.git design-system
cd design-system && yarn install
```
* Add the Design System's dev command to your application's `package.json`:
```
"scripts": {
  ...
  "designsystem": "cd design-system && yarn dev",
  ...
},
```

From here on the next steps depend on the type of setup you use.

### Vue CLI

* Create a `vue.config.js` with the following content. If you already got one, integrate the code in it.
```js
const path = require('path')

module.exports = {
  css: {
    loaderOptions: {
      sass: {
        data: `@import "@@/styles/shared.scss";`
      }
    }
  },
  configureWebpack: {
    resolve: {
      alias: {
        '@@': path.resolve(__dirname, './design-system/src/system')
      }
    },
    module: {
      rules: [
        {
          resourceQuery: /blockType=docs/,
          loader: require.resolve('./design-system/src/loader/docs-loader.js')
        }
      ]
    }
  }
}
```

* Add these lines to you `main.js`
```js
import Vue from "vue";

...

import System from "@@";
import "@@/styles/main.scss";

Vue.use(System);

...
```
* Now you can use the design system's components and SCSS Variables in your application

### Webpack without Vue CLI

...to be done

### NUXT

...to be done

## Developing

* Start the design system dev server / living styleguide
```bash
yarn designsystem
```
* Start your application's dev server (ex. `yarn dev`)