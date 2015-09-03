# Real Time Awesomeness

## Initializing Socket.io Connections
Load Event Emitters from the MongoDB models and pass in the io listener and socket.
```javascript
// Server
var server = http.createServer(app).listen(app.get('port'), function ()
{
	console.log("Express server listening on port " + app.get('port'));
});

// Socket.io
var io = require('socket.io').listen(server);

// Socket.io Connection
io.sockets.on('connection', function (socket) 
{
	// Load event emitters from each connected socket into the DB models
	require('./app/models/products').loadEventEmitter(io, socket);
	require('./app/models/tests').loadEventEmitter(io, socket);
	require('./app/models/results').loadEventEmitter(io, socket);
});
```

## Create Event Emitters on the MongoDB model
Setup a post event triggered on the save action on the schema.  Anytime this collection has a document saved (explicitly using the save method) it will trigger this event that will in turn emit the document out to all connected sockets.
```javascript
// Product Model
var	mongoose = require('mongoose'),
	Schema   = mongoose.Schema;

var schema = new Schema(
{
	id	: { type: Number },
	type	: { type: String },
	project	: { type: String },
	summary	: { type: String }
},
{ collection: 'products' });

// Expose the Event Emitter
module.exports.loadEventEmitter = function (io, socket)
{
	// The POST event processes after the change has been commited to the DB
	schema.post('save', function (doc)
	{
		// Emits to all connected sockets except the one that initiated the event
		socket.emit('updated-product', doc);
	});
};

// Expose the model as a module interface
mongoose.model('Product', schema, 'products');
```