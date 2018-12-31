# Scaffold boilerplate Using electron-vue

## Install vue-cli && scaffold boilerplate
```
$ npm install -g vue-cli
$ vue init simulatedgreg/electron-vue dgj-ts
```

## Install dependencies and run app
```
$ cd dgj-ts
$ yarn # or npm install
$ yarn run dev # or npm run dev
```

## Add vuetify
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