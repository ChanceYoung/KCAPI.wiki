DIGITAL OCEAN: A whole bunch of computers somewhere, and when you need one you can get one. yay Virtualization! 
Project can have many droplets, basically a group of resources. 

ssh (ssh extenstion in VSCode!) into a droplet on Digital Ocean. This is just fancy stuff so we dont have to install everything onto our local machine.

cloned repo into the virtual machine. Droplets are set up with ubuntu and need to have node installed onto them. 

To get a database running on that droplet:
sudo apt install mysql-server -> creates the sql database
sudo mysql -> to get into the database
Create user 'username' Identified by 'password'' -> creates a database user, put this is the .env .env is like secrets.Json

GRANT ALL ON *,* TO 'Chance"; ->DONT USE THIS ON A REAL PRODUCTION BUILD!!

mysql -u username -p password -> this is to verify we have set that up correctly, and if we have, this should send us to mysql. 

We need to install .env to keep track of those enviroment variables and inject it into the OS. This is done by 
npm install --save dotenv *note: --save is important for the package.json file. 
require.('dotenv').config() to set it up properly in the index.js file.
