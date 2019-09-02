## How to start hacking on ctypesgen

Found a bug? Don't like the way the code is generated? Start experimenting with the code.

Pull code down: `git clone https://github.com/davidjamesca/ctypesgen.git`

## Run test suite

Currently the tests are hard coded to use GNU gcc, and gcc needs to be in the path. The tests run under tox. So, just run tox.

... to run test(s):

    tox 

You may be able to run nose or some other test runner but the test suite simply relies on the batteries included unittest module.