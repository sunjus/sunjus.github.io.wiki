Welcome to the sunjus.github.io wiki!

## deploy react portfolio in github.io
- put 'homepage': '[username].github.io' in your package.json
- yarn add gh-pages
- put "predeploy": "yarn run build", "deploy": "gh-pages -d build" in your package.json
- commit your code to github
- yarn run deploy in your ternimal
- go to github
- change branch to gh-pages from master