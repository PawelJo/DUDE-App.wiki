# If you want to run this project at home, you need:

## Go

I'm running the latest Go version (go1.22.0), using Mux Router.
To run backend use:
go run main.go

## React

This project uses React with Vite, React Router and React Hook Form (latest versions for both).
To run frontend use:
npm run dev

## Databse

This project uses a MySQL database. To run at home, you need to create your own MySQL database and put it in a .env file, like
DSN=XXXX

## Evironment detection

Every fetch request is prepended with a simple environment detection. It checks whether your frontend is running on a localhost and if yes, it sets the main part of the URL to a local environment, if not it sets it to a production environment. 
You would have to change those 2 environment URLs to your own. 


