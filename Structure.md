Observatory is a MEAN app with a fairly strict project structure. All front end code is under `./client/`, server side code is under './server/'.

For the server anything called via the api should be under `/api/` reusable components, middleware, config settings, workers, etc each have their own directory. auth is an example of middleware.