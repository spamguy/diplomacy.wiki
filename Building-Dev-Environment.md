# Setup

1. Install nginx according to your OS.
2. Add a new directory in nginx configuration called `conf.d`.
3. Append this to your nginx configuration file: `include [PATH-TO-NGINX-CONFIG]/conf.d/*.conf;`

4. Copy ```nginx.conf``` from this repository to `conf.d`. Modify where appropriate.
5. Restart nginx.
6. Install MongoDB 3.0 according to your OS.
7. Install NodeJS 0.12 according to your OS.
8. Clone this repository.
9. Inside the repo directory, run `npm install`, then `bower install`.
10. Duplicate `server/conf/local.env.sample.js` into `server/conf/local.env.js` and modify values where appropriate.
11. Run `grunt serve`. A new browser window should appear running dipl.io on localhost.

# Building

Run `grunt build` to generate a production-ready set of files in `/dist`.

# Tests

Run `grunt test` or `grunt karma` to run unit tests.