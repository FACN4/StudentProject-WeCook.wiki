## General Information

* We need to have 2 different ports running - one with the client/frontend server (React) and one for the backend server (Express). To do this we need to use the 'concurrently' package.

* React should be installed in it's own folder, generally called client. It has it's own packages.json file.

## Connecting React/Express.

Note: I assume we already have React and Express installed for the rest of the document.

### Express

* We use app.get() or router.get() to pass the data e.g. 

``` javascript 
app.get("/api/customer", (req, res) => {
  const customers = [
    { id: 1, firstName: "Suha" },
    { id: 2, firstName: "Bubs" },
    { id: 3, firstName: "Den" },
    { id: 4, firstName: "Matt" }
  ];
  res.json(customers);
});
```

Note: Normally data would come from a database but I've hard coded for simplicity of the example.

### React

* The client package.json should have 'proxy' file which points to the port of the server, using the syntax:
``` javascript 
"proxy": "http://localhost:portnum".
```

This ensures the client knows where to go when we use fetch, so we don't have to add localhost every time.

* We do the API call for data from Express in React using:

``` javascript
componentDidMount() {
	fetch(‘/api/customers’)
	.then(res => res.json())
	.then(customers => this.setState({customers}, () => console.log(‘Customers fetched..), customers)));
}
```

## Running Express & React concurrently 

In order to run Express and React at the same time, with only one command, we use concurrently.

First we add 'clients' to our server packages.json script section e.g.

``` javascript 
"scripts" : {
"server" : "nodemon server.js",
"client": "npm start --prefix client",
}
```

Then we add a dev script:

``` javascript 
"scripts" : {
"server" : "nodemon server.js",
"client": "npm start --prefix client",
"dev": "concurrently \"npm run server\" \"npm run client\""
}
```

So now all we need to do is npm run dev when we want to run both servers.

## Deploying to Heroku

We need to keep our normal run script for the server. 

**Note: The code below is not 100% tested so may require changes later.**

```javascript 
"scripts" : {
"server" : "nodemon server.js",
"client": "npm start --prefix client",
"dev": "concurrently \"npm run server\" \"npm run client\""
"start": "concurrently \"npm run client\" \"node index.js\"" 
}
```