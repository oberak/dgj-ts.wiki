# Scaffold boilerplate Using electron-vue

## Install vue-cli && scaffold boilerplate
```
$ npm install -g vue-cli
$ vue init simulatedgreg/electron-vue dgj-ts

? Target directory exists. Continue? Yes
? Application Name dgj-ts
? Application Id com.casmall.dgj-ts
? Application Version 0.0.1
? Project description DGJ Truck Scale
? Use Sass / Scss? No
? Select which Vue plugins to install vue-electron, vue-router, vuex, vuex-elect
ron
? Use linting with ESLint? Yes
? Which ESLint config would you like to use? Airbnb
? Set up unit testing with Karma + Mocha? No
? Set up end-to-end testing with Spectron + Mocha? No
? What build tool would you like to use? builder

   vue-cli · Generated "dgj-ts".
warning Failed to append commit SHA on README.md
```


## Install dependencies and run app
```
$ cd dgj-ts
$ yarn # or npm install
$ yarn run dev # or npm run dev
```

## Add vuetify
```
$ yarn add vuetify
```

* /src/renderer/main.js
```
import Vuetify from 'vuetify';
import 'vuetify/dist/vuetify.css';

Vue.use(Vuetify);
```
* .electron-vue/webpack.renderer.config.js
```
let whiteListedModules = ['vue', 'vuetify'] // add , 'vuetify'
```

## Add Font Awesome
```
yarn add @fortawesome/free-solid-svg-icons
yarn add @fortawesome/fontawesome-svg-core
yarn add @fortawesome/vue-fontawesome'
```
* Import to project (main.js)
```
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
Vue.component('font-awesome-icon', FontAwesomeIcon)
```