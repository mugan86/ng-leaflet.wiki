The goal is to be able to install and configure everything necessary to automate tasks with the aim of maintaining the quality of the code that we are going to implement in the project together with the application of good practices using git flow.

* Install Angular ESLint with Schematics: [Github](https://github.com/angular-eslint/angular-eslint#readme)
* Install Husky to execute hooks to make differents actions: [Documentation](https://typicode.github.io/husky/#/?id=automatic-recommended)
* Check if exist .husky directory inside Git Hooks: https://typicode.github.io/husky/#/?id=hooks-not-running

```
.husky/pre-commit
-------------------

#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

yarn lint

```

Add `chmod a+x .husky/pre-commit`

Now, we have install and config **commitlint**

Go to: https://commitlint.js.org/#/guides-local-setup

Execute this command
```
yarn add -D @commitlint/{cli,config-conventional}
```