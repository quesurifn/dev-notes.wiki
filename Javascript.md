
- Response Code Class `const responseCodeClass = parseInt(String(response.statusCode).charAt(0));`

# Babel Setup 

- Install Packages`npm install --save-dev babel-cli babel-preset-es2015 rimraf`
- Build Command `rimraf dist/ && babel ./ --out-dir dist/ --ignore ./node_modules,./.babelrc,./package.json,./npm-debug.log,./avatar.js,./config/env/creds.js --copy-files",`