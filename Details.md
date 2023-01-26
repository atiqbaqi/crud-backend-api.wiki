# Technology stack details

* Node.js: Node.js is a JavaScript runtime that allows developers to write server-side code using JavaScript. It is lightweight, fast, and efficient, making it a great choice for building high-performance web applications.

* Express.js: Express.js is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. It is used to handle routing, middleware, and other backend logic.

* MySQL: MySQL is a powerful and widely-used open-source relational database management system. It is used to store and manage data for the application.

* JWT (JSON Web Token): JWT is a standard for creating secure, self-contained access tokens that can be easily passed between parties. It is used to handle authentication and authorization in the application.

* Knex.js: Knex.js is a SQL query builder for Node.js. It is used to simplify database interactions and make it easier to write database-related code.

* Docker: Docker is a platform for developing, shipping, and running applications in containers. It is used to package the application and its dependencies into a single container, making it easy to deploy and run the application in any environment.

* Microservices: Microservices is an architectural style that structures an application as a collection of small, independently-deployable services. It allows developers to build, deploy and scale applications more quickly, easily, and reliably.

I chose these technologies because they are well-established and widely-used in the industry. Node.js, Express.js and Knex.js are a powerful combination for building high-performance web applications. MySQL is a well-known and widely-used database management system that is suitable for most use cases. JWT is a standard for authentication and authorization, allowing me to implement a secure authentication system in the application. Docker is a great tool for packaging and deploying the application in any environment, and Microservices architecture allows for more flexibility and scalability in the development and deployment process.

## High level system design steps of a RESTful CRUD back-end API using NodeJs and Express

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

## Low-level system design:

1. The client-side application would make HTTP requests to the API using a library such as Axios.
2. The API, built using Node.js and Express, would use the Express Router to handle the incoming requests and route them to the appropriate endpoint.
3. For authentication, the API would use the jsonwebtoken library to generate and validate JWTs. The client-side application would make a POST request to the /api/login endpoint with the user's credentials, and the API would return a JWT if the credentials are valid.
4. The API would use the Knex.js library to connect to the MySQL database and execute the SQL queries for the CRUD operations. The database connection would be established using a connection pool to improve performance.
5. The API would use middleware functions to handle authentication and input validation. For example, a middleware function would check for a valid JWT on every request before proceeding to the actual endpoint, and another middleware function would validate the input data before inserting it into the database.
6. To improve security, the API would use the helmet library to set appropriate HTTP headers and the cors library to handle Cross-Origin Resource Sharing (CORS) requests.
7. The API would be deployed on a cloud platform like AWS or Google Cloud and the use a load balancer to distribute the incoming requests to multiple instances of the API.
8. To improve security, the API would use secure protocols such as HTTPS and use a firewall to block unauthorized access to the database.
9. To make the API more robust and scalable, it would be designed as microservices and deployed on multiple instances.
10. To ensure high availability and disaster recovery, the API would use a database replication mechanism and/or a load balancer with failover capability.

To further improve the robustness and scalability of the API, we could containerize it using Docker. This would allow us to easily deploy the API on any environment, without worrying about dependencies and configuration. We can create a Dockerfile that contains the instructions to build a Docker image of our API. The Dockerfile would include instructions to install Node.js and the necessary dependencies, copy the source code of the API into the container, and set the command to start the API. Once we build the image, we can use the docker run command to start a container from the image. We can use the -p flag to map ports between the host and the container, so that the API listens on a specific port on the host. We can also use docker-compose to define our whole environment and services, like database, redis, etc. Additionally, we can use a Docker Volume to persist the data in the database container and make sure that it's not lost when the container is recreated. This can be done by specifying a volume in the docker run command or in the docker-compose.yml file. By containerizing our API using Docker, we can ensure that it runs consistently across different environments, and can easily be deployed and scaled in the future.