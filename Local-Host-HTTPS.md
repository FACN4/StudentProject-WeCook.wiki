### Guide to creating crt and key files:
(only follow up to and including step 4)
https://www.akadia.com/services/ssh_test_certificate.html

### Change code in server index.js file to create a server using the following method:

``` javascript
const privateKey = fs.readFileSync('./security/server.key');
const certificate = fs.readFileSync('./security/server.crt');


https.createServer({
  key: privateKey,
  cert: certificate,
}, app).listen(app.get('port'), () => {
  console.log('App running on port', app.get('port'));
});
```


could be useful