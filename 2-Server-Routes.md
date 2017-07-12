## Server Routes

If you didn't see the [Setup page](https://github.com/so-technology-watch/telosys-templates-nodejs/wiki/1-Setup) I recommend you to do this first before reading the following page.

If you followed the quick setup, your server should now be ready to receive data that you will transmit with [Postman](https://www.getpostman.com/), or any API application you want to use, through the following routes:

___

### Get one entity with the given id:  
`GET http://localhost:3000/api/{entity Category}/{id}`  
- `Example : GET http://localhost:3000/api/car/5`
___

### Get all entities:  
`GET http://localhost:3000/api/{entity Category}`  
- `Example : GET http://localhost:3000/api/car`
___

### Count all entities:  
`GET http://localhost:3000/api/{entity Category}/count`  
- `Example : GET http://localhost:3000/api/driver/count`
___

### Check if an entity exists with the given id:  
`GET http://localhost:3000/api/{entity Category}/exists/{id}`  
- `Example : GET http://localhost:3000/api/car/exists/1`
___

### Edit an entity:  
You need to input a valid JSON object in the body of your request:  

 `PUT http://localhost:3000/api/{entity Category}/{id}`  
- `Example : PUT http://localhost:3000/api/driver/2`  

- `Body: { "id": 38, "firstName": "Hubert", "lastName": "Christophe", "car": 1 }`
___

### Create an entity:  
You need to input a valid JSON object in the body of your request:  

`POST http://localhost:3000/api/{entity Category}/`  
- `Example : POST http://localhost:3000/api/car/`

- `Body: { "maker": "Peugeot", "model": "106", "year": 1991, "driver": 2 }`
___

### Delete an entity:  
`DELETE http://localhost:3000/api/{entity Category}/{id}`  
- `Example : DELETE http://localhost:3000/api/car/4`

___

## _**Note : When using an entity composed of two primary keys (composite key), you must use the following format in GET requests :**_

### Get one entity with the given ids:  
`GET http://localhost:3000/api/{entity Category}/{id1}/{id2}`  
- `Example : GET http://localhost:3000/api/bookItemOrder/5/3`

This applies to the following functions : 
- Get an entity 
- Get all entities of the same entity type
- Count all entities of the same entity type
- Check the existence of an entity
- Edit an entity and Delete an entity.