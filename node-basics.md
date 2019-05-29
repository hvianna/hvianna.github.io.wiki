> When installing a package that will be bundled into your production bundle, you should use `npm install --save`. If you're installing a package for development purposes (e.g. a linter, testing libraries, etc.) then you should use `npm install --save-dev`. More information can be found in the [npm documentation](https://docs.npmjs.com/cli/install).

+ [Introduction to NPM scripts](https://medium.freecodecamp.org/introduction-to-npm-scripts-1dbb2ae01633)

> Custom NPM scripts must be preceded by either run-script or run for them to be executed correctly.

+ [How to keep a node server running](https://stackoverflow.com/questions/12701259/how-to-make-a-node-js-application-run-permanently)

+ Get a list of globally installed packages

  `npm list -g --depth 0`

+ Remove unused packages from project (no longer in `package.json`)

  `npm prune`

### Bundling node modules for usage in a browser

+ https://webpack.js.org/

### Compiling a node.js script to a standalone application

+ https://stackoverflow.com/questions/6145561/is-there-a-way-to-compile-node-js-source-files
+ https://github.com/zeit/pkg
+ https://github.com/nexe/nexe
+ https://electronjs.org/
+ https://github.com/NectarJS/nectarjs

