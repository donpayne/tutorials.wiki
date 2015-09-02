Inspired by examples found on *www.pluralsight.com and www.codeforgeek.com*

# What Is SuperTest?
Node web application routes can be tested using the Supertest library.  Supertest can start up a node app, make http requests to routes, and run assertions on http responses.  It can pass parameters to routes and run assertions on things like the response http status code, content type, and execute regular expressions against the response body.

If your routes depend on accessing a database or api I recommend mocking that data for your route tests.  This way your database or api won’t influence your route test results.

## Installing Gulp and Testing Tools
Install Gulp locally.  Additionally install Gulp globally to allow you to run Gulp from the command line.  
Install Gulp-Nodemon (A popular utility that restarts your server anytime a file is updated)
Install Gulp-Mocha (A popular unit testing framework)
Install Should (A popular assertion framework)
Install Sinon (A popular spying and mocking framework)
Install SuperTest (A popular integration testing framework)
Install Gulp-Env (A popular environment variable management tool)
```
npm install gulp --save
npm install gulp -g
npm install gulp-nodemon --save
npm install gulp-mocha --save
npm install should --save
npm install sinon --save
npm install supertest --save-dev
npm install gulp-env --save-dev
```

## Initialize and Run Gulp
In the project folder create a gulpfile.js file.  This will handle starting our server and running tasks.  The following code will create a task to launch the application and run all of our Mocha Tests.
```javascript
// Modules
var	gulp      = require('gulp'),
	nodemon   = require('gulp-nodemon'),
	mocha     = require('gulp-mocha'),
	env       = require('gulp-env'),
	supertest = require('supertest');

gulp.task('default', function ()
{
	nodemon(
	{
		script : 'app.js',
		ext    : 'js',
		env    : { PORT: 3000 },
		ignore : [ './node_modules/**' ]
	})
	.on('restart', function ()
	{
		console.log('Restarting');
	});
});

gulp.task('test', function ()
{
	env({ vars: { ENV: 'Test'}});
	gulp.src('./app/tests/*.js', { read: false })
		.pipe(mocha({ reporter: 'nyan' }));
});
```

## Separate PROD and TEST environments
In the app.js file handle the database connection depending on what environment the application is being run in.
```
var db;

if (process.env.ENV == 'Test')
	db = mongoose.connect('mongodb://localhost/db_test');
else
	db = mongoose.connect('mongodb://localhost/db');
```

## Export the App
In order have the application visible to the integration tests you will need to export it.  This is done at the bottom of the app.js file.
```
module.exports = app;
```

## Setup Tests
Setup the Tests by including dependent modules, the application, and necessary database models.
```javascript
var	should   = require('should'),
	request  = require('supertest'),
	app      = require('../app.js'),
	db       = require('mongoose'),
	Model    = db.model('someModel'),
	agent    = request.agent(app);
```

## Example 1 - Expect returned property and id
describe('Post', function()
{
	it('should allow a resource to be posted and return someProperty and id', function (done)
	{
		var modelPost = 
		{
			id           : '12345', 
			someProperty : true
		};

		agent.post('/api/someResource')
			.set('Accept', 'application/json')
			.send(modelPost)
			.expect('Content-Type', 'application/json; charset=utf-8')
			.expect(200)
			.end(function (err, res)
			{
				expect(err).to.not.exist;
				res.body.someProperty.should.not.equal(false);
				res.body.should.have.property('id');
				done();
			});
	});

	afterEach(function (done)
	{
		Model.remove().exec();
		done();
	});
});
```

## Example 2 - Expect returned Array
describe('Get', function()
{
	it('should respond with a successful array', function (done) 
	{
		agent.get('/api/items')
			.set('Accept', 'application/json')
			.expect('Content-Type', 'application/json; charset=utf-8')
			.expect(200)
			.end(function(err, res) 	
			{
				expect(err).to.not.exist;
				res.should.have.status(200);
				res.body.should.be.array;
				done();
			});
	});
});