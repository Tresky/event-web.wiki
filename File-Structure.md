## Folder structure notes

### Test folder:
* Unit tests
    * `yarn test` to run the unit tests
    * Save `var vm = this`
    * Then test variables and fucntions using `vm.whatever`
* E2E (integration) tests

* Karam- Javascript testing framework
* Yarn- Different frontend for npm. Can install like npm does. `yarn` can be used instead of `npm install`
* Directives
    * Use link and controller
    * pass params to contact parent controller
* `index.js` contains all states for routing
* Define functions in controllers using es6 notation

```
vm.func = () => {

}
```

* Making a directive
    1. Create directive in directives folder
    * Define using `angular.module('app')`
    * Use `.directive('button', function($log))`
    * Return a config object
        * Can use a template or templateUrl, just like the routes
        * Use `restrict: 'A'` to bind the name inside the directive element to the directive tag name (camel case is converted to dashed case)
        * Link function runs on the first cycle of the digest loop. Passes scope and elem. Scope is everything you want scope access to and elem is the html elemtn the directive is attached to

* Stylus files (.styl files)
    * only index.styl is imported
    * if you import a directive, it looks for in the index.styl file and includes the includes on that file
