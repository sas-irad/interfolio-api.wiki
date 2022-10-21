This library has comprehensive tests to ensure that all API calls can be called as expected.

# Obtaining an API account
API accounts can be obtained by contacting Interfolio.  They will provide you with a public and private key which is used to authenticate all API tests.  This will be needed both for setting up tests and running calls to the API.

# Initializing Test Data in Interfolio

To initialize both the credentials and the necessary Interfolio data to run the tests, a ```tests/config/test-config.js``` file must be created.

```bash
# create an empty object in file tests/config/test-config.js
npm run create-test-config
# initialize the api credentials and test data in Interfolio and save to the config file just created
npm run init-test-data
```
This will both create/update the configuration for the tests (saved at ```/tests/config/test-config.json```), as well as create the necessary data in Interfolio to run the tests against.  It should initially be created with an empty object:


# Running Tests
Running the tests is a simple as executing the following command:
```
npm run test
```
This uses the credentials saved in ```/tests/config/test-config.json```:


# Adding New Tests
When adding new functionality to the library, before a pull request will be accepted, tests which cover the added functionality must be implemented.  These tests should be created in a subdirectory of the ```/tests``` folder which corresponds to the location in the ```/src``` folder.

If it is necessary to setup Interfolio data for the tests to run against, the API calls needed to set up the test should be added to the /tests/config folder and named ```setup-config-[name]``.  The call to run the setup should be added to the ```/tests/config/setup-config.ts``` script.
