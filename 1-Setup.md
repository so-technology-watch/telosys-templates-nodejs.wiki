## Setup

1. [Download](https://github.com/so-technology-watch/telosys-templates-nodejs/archive/master.zip) or clone this repository : `git clone https://github.com/so-technology-watch/telosys-templates-nodejs.git`  
2. Then install its dependencies : `npm install`
3. Start the server with : `node index.js [port to use] [database file to use]` 

By default, the server will start on port 3000 with database file "db.sqlite3". It will also automatically try to create the required database tables you specified to Telosys while generating this template.

You are now ready to [use the server routes](https://github.com/so-technology-watch/telosys-templates-nodejs/wiki/2-Server-Routes) and [the Postman Tests](https://github.com/so-technology-watch/telosys-templates-nodejs/wiki/3-Postman-Tests).