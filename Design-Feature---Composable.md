Curiously `docker-compose` lacks an obvious feature - compose-ability!

Composeability is just about acheivable using the `.env` file to set COMPOSE_FILE to a list of files. The default `docker-compose.yml:docker-compose.override.yml` can be replaced by a list, making docker-compose theoretically composeable.

However, as usual, what docker provides in terms of usefulness, it throws away in terms of readability of the code used to get there. For those of us who know the value of readability, and its positive contribution to maintainability and sanity, we propose a way to solve the problem:

The simplest idea that could possibly work - a pre-processor for the docker-compose `.env` file.

*usage:*
```
docker-compose-use example_server.env
```

Docker-compose is great for publishing a set of collaborating servers, but out of the box it's only expecting one docker-compose.yml file. For anything vaguely complex that offers the users some choice it is never enough.

The new scheme allows us to present the user with a set of options to choose from, examples, test/production/development configurations etc. And we can make docker-compose composable!
