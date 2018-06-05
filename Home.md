Refer to

* [Installation Guide](https://github.com/hpi-swt2/hpi-hiwi-portal/wiki/Installation-Guide-German)
* [Deployment on VM](https://github.com/hpi-swt2/hpi-hiwi-portal/wiki/Deployment-on-VM)

for guidance on setting the project up.

# Important notes

## Test coverage

This project uses the `simplecov` gem which generates a coverage report each time an RSpec run is completed. This tells you how often each line of code in every file is hit by your tests. Ideally, they should all be hit at least once to make sure the tests are able to catch as many mistakes as possible. The test coverage report can be found at `coverage/index.html`. **Write tests for every new code addition!**

## Keeping gems up-to-date

These commands need to be run locally (not on the server).

Step 1: Run `bundle update` to update all gems as far as the Gemfile allows. This will update `Gemfile.lock`.

Step 2: Run all tests and check if anything stopped working.

Step 3: If everything is fine, commit and push all changes. The next time the project is deployed, Capistrano will automatically update the gems on the server.

## Keeping Ruby up-to-date

This project uses [Ruby Version Manager (RVM)](https://rvm.io/) to manage the current Ruby version. All of the following commands need to be executed on the server.

Step 1: (Not always needed) If the currently installed version of RVM is out of date, it should be updated.

    \curl -sSL https://get.rvm.io | sudo bash -s stable
    rvm reload

Step 2: Update to the newest available Ruby version and set it as default.

    rvm install 2.x
    rvm --default use 2.x

Step 3: Copy the gemset.

    rvm gemset copy <previous_version> <new_version>

Done!