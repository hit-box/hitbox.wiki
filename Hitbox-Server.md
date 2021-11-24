**Hitbox Server is a caching reverse proxy for HTTP.**

## Prerequisites
Adding the caching layer to the project causes a number of problems:
* increasing the codebase and complexity of project support
* sometimes you have to write a lot of code because caching libraries require integration with the framework you use, and this does not always go out of the box
* when you scale your project horizontally there appear questions about the effectiveness of caching use

The solution to the above problems can be creating a sidecar application that will take care of all the caching work, leaving the application to take care of the business logic.

## HitboxServer usage options
* It is possible to put Hitbox Server between users and application (one of the most usual cases) and cache the answer to user's requests
* You can put Hitbox Server between the application and a third-party service or database and thus cache hits from the application

List of desired features:
* to have integrations with most popular databases and be able to use any as a cache storage
* store cache on disk (be persistent)