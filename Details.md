### High level system design steps of a RESTful CRUD back-end API using NodeJs and Express

![crud-api](https://github.com/atiqbaqi/wiki-images/blob/main/crud-api.jpg)

This is a CRUD (Create, Read, Update, Delete) API made using Node.js, Express, MySQL database and JWT authentication with the following system design:

1. The client-side application, which could be a web or mobile application, would make HTTP requests to the API.

2. The API, built using Node.js and Express, would handle the incoming requests and perform the appropriate CRUD operations.

3. To authenticate the requests, the API would use JSON Web Tokens (JWT). The client-side application would first make a request to the API to authenticate the user and receive a JWT. Subsequent requests to the API would include this JWT in the headers for authentication.

4. The API would interact with a MySQL database to perform the CRUD operations. It would use the MySQL module for Node.js to connect to the database and execute the SQL queries.

5. The API would have the following endpoints for CRUD operations:

* POST `/api/events` for creating a new event
* GET `/api/events?page[number]=1&amp;page[size]=5` for reading list of all events with user specified page number and size
* GET `/api/events/:id` for reading a specific event
* PUT `/api/event/:id` for updating a specific event
* DELETE `/api/event/:id` for deleting a specific event
* POST `/api/login` for authenticate user and get JWT

6. The API would use middleware functions to handle authentication. For example, a middleware function would check for a valid JWT on every request before proceeding to the actual endpoint.

7. To make the API more robust and scalable, it could be deployed on a cloud platform like AWS or Google Cloud, and use a load balancer to distribute the incoming requests to multiple instances of the API.

8. To improve security, the API should use secure protocols such as HTTPS and use a firewall to block unauthorized access to the database.