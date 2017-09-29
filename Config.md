## Config

all config-vars are loaded from appConfig.js which loads defaults per config-module (based on NODE_ENV)

### Config-Hierarchy - TBC
1. __command-line injected env vars__  
    * highest priority to enable custom start/build scripts and CI builds
      f.e. `APP_ENV=development gulp`  
    * can overwrite config module vars per `custom-environment-variables.yml`  
      enables ENV-Var injections for Continious Integration  

2. __config module files__ ([node-config](https://www.npmjs.com/package/config) package)  
    * loading config file corresponding to `NODE_ENV`  
      f.e. /config/production.yml  
    __HINT:__ running gulp, NODE_ENV can also be set through `--env ENVNAME` before config gets loaded

3. __appConfig.js__
    * isomorphic
        * on server:  
          gets config per `require('config')`
        * on client:  
          gets config per `process.env.CONFIG`  
          which gets injected by `webpack.DefinePlugin` from config-module
    * loads defaults from config-module
    * extends config with app-related vars that aren't env-dependent (paths, file extensions, ...)