## How to run Spectre 2

So we installed Vapor. Now we are gonna look into how we can start Spectre-2 and how to call it.

The only thing we need to do is the following.

## Set up a docker image with a postgresDatabase

> docker run --name postgres -e POSTGRES_USER=vapor  -e POSTGRES_PASSWORD=password -e POSTGRES_DATABASE=vapor  -p 5432:5432 -d postgres

This docker command has the standard username, password and database name as found in the Spectre-2 config file.

 Start the docker container with the following command

> sudo docker start postgres

Now the docker image is running and ready to be used. 

## Start the Spectre-2 API

Now we can start the Spectre 2 Api by the following commands:

> sudo vapor build
> sudo vapor run 

Now the application should be running on >http://localhost:8080

When you visit that url you will see a version of the Devscorch website.