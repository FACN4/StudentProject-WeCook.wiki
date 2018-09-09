## Installing React

React and React-Dom should be installed as dependences of the project using NPM.

## Installing Webpack

### Packages

There are a number of packages that should be installed with Webpack. They should be saved as devDependencies:

```javascript 

npm i --save-dev webpack webpack-cli babel-core babel-loader babel-preset-env babel-preset-react html-webpack-plugin 
```

### Webpack Config File

A webpack.config.js file should be created in the root containing:
- entry point of react
- output (the bundled file's path and name)
- the loaders (

e.g. 

```javascript 
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: '',
  output: {
    path: path.join(__dirname, '/dist'),
    filename: 'index_bundle.js',
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
        },
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
  ],
};

```

### Using HTML webpack plugin 

Create a index.html file in the dist folder. A template makes it easier to make changes later

``` html
<!DOCTYPE html>
<html lang="en">
<head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="ie="edge">
<title>My React App</title>
</head>
<body>
<div id="app"></div>
</body>
</html>

```

### Create .babel.rc 
```javascript
{
    "presets" : ["env", "react"]
}
```

### Create index.js React file

Create file as normal with React e.g. 

``` javascript
import React from 'react';
import ReactDom from 'react-dom';
import App from './components/App';

ReactDom.render(<App />, document.getElementById('app'));

```
And then create components e.g. 

in components/App.js

```javascript 

import React, { Component } from 'react';
class App extends Component {
render() {
return (<div>
<h1>My React App</h1>
</div>
)
}
}

export default App;
```

### Add build 

Add the following to the packages.json 

```javascript 
"scripts" : {
"build": "webpack --mode production""
}
```



