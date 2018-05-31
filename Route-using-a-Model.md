#### Displaying the User information
In order to display the actual bibliographic data we have to retrieve it from the API and pass it to our view.
1. Open server.js
2. Find HTTP GET myaccount route
```
app.get('/myaccount', (req, res) => {
```
3. Remove line
```
res.render('display-user'); 
``` 
4. Use the User class to find the user information

```
    User.find(context.accessToken.getAccessTokenString())
    .then(user => {
        res.render('display-user', {user: user});
    })
    .catch (error => {
        // catch the error
    })
```