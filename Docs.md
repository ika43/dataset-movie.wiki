Welcome to the dataset-movie documentation!

Purpose of dataset-movie project is a to have a large collection of movie documents so every authenticated user can get information about movie.

### Functionality of WEB API:
* Every user can register by calling POST route for user entity wih all necessary data. This endpoint is public.
* Registered users can login and get JWT token back.
* User with JWT token can access on all other endpoint.
* Authenticated users can create, read, update and delete movie, genre and comment.
* For full endpoint specification use swagger.

### Functionality of WEB MVC Application:
* Web Application is public, and every user can have access to app.
* User can view a list of all movies, detailed information about one, update and delete movie.
* User can view a list of all users, detailed information about one, update and delete user.

# Database diagram
![database-diagram](https://res.cloudinary.com/dliiwzbjs/image/upload/v1560673743/dataset-movie/Screenshot_7.png)

# Guide for project review
* Create user through Web MVC or Web API user endpoint
* For API review login user to get JWT token for further use
* In postman before every request go to authorization tab and chose > Bearer Token, and put JWT in Token input
* For swagger review, login user for JWT token. Put JWT when click on Authentication button with > Bearer and one white space before token
* If swagger doesn't return valid response, disable > enable SSL in VS properties -> debug