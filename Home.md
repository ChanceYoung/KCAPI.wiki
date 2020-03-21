Welcome to the KCAPI wiki!

Package-lock.json keeps track of child files, this is important in case of a version update where the child updates to a broken version. If there are errors saying "This might be a problem with npm" Delete the package-lock.json and run the command: npm install

The package.json file is the configuration settings. The "scripts" key is useful because you can run command-line scripts from it. For example, if my entry point file is "index.js" I can create a script that runs it at startup "start": "node index.js".

require brings the node module into the repo.

Servers have a request and a response. When I send a request to the server, the server will send a response based on the request.

JSON.stringify() takes an object in javascript and turns it into a string in JSON.

run npm deploy to keep the api up and then work on the frontend

The API creates a middle man where it handles all logic and data and sends out JSON into the aether, which is then picked up by another webserver or service of some kind and is then deciphered, injected, and rendered. 

The point is that mobile, web, native, etc. can call the API and use its business logic with you only having to write it once. 

Callback functions: These are functions that are passed as an argument to another function. This is seen throughout node express servers. 

Index.js is basically a router. You specify paths such as "https://www.Hello.com/", the  "/" is that path that is taken in, and our "router" will call a function based on this path that does business logic. 

GUID - globaly unique identifier. 

mysql2 allows you to talk to the mysql database in node.  npm install --save mysql2 is how to get it. 
