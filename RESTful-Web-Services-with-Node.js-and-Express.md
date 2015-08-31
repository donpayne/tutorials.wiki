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

In your project folder create a package.json file using NPM.
```
npm init
```

Install Express locally.
```
npm install express --save
```

In your project folder create a app.js file to run your application.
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
Install Gulp both locally and globally.  The global install will allow you to run Gulp from the command line.  Install Nodemon to restart the server every time a file gets updated.
```
npm install gulp --save
npm install gulp -g
npm install gulp-nodemon --save
```

In the project folder create a gulpfile.js file.  This will handle starting our server and running tasks.
```
var gulp = require('gulp'),
    nodemon = require('gulp-nodemon');

gulp.task('default', function(){
    nodemon({
        script: 'app.js',
        ext: 'js',
        env: {
            PORT:8000
        },
        ignore: ['./node_modules/**']
    })
    .on('restart', function(){
        console.log('Restarting');
    });
});
```

# Getting Data
## Introduction
Build a RESTful API with Node and Express
- Implement the HTTP Get verb
- Get a list of items or just one
- Wire up to MongoDB
- Search for items

## Implementing HTTP Get
Create an Express Router object in the app.js file.
```
var bookRouter = express.Router();

bookRouter.route('/Books')
    .get(function(req,res){

        var responseJson = {hello: "This is my api"};
        res.json(responseJson);
    });

app.use('/api', bookRouter);
```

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