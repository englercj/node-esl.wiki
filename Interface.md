This library exposes 3 main classes:

 * `esl.Connection`
 * `esl.Event`
 * `esl.Server`
 * `esl.Parser` (Used internally for parsing the raw socket stream; __not for public use__)

Which implement the [ESLconnection](http://wiki.freeswitch.org/wiki/Event_Socket_Library#ESLconnection_Object)
and [ESLevent](http://wiki.freeswitch.org/wiki/Event_Socket_Library#ESLevent_Object) interfaces, respectively.
The `esl.Server` object is for creating a server to manage multiple "Outbound" connections; that is, multiple
`esl.Connection` objects coming _from_ FreeSWITCH. The `esl` object actually exported from this module is
considered to implement the [ESL Object](http://wiki.freeswitch.org/wiki/Event_Socket_Library#ESL_Object) interface.

You can read the documentation about the [Event Socket Library](http://wiki.freeswitch.org/wiki/Event_Socket_Library)
to understand what each function does. However, there are a couple caveats. This interface was meant to be blocking
in many different places, however due to the nature of node nearly _all_ are asynchronous (though some commands
such as `api` will still block on the freeswitch side, they are non-blocking on the node side).

A couple caveats are:

#### `esl.Connection` Constructor

The documentation lists 2 ways this constructor can be called either:

```javascript
var conn = new esl.Connection(host, port, password[, readyCallback]);
```

Which will create a new connection client, an "Inbound" Connection, which connects up to FreeSWITCH and will
allow you to send commands to the server. This is the same as in the documentation (with the addition of a
ready callback parameter which is called once the connection is opened, and authenticated).

The other however, expects a raw file descriptor and is in the format:

```javascript
var conn = new esl.Connection(fd);
```

The reasoning is because, according to the documentation:

> The standard method for using this function is to listen for an incomingconnection on a socket, accept
> the incoming connection from FreeSWITCH, fork a new copy of your process if you want to listen for more
> connections, and then pass the file number of the socket to new($fd).

However, node doesn't need to fork to accept multiple connections. But an `esl.Connection` instance should
still be only 1 Channel Connection instance. To solve this issue, the second form will accept an instance of
Node's [`net.Socket`](http://nodejs.org/api/net.html#net_class_net_socket). In this way you can do the server
management yourself (or using `esl.Server` to do it for you).

This changes the constructor call for an "Outbound" connection to look like:

```javascript
var conn = new esl.Connection(socket[, readyCallback]);
```

The readyCallback is called once the connection is stored, the `connect` command is issued, and a `CHANNEL_DATA` event is received.

#### `esl.Connection::sendRecv(command[, args][, body][, callback]);`

This function according to the documentation is suppossed to send the command via `esl.Connection::send()`
(which it does), then call `esl.Connection::recvEvent()` in a loop until it received the `command/reply`
ESLevent.

The reason it wants to do this (in addition to some crazy event queue specs) is to emulate an evented system;
but Node is _already evented_. Therefore this function will instead use the built-in node event system to
wait for `esl::command::reply` (the event emitted by this library on `command/reply`) then execute the callback
if one was passed.

#### `esl.Connection::recvEvent(callback);`

This function is part of the crazy event system FreeSWITCH has to implement in non-evented languages. Node has
a better event system than this, so all this function does is `connection.once('esl::event::*', cb);`. You could
just do the same yourself, but the function is here to meet the interface.