# Background

As the library is rather incomplete all contributions are very welcome.

## Before issuing a pull request you should:
* Add tests for all new functionality
* Add config scripts for any test configuration to Interfolio data that is necessary to run the tests
* Execute ```npm run test``` to ensure all tests pass
* Execute ```npm run lint``` to ensure that added code conforms to specifications
* Execute ```npm run format``` to ensure code is formatted to specifications
* Execute ```npm run make-docs``` to update auto generated documentation
* Rebase your repo to the current "main" branch
* Submit pull request

## Publishing changes to NPM
* Do all of the above pull request steps
* Execute ```npm version <version #>``` For alpha version number should something like "1.0.0-alpha.8"
* Execute ```npm publish```
* To move dist tag execute (for alpha) ```npm dist-tag add @sas-irad/interfolio-api@1.0.0-alpha.[X] alpha```