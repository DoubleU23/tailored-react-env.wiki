* [ ] upgrading
  * [ ] updrade depreacated packages (tryout "greenkeeper")  
  * [ ] integrate [David-DM](https://david-dm.org/) patch(es)  
* [ ] add Heroku ProcFile + deployment of boilerplate showcase
* [ ] refactor itemList (+styling)  
* [ ] refactor routes (Routes.js should export object typed route tree)  
* [ ] add mobx-router + routeTransitions (+ loading screen)  
* [ ] HMR injection for stylus changes  
* [ ] stack/lib for reusable Components and Decorators Helpers and Utils
  * [ ] setup dynamic import path for webpack (babel)  
  * [ ] /stack/lib(/components) -  (like ConfirmationDialog)  
  * f.e.: `import '/compontents/PATH/FILENAME'`  
    => should search in more paths ['/app/js/components', '/stack/lib/compontents']  
* [ ] Documentation (try [Slate](https://github.com/lord/slate) or similar tools)  
  * [ ] wiki page structure...
  * [ ] local wiki handling
* [ ] fix process.env.BUILD_STATIC and its relation to NODE_ENV  
  * [ ] refactor ConfirmationDiaglog again (canCancel + buttonLabels)  
  * [ ] bundle "UI Components" in ONE Component which is rendered in <App />  
* [ ] ??? sourcemaps for babel-register node-env codes ? require('source-map-support').install() ???  
  * [ ] compare with "klzvtcadmin"
* [ ] LOCALIZATION
  * [ ] translate content for DE/EN
  * [ ] MessageStore: take default language of browser  
* [x] [config hierarchy](#config-hierarchy)  
  * [ ] enhancement, testing, ...
* [ ] fix routing for static build  
* [ ] fix api calls for static build (express.static)  
  * [ ] fix api calls for static build (express.static)  
  * [ ] how to manage calls if no server is Running!? import from 'fixtures'  
  * [ ] fix dynamic fixtures + static app import
* [ ] templating
* [ ] theme-management (cssobjects-loader theme.styl)
* [x] server rendering  
  * [ ] server-side async prefetching
  * [ ] store injection/binding
  * [ ] dynamic templateggit 
* [x] eslint
  * [ ] pattern based settings for *.spec.js and *.test.js files  
  (global it and describe, no arrow-functions, ...)  
  => https://github.com/eslint/eslint/issues/3611
* [x] tests / CI
  * [ ] integrate [Sentry](https://github.com/marketplace/sentry)  
  * [x] setup test-environment
    karma-webpack with mocha, chai and enzyme
    * [x] write first tests
    * [x] fix coverage report
    * [ ] use browserstack API for karma tests
* [ ] include more libaries ( = more features!!! :confetti_ball: )
  * [ ] include [lodashs' webpack plugin](https://github.com/lodash/lodash-webpack-plugin)