attributed to Jonathan Mills, *[www.pluralsight.com](http://www.pluralsight.com/courses/node-js-express-rest-web-services)*

# What Is REST?
## Introduction
Build a RESTful API with Node and Express
- What REST really is
- Set up Node and Express environment
- Implementing Rest Verbs on an API
- Unit Testing with Mocha and Sinon.js
- Hypermedia for easy API navigation

## What Is REST?
**Re**presentational **S**tate **T**ransfer

Everything the server needs to process an incoming request should be stored in the request.  The server should not have to store information about the client in order to fulfill the request.

## Uniform Interface
The interface should manage requested actions against one or more Resources.  A Resource is a 'Noun' or 'Thing'.  In coming requests use 'Verbs' to determine what the user wants to do with the Resource: 
- POST
- GET
- PUT
- PATCH
- DELETE

## Setting up Our Environment
Install [Node.js](https://nodejs.org).  NPM (node package manager) will be installed along with Node.js.  

Create a new project on your projects folder by using NPM to create a package.json file:
```
npm init
```
```
{
  "name": "BookApi",
  "version": "0.0.0",
  "description": "",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "MIT"
}
```

Then install Express via NPM:
```
npm install express --save
```

The '--save' will add Express to your package.json file as a dependency.
```
{
  "name": "BookApi",
  "version": "0.0.0",
  "description": "",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "MIT",
  "dependencies": {
    "express": "^4.11.2"
  }
}
```

Create server.js to start up Node:
```
var express = require('express');

var app = express();

app.use('/', function(req,res){
	res.send('Welcome to my API!');
});

app.listen(8000, function(){
	console.log('Listening on port 8000');
});
```

## Getting Gulp Set Up

## Getting Data

## Introduction

## Implementing HTTP Get

## Wiring up to MongoDB and Mongoose

## Filtering with the Query String

## Getting a Single Item

## Posting Data

## Introduction

## Using Body-parser

## Testing with Postman

## Saving Data

## Code Cleanup

## Injecting Our Model

## Updating Data

## Introduction

## Implementing Put

## Testing Put

## Middleware

## Implementing Patch

## Testing Patch

## Implementing Remove

## Testing

## Introduction

## Controllers

## Postman and Bugs

## Unit Tests with Mocha

## Gulp-mocha

## Integration Tests with Supertest

## HATEOAS

## Introduction

## The Problem Around Navigating APIs

## Adding Hypermedia to Our API