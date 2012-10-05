> [Wiki](Home) ▸ **Functions**

Since this library implements the [Event Socket Library](http://wiki.freeswitch.org/wiki/Event_Socket_Library) interface, the API is the same as on that page. The code is also ___heavily___ commented describing each function in full. However, since some function prototypes changed slightly in translation, and for quick reference, all functions are listed below in the form `function_name(param1 {type1}, ..., paramN {typeN})`:

#### `esl` (Module Export)

 - `esl.setLogLevel([level {number}])`
 - `esl.Connection`
 - `esl.Event`
 - `esl.Server`

#### `esl.Connection`

 - `Connection(host {string}, port {number}, password {string}[, readyCallback {function}]);` (ctor)
 - `Connection(socket {net.Socket}[, readyCallback {function}]);` (ctor)
 - `socketDescriptor();`
 - `connected()`
 - `getInfo()`
 - `send(command {string}, args {object})`
 - `sendRecv(command {string}[, args {object}][, body {string}][, callback {function}])`
 - `api(command {string}[, args {array}][, callback {function}])`
 - `bgapi(command {string}[, args {array}][, callback {function}])`
 - `sendEvent(name {string}, event {esl.Event}[, callback {function}])`
 - `recvEvent(callback {function})`
 - `recvEventTimed(ms {number}[, callback {function}])`
 - `filter(header {string}, value {string}[, callback {function}])`
 - `events(type {string:'plain'|'xml'|'json'}, events {string,array}[, callback {function}])`
 - `execute(app {?}, arg {?}, uuid {string})`
 - `executeAsync(app {?}, arg {?}, uuid {string})`
 - `setAsyncExecute(value {boolean})`
 - `setEventLock(value {boolean})`
 - `disconnect()`
 - `auth([callback {function}])`
 - `subscribe(events {string|array}[, callback {function}]`
 - `originate(profile {string}, gateway {string}, number {string}[, app {string}][, sync {boolean}][, callback {function}])`
 - `message(to {string}, from {string}, profile {string}, body {string}[, subject {string}][, callback])`

#### `esl.Event`

 - `Event.PRIORITY` (object containing valid priorities)
 - `Event(type {string}[, subclass {string}])` (ctor)
 - `Event(headers {object}[, body {string}])` (ctor)
 - `serialize([format {string:'plain'|'xml'|'json'}])` (defaults to 'plain')
 - `setPriority(priority {esl.Event.PRIORITY})`
 - `getHeader(name {string})`
 - `getBody()`
 - `getType()`
 - `addBody(value {string})` (appends to current body)
 - `addHeader(name {string}, value {string})` (if `name` exists, overwrites value)
 - `delHeader(name {string})`
 - `firstHeader()`
 - `nextHeader()`

#### `esl.Server`

 - `Server([options {object}][, readyCb {function}])`
  * `readyCb` is called once the server is listening for connections
  * `options` defaults to the following:
   - `{ port: 8022, host: '127.0.0.1', server: null }`
   - If server is specified it will be used instead of creating a server (and port/host will be ignored)
   - __WARNING:__ Only pass a `server` after its
    [`listening`](http://nodejs.org/api/net.html#net_event_listening) event has been fired.