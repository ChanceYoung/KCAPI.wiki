Skinny database access: The idea here is that we write a repository that accesses the database and throws the dirty info at the services. The services clean up the data. 
Repositories in TypeScript would be interfaces, but since this is in Javascript, we just create an object. 
Promise, aysnc, and await: These help us not have to have loads of bloated callback functions in the index.js file. Remember that all of the functions that deal with the database will have to be aysnc, but await will wait for the response. 
ALWAYS END THE CONNECTION with con.end();
