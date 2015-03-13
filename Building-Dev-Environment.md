# Setup

1. Install nginx according to your OS.
2. Install MongoDB 3.0 according to your OS.
3. Install NodeJS 0.12 according to your OS.
4. Clone this repository.
5. Inside the repo directory, run `npm install`, then `bower install`.
6. Duplicate `server/conf/local.env.sample.js` into `server/conf/local.env.js` and modify values where appropriate.
7. Run `grunt serve`. A new browser window should appear running dipl.io on localhost.

# Tests

Run `grunt test` or `grunt karma` to run unit tests.