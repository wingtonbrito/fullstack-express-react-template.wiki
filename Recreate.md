Building Steps:

* npm i -g express-generator
* express -e --git -c sass [APP_NAME]
* cd [APP_NAME]
* mkdir clients server config 
* mv views/ routes/ server/  
* cd server
* mkdir apis databases middlewares services test utils workers
//Fix paths for app.js and views 
* cd clients
* mkdir react
* cd react
* mkdir Actions Components Constants Containers Reducers Store Types
* npm i --save history react-router-dom react-router-redux react react-dom redux react-redux redux-saga jquery toastr bootstrap 
* npm i --save-dev webpack webpack-dev-server react-hot-loader prop-types babel-loader babel-preset-es2015 babel-preset-react babel-core style-loader css-loader sass-loader node-sass react-bootstrap url-loader file-loader extract-text-webpack-plugin chai mocha supertest jest react-test-renderer enzyme enzyme-adapter-react-16 enzyme-to-json extract-text-webpack-plugin

//Note only keep the client dependencies on package.json "dependencies"

