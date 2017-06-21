## Setup

1. [Download](https://github.com/so-technology-watch/telosys-templates-nodejs/archive/master.zip) or clone this repository : `git clone https://github.com/so-technology-watch/telosys-templates-nodejs.git`  
2. Provide your DSL model to Telosys.
3. Generate the code with Telosys.  
4. Navigate to the generated code's root folder.
5. Open the generated TEMPLATE_package.json file adapt it to your project then rename it to package.json.
6. Install the dependencies with the following command : `npm install`
7. Start the server with : `node index.js [port to use] [database file to use]` 

By default, the server will start on port 3000 with database file "db.sqlite3". It will also automatically try to create the required database tables you specified to Telosys while generating this template.

You are now ready to [use the server routes](https://github.com/so-technology-watch/telosys-templates-nodejs/wiki/2-Server-Routes) and [the Postman Tests](https://github.com/so-technology-watch/telosys-templates-nodejs/wiki/3-Postman-Tests).