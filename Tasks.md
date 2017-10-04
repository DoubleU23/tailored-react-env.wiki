#### NPM Scripts

* `start` - start app in development mode
* `build` - build app and start production server
* `build:static` - build static app (html+js+css)
* `lint` - lint code (app + stack)
* `mocha` - run unit tests
* `test` - run integration tests (in karma)

also supports [husky](https://www.npmjs.com/package/husky) git hooks
* `precommit` -> lint code (app + stack)

#### Gulp Tasks

* `webpack`
  * __development:__ compile webpack instance, start dev-server, start HMR server  
  * __production:__ build app and start server  
* `clean` - cleans `/build` and `/__coverage__`
* `lint`  - lints based on env (isDevelopment ? lint:app)
  * `lint:app` - lints app code only
  * `lint:all` - also lints stack code
* `karma`
  * code-coverage (instanbul-instrumenter)
  * integration tests
      * TEST/TRAVIS/CI - PhantomJs
      * other env - Firefox and Chrome