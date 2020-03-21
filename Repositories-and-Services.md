Skinny database access: The idea here is that we write a repository that accesses the database and throws the dirty info at the services. The services clean up the data. 
Repositories in TypeScript would be interfaces, but since this is in Javascript, we just create an object. 
Promise, aysnc, and await: These help us not have to have loads of bloated callback functions in the index.js file. Remember that all of the functions that deal with the database will have to be aysnc, but await will wait for the response. 
ALWAYS END THE CONNECTION with con.end();

When adding to the database, there is no need to have a service. However, every time we get something out of the database, we use the model of our data, and the service to clean it all up and present it in neat JSON to our frontend web application. 

SECRETS: interpreting garbage -> so basically to clean this up, we created an iterator that created a list from the database results, and called back to a function that took that result and mapped the values into a model constructor, which then gets flung nice and clean out from the API. See the houseservice.js file for how that works in detail. 