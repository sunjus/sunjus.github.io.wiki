Welcome to the sunjus.github.io wiki!

## [deploy react portfolio in github.io](https://velog.io/@ikalli/GitHub-Page-React%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4-%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%ED%98%B8%EC%8A%A4%ED%8C%85)
- put 'homepage': '[username].github.io' in your package.json
- yarn add gh-pages
- put "predeploy": "yarn run build", "deploy": "gh-pages -d build" in your package.json
- commit your code to github
- yarn run deploy in your ternimal
- go to github
- change branch to gh-pages from master