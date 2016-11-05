# Setup

1. Install nginx according to your OS.
1. Add a new directory in nginx configuration called `conf.d`.
1. Append this to your nginx configuration file if it's not already there: `include [PATH-TO-NGINX-CONFIG]/conf.d/*.conf;`
1. Choose HTTP or HTTP/2.
    1. HTTP: Remove all configs mentioning SSL. Change mentions of '443 ssl http2' to '80'.
    1. HTTP2: [Self sign a certificate](http://www.andrewconnell.com/blog/setup-self-signed-certificates-trusting-them-on-os-x), and change the paths found in SSL config to reference the generated files.
1. Copy `nginx.conf` from this repository to `conf.d`. Modify where appropriate. 
1. Restart or reload nginx.
1. Install PostgreSQL 9.5.x according to your OS.
1. Install NodeJS 6.7.0 according to your OS.
1. Clone this repository.
1. Inside the repo directory, run `npm install`, then `bower install`. (Bower is available via `npm install -g bower`.)
1. Duplicate `server/conf/local.env.sample.json` into `server/conf/local.env.json` and modify values where appropriate.
1. Run `grunt serve`. A new browser window should appear running dipl.io on localhost.

# Building

Run `grunt build` to generate a production-ready set of files in `/dist`.

# Tests

Run `grunt test` or `grunt karma` to run unit tests.