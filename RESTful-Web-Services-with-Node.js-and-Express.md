attributed to Jonathan Mills, *[www.pluralsight.com](http://www.pluralsight.com/courses/node-js-express-rest-web-services)*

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

## Getting Gulp Set Up
Install Express and Gulp locally.  Additionally install Gulp globally to allow you to run Gulp from the command line.  Install the Gulp-Nodemon module.  Nodemon is a utility that restarts your server anytime a file is updated.
```
npm install express --save
npm install gulp --save
npm install gulp -g
npm install gulp-nodemon --save
```

In the project folder create a gulpfile.js file.  This will handle starting our server and running tasks.
```javascript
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

## Install Body Parser
```
npm install body-parser --save
```

Include it in your app.js file and run it as middleware against every request
```javascript
// Modules
var	express        = require('express'),
	bodyParser     = require('body-parser');

// Middleware
app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json()); 
```

## Setup Express Routes
I like to setup routes dynamically at start up based on the route files residing in my Routes folder.
```javascript
// Modules
var	fs   = require('fs'),
	path = require('path');

// Routing
module.exports = function (app)
{
	var folder = './app/routes';

	fs.readdir(folder, function (err, files)
	{
		if (err) return err;

		files.forEach(function (file)
		{
			var route    = parseRoute(file);
			var resource = '.' + folder + '/' + file;
			app.use(route, require(resource));

			if (route === '/index')
			{
				app.use('/', require(resource));
				app.use('/index.html', require(resource));
			}
		});
	});

	function parseRoute (file)
	{
		var name = path.parse(file).name.split('.');

		if (name.slice(-1)[0] === 'route')
			name.pop()

		return '/' + name.join('/');
	}
};
```

## Base API Route
In order to have the API somewhat self-documenting. I created a base route '/api' that will list all of my resources.
```javascript
// Modules
var	express    = require('express'),
	router     = express.Router(),
	controller = require('../controllers/api.controller')();

// Routes
router.route('/')
	.get(controller.get);

module.exports = router;
```

## Base API Controller
The GET route will get the models (resources) from MongoDB and display them with links.
```javascript
// Modules
var	db = require('mongoose'),
	_  = require('underscore');

// API Controller
module.exports = function ()
{
	return {
		get : function (req, res)
		{
			var resources = [];
			_.each(db.models, function (model)
			{
				var resource = {};
				resource.resource = model.modelName.toLowerCase();
				resource.links = {};
				resource.links.self = 'http://' + req.headers.host + req.baseUrl + '/' + resource.resource;
				resources.push(resource);
			});

			res.status(200);
			res.json(resources);
		}
	};
}
```

## Resource API Routes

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