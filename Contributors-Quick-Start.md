## Local development setup

You may use your prefered local development environment for this project. Below are the steps to setup the AMP theme in your WP local install:

1. `git clone --recursive https://github.com/xwp/wp-amp-theme amp` to clone the [AMP theme repository](https://github.com/xwp/wp-amp-theme) in your `themes` directory.
2. `cd amp` and `npm install` to install the [dev-lib](https://github.com/xwp/wp-dev-lib) which is used to run code sniffers (WPCS, ESLint) and PHPUnit in a pre-commit hook (macOS/Linux only) as well as on Travis. If you are working in a macOS Linux environment, it is advised to install the pre-commit which will run the code sniffers and phpunit (if possible) local before staged changes are committed (More info [here](https://github.com/xwp/wp-dev-lib/blob/master/readme.md).
3. Refer to the GitHub Workflow section for more info about the branching strategy.