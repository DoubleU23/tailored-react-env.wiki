* [ ] Dependency Management
  * [x] integrate [David-DM](https://david-dm.org/) patch(es)  
  * [ ] updrade depreacated packages
  * [ ] tryout "greenkeeper"
* [ ] Heroku
  * [ ] ProcFile and git-hooks
  * [ ] deployment of boilerplate showcase
  * [ ] deploy on heroku per TravisCI on succeeded build
* [ ] refactor itemList (+styling)  
* [ ] refactor routes
  * [ ] globalize them: Routes.js should export object typed route tree
  * [ ] try to use nested routes with v4 (no subroutes in subPages)
* [ ] add mobx-router + routeTransitions (+ loading screen)  
* [ ] HMR injection for stylus changes  
* [ ] stack/lib for reusable Components and Decorators Helpers and Utils
  * [ ] setup dynamic import path for webpack (babel)  
    * [ ] /stack/lib(/components) -  (like ConfirmationDialog)  
      f.e.: `import '/compontents/PATH/FILENAME'`  
      => should search in more paths ['/app/js/components', '/stack/lib/compontents']  
  * [ ] refactor ConfirmationDiaglog again (canCancel + buttonLabels)  
  * [ ] bundle "UI Components" in ONE Component which is rendered in <App />  
* [ ] Documentation (try [Slate](https://github.com/lord/slate) or similar tools)  
  * [x] wiki page structure...
  * [ ] local wiki handling
* [ ] fix process.env.BUILD_STATIC and its relation to NODE_ENV  
* [ ] ??? sourcemaps for babel-register node-env codes ? require('source-map-support').install() ???  
  * [ ] compare with "klzvtcadmin"
* [ ] LOCALIZATION
  * [ ] translate content for DE/EN
  * [ ] localize moment instance (? in MessageStore)
  * [ ] MessageStore: take default language of browser  
* [x] [config hierarchy](#config-hierarchy)  
  * [ ] enhancement, testing, dokumentation ...
* [ ] fix static build
  * [ ] fix routing  
  * [ ] fix api calls (express.static)  
    * [ ] fix dynamic fixtures + static app import
    - how to manage calls if no server is Running!? import from 'fixtures'  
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
* [ ] templating
* [ ] theme-management (cssobjects-loader theme.styl)
* [ ] include more libaries ( = more features!!! :confetti_ball: )
  * [ ] include [lodashs' webpack plugin](https://github.com/lodash/lodash-webpack-plugin)